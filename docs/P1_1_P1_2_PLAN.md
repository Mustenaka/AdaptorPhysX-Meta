# P1-1 / P1-2 实施计划（第 2 版）

> 状态：**仅供 Claude Code 计划审核，尚未实施**
> 适用任务：P1-1「布料距离 + 弯曲约束 + 各向异性」与 P1-2「约束断裂 + 邻域应力传播」
> 实现前置：Claude Code 对本文件给出明确 `APPROVE`
> P1-1 实现分支：`feat/P1-1-cloth-anisotropy`
> 权威约束：`ROADMAP.md` D1–D10 / DL-1–DL-9、`ARCHITECTURE.md`、`WORKFLOW.md`、`TASKS.md`

本文件只锁定计划，不认领任务、不创建分支、不修改 native/Unity 代码。P1-1 与
P1-2 仍按队列逐项实施：P1-1 完成并获审核通过后，P1-2 才进入实现。

---

## 1. 本版结论与审核点

1. 新增独立的 `ClothDistanceConstraintSet`，不修改 Phase 0 已冻结的
   `DistanceConstraintDesc`、`DistanceConstraintSet` 或
   `ApxDistanceConstraintDesc`。
2. cloth distance 的 `restLength` 必须严格大于零；legacy distance 继续允许
   `restLength == 0`。断裂热路径只做平方比较，不做除法或开方。
3. 四粒子弯曲采用 **cotangent isometric bending XPBD**。求解热路径不调用
   `acos`、`atan2`、`sin` 或 `cos`；rest stencil 的 cotangent 系数只在 CPU
   建模阶段预计算一次，CPU/CUDA 使用同一份上传后的 FP32 系数。
4. 确定性求解层顺序固定为
   `legacy distance → cloth distance → bend → collision`。P1-2 的断裂判定固定
   放在 integration 后、solver iteration 前；断裂不压缩数组、不重排 ID、不重着色。
5. P1-2 **需要**新的可观测性 ABI。ABI v0.1 一次性加入两个 add 入口和一个
   broken-ID 查询入口，共 12 个导出符号；P1-2 不再升到 v0.2。
6. P1-4 的「拓扑封印 vs 运行时粒子分裂」不占用 DL-10，顺延为
   **候选 DL-11**。

Claude Code 应重点审核：

- §2 的字段、布局、ID 空间、派生量和校验分支；
- §3 的 isometric bending 定式、系数符号、粒子角色与退化 no-op；
- §4 的固定层顺序、active mask 和 bend/supporting-edge 联动；
- §5 的 ABI v0.1 三个新符号及 broken-ID 查询语义；
- §7 的 legacy bit-compatible、DL-4 离散精确性与阈值边界测试；
- §8 的独立 cloth+bend 十万粒子性能方法学。

---

## 2. 数据模型

### 2.1 ID 空间与公共约定

- `DistanceConstraintId`、`ClothDistanceConstraintId`、
  `BendConstraintId` 是三个独立的 `uint32_t` 稳定 ID 空间。
- 每类 ID 均等于该类 SoA 的插入序索引；batch 按 caller 顺序追加。
- P1-2 断裂只把 `activeFlags[id]` 从 `1` 单向改为 `0`，不删除元素、不复用 ID。
- 所有 batch add 均采用：
  1. 完整校验输入；
  2. 在临时 SoA 中追加并重建受影响的 schedule/support mapping；
  3. 全部成功后 `swap`；
  4. 失败时不写 `outFirstConstraintId`，原世界无部分变更。
- 空 batch 是成功 no-op；允许 null input，并返回当前该类型的下一个稳定 ID。
- first positive-time `apxStep` 之后仍沿用现有 topology seal：所有 add 入口返回
  `APX_RESULT_INVALID_STATE`。P1-2 active mask 的 `1 → 0` 是已封印拓扑内的状态
  变化，不是增删拓扑。

### 2.2 Cloth direction

C/C++ 使用固定宽度别名和宏，不使用跨 ABI 的 C++ enum：

```c
typedef uint32_t ApxClothDirection;

#define APX_CLOTH_DIRECTION_WARP  ((ApxClothDirection)0)
#define APX_CLOTH_DIRECTION_WEFT  ((ApxClothDirection)1)
#define APX_CLOTH_DIRECTION_SHEAR ((ApxClothDirection)2)
```

内部使用 `enum class ClothDirection : uint32_t`，值与 C ABI 完全相同。任何其他值
均为非法输入。direction 是材质/拓扑元数据；求解器直接读取该约束自己的
`compliance`，不在热路径按 direction 查表。因此 warp/weft/shear 可独立配置，
且不会引入运行时分支对数值顺序的影响。

### 2.3 `ApxClothDistanceConstraintDesc` 固定布局

```c
typedef struct ApxClothDistanceConstraintDesc {
  uint32_t particleA;
  uint32_t particleB;
  float restLength;
  float compliance;
  float breakThreshold;
  ApxClothDirection direction;
} ApxClothDistanceConstraintDesc;
```

| 字段 | C 类型 | offset | 语义 |
|---|---:|---:|---|
| `particleA` | `uint32_t` | 0 | 第一个既有粒子 ID |
| `particleB` | `uint32_t` | 4 | 第二个既有粒子 ID，必须与 A 不同 |
| `restLength` | `float` | 8 | XPBD rest length；cloth family 必须有限且 `> 0` |
| `compliance` | `float` | 12 | 必须有限且 `>= 0` |
| `breakThreshold` | `float` | 16 | 无量纲拉伸倍数，必须有限且 `> 1` |
| `direction` | `uint32_t` | 20 | warp/weft/shear 三值之一 |

`sizeof(ApxClothDistanceConstraintDesc) == 24`，alignment 为 4。Unity 镜像保持
相同字段顺序、类型、size 和 offsets。`breakThreshold` 度量 integration 完成后、
第一个 solver iteration 之前的 predicted stretch ratio，不是求解后应变。

### 2.4 `ClothDistanceConstraintSet` SoA

| SoA 数组 | 元素类型 | P1-1/P1-2 用途 |
|---|---|---|
| `particleAIds` / `particleBIds` | `uint32_t` | 稳定端点 |
| `restLengths` | `float` | 与 legacy 共用的 XPBD distance 求解输入 |
| `restLengthSquared` | `float` | P1-2 显式区分压缩侧 |
| `compliances` | `float` | 每约束独立 warp/weft/shear 刚度 |
| `breakThresholds` | `float` | 只读可观测的 caller 配置值 |
| `breakLengthSquared` | `float` | P1-2 热路径实际使用的预计算阈值 |
| `directions` | `uint32_t` | warp/weft/shear 分类 |
| `lambdas` | `float` | 每 substep 清零，iteration 内持续 |
| `activeFlags` | `uint32_t` | `1=active`、`0=broken`；P1-1 恒为 1，P1-2 单向清零 |

选择 `uint32_t activeFlags` 而非 `bool/uint8_t`，避免 C++ `vector<bool>`、设备侧
字节写和 ABI/后端布局差异。P1-1 就建立并上传该数组，使 P1-2 不再改数据形状。
cloth distance constraint 总数上限为 `UINT32_MAX-1`，确保
`APX_NO_SUPPORTING_CLOTH_CONSTRAINT == UINT32_MAX` 永远不会与有效 stable ID
混淆。

### 2.5 break threshold 预计算与输入校验

cloth distance 的 batch validation 对每条约束严格按以下分支执行：

```text
if particleA/B 越界或 particleA == particleB:
    invalid
if restLength 非有限或 restLength <= 0:
    invalid
if compliance 非有限或 compliance < 0:
    invalid
if breakThreshold 非有限或 breakThreshold <= 1:
    invalid
if direction 不属于 {warp, weft, shear}:
    invalid

restLengthSquared = restLength * restLength
breakLength = breakThreshold * restLength
breakLengthSquared = breakLength * breakLength

if restLengthSquared、breakLength 或 breakLengthSquared 任一非有限:
    invalid
if breakLengthSquared <= restLengthSquared:
    invalid   // 防御 FP32 舍入使“>1”丢失
```

这里选择用户给出的方案 **(i)**：可断裂 cloth distance 强制
`restLength > 0`。不选择 `restLength == 0` 时断裂 no-op，因为该语义会让同一个
descriptor 的 threshold 在静默状态下失效。

Phase 0 legacy distance 的规则完全不变：有限的 `restLength >= 0` 仍合法，
`restLength == 0` 仍按既有 XPBD distance 逻辑处理。

### 2.6 P1-2 平方断裂判据

P1-2 对 active cloth constraint 计算：

```text
delta = positionA - positionB
currentLengthSquared = dot(delta, delta)

if currentLengthSquared 非有限:
    poisonNumerically()
else if currentLengthSquared < restLengthSquared:
    no-op                         // 压缩侧永不撕裂
else if currentLengthSquared >= breakLengthSquared:
    activeFlags[id] = 0           // 等于阈值也断裂
else:
    no-op
```

热路径没有 `currentLength/restLength`、`sqrt` 或 threshold 乘法。断裂发生时该
substep 已统一清零 lambda，broken constraint 后续 iteration 永远 skip，因此
lambda 保持 `+0.0F`。

### 2.7 `ApxBendConstraintDesc` 固定布局

P1-1 采用 isometric bending，不暴露 `restAngle`。该定式从 add 当下的粒子位置
捕获初始离散曲率能量，平整与非平整 rest cloth 都不会被无条件压向零曲率；但它
只保持曲率幅值，不表示任意有向 preferred crease angle。未来若需要可塑折痕或
有向 rest angle，必须新增不同 descriptor/入口，不得重新解释 v0.1 字段。

```c
#define APX_NO_SUPPORTING_CLOTH_CONSTRAINT UINT32_MAX

typedef struct ApxBendConstraintDesc {
  uint32_t oppositeA;
  uint32_t oppositeB;
  uint32_t edgeA;
  uint32_t edgeB;
  uint32_t supportingClothConstraint;
  float compliance;
} ApxBendConstraintDesc;
```

| 字段 | C 类型 | offset | 语义 |
|---|---:|---:|---|
| `oppositeA` | `uint32_t` | 0 | triangle A 的对顶点 |
| `oppositeB` | `uint32_t` | 4 | triangle B 的对顶点 |
| `edgeA` | `uint32_t` | 8 | 公共边第一端 |
| `edgeB` | `uint32_t` | 12 | 公共边第二端 |
| `supportingClothConstraint` | `uint32_t` | 16 | 对应公共边的 cloth-distance ID，或 sentinel |
| `compliance` | `float` | 20 | 必须有限且 `>= 0` |

`sizeof(ApxBendConstraintDesc) == 24`，alignment 为 4。

校验规则：

- 四个 particle ID 必须全部存在且两两不同；
- compliance 必须有限且 `>= 0`；
- supporting ID 若不是 sentinel，必须已存在，且其无向端点集合必须等于
  `{edgeA, edgeB}`；
- caller 因此按 `particles → cloth distances → bends` 建模；
- supporting ID 为 sentinel 时，该 bend 不随 cloth tear 自动失活；
- 非法 supporting ID 或端点不匹配使整个 bend batch 失败且无部分写入。

P1-2 中，若 supporting cloth constraint 已 broken，则该 bend 在同一 substep
后续 bend layer 中 skip，避免裂口仍被弯曲约束跨边连接。

### 2.8 `BendConstraintSet` SoA

| SoA 数组 | 元素类型 | 用途 |
|---|---|---|
| 四组 particle IDs | `uint32_t` | oppositeA/B、edgeA/B |
| `supportingClothConstraintIds` | `uint32_t` | P1-2 跨裂边 skip |
| `k0/k1/k2/k3` | `float` | rest stencil 的 cotangent vector |
| `qScales` | `float` | `Q = qScale * KᵀK` 的正比例系数 |
| `restEnergies` | `float` | add 时捕获的初始离散曲率能量 `E0` |
| `restGeometryValidFlags` | `uint32_t` | rest stencil 退化时为 0，永久 no-op |
| `compliances` | `float` | XPBD compliance |
| `lambdas` | `float` | 每 substep 清零 |

不存 10 个对称 Q 元素；存四个 K 系数和一个 scale 与
`Q = qScale * KᵀK` 完全等价，少五个 FP32/constraint，也固定了 CPU/CUDA 的
乘加展开顺序。

---

## 3. 无 `acos` 的四粒子 isometric bending XPBD

### 3.1 粒子角色和 rest-stencil 预计算

内部固定重排：

```text
x0 = position[edgeA]
x1 = position[edgeB]
x2 = position[oppositeA]
x3 = position[oppositeB]
```

rest positions 只在 topology building 阶段用于预计算：

```text
e0 = x1 - x0                 // 公共边
e1 = x2 - x0
e2 = x3 - x0
e3 = x2 - x1
e4 = x3 - x1

cot(u, v) = dot(u, v) / sqrt(dot(cross(u, v), cross(u, v)))

c01 = cot( e0, e1)
c02 = cot( e0, e2)
c03 = cot(-e0, e3)
c04 = cot(-e0, e4)

A0 = 0.5 * sqrt(dot(cross(e0, e1), cross(e0, e1)))
A1 = 0.5 * sqrt(dot(cross(e0, e2), cross(e0, e2)))

K = (
  c03 + c04,
  c01 + c02,
 -c01 - c03,
 -c02 - c04
)
qScale = 3 / (A0 + A1)
Q(i,j) = qScale * K[i] * K[j]

hRest = K1*(x1-x0) + K2*(x2-x0) + K3*(x3-x0)
E0 = 0.5 * qScale * dot(hRest,hRest)
```

粒子角色与 K 展开采用 PositionBasedDynamics 官方 XPBD isometric stencil 的
排列；`Q = 3/(A0+A1) KᵀK` 与梯度形式采用 Eurographics PBD survey §5.3：

- <https://github.com/InteractiveComputerGraphics/PositionBasedDynamics/blob/master/PositionBasedDynamics/XPBD.cpp>
- <https://diglib.eg.org/items/a8727382-7066-4821-ad76-dc15d1c4b8a1>

P1-1 不从 legacy `XBendConstraintJob` 复制数值公式。实现旁必须留下 NOTE：
legacy job 是三粒子线段角、读取 mass 并带经验 `0.001` correction scale；native
是四粒子 interior-edge isometric bending、只读取 inverse mass、使用标准 XPBD
total lambda。legacy 仅作为「存在 bend constraint/lambda/compliance」的结构参考。

`E0` 捕获 add 当下的初始离散曲率幅值，使非平面 rest cloth 不会被无条件压平。
不能存世界空间 `hRest` 再约束 `|h-hRest|`，因为那会破坏刚体旋转不变性。该标量
能量 rest 只保持曲率幅值，不保持有向 fold；镜像 fold 是同能量分支。Phase 1
接受这一已知限制，未来若需要 preferred signed crease angle，必须以新增 ABI
表达，不能重新解释 v0.1。

### 3.2 Rest 预计算的退化与非法输入分支

定义 `kBendRelativeSinSquaredEpsilon = 1.0e-12F`。对 `u,v`：

```text
u2 = dot(u,u)
v2 = dot(v,v)
cross2 = dot(cross(u,v), cross(u,v))

triangleDegenerate(u,v) :=
    u2 == 0
 || v2 == 0
 || cross2 <= kBendRelativeSinSquaredEpsilon * u2 * v2
```

rest 预计算按以下顺序：

1. 若任一 position/edge intermediate 非有限：整个 add batch
   `kInvalidArgument`，无写入。
2. 若 `dot(e0,e0) == 0`：这是公共边长度为 0；接受稳定 ID，但写
   `restGeometryValid=0`，K/scale/E0 全 `+0.0F`，求解永久 no-op。
3. 按固定 pair 顺序
   `(x0,x1),(x0,x2),(x0,x3),(x1,x2),(x1,x3),(x2,x3)` 检查距离平方；
   除已由步骤 2 捕获的公共边外，任一对位置重合都存无效 rest geometry 并永久
   no-op。该分支显式覆盖 `oppositeA == oppositeB` 的几何重合。
4. 若 `triangleDegenerate(e0,e1)` 或 `triangleDegenerate(e0,e2)`：覆盖两个
   triangle 各自的零面积和三点共线；同样存无效 rest geometry 并永久 no-op。
5. 否则计算 cotangent/K/qScale/E0。若 K、qScale、E0 或任一等价
   `qScale*K[i]*K[j]` 非有限：输入不是可安全表示的 FP32 bend stencil，整个
   batch `kInvalidArgument`，不降级成 silently invalid constraint。
6. 有效系数和 E0 按上述固定表达式计算一次；CUDA 不重新计算。

退化是几何定义缺失，因此 no-op；有限但系数溢出是不可表示输入，因此在建模时
拒绝。二者不进入 numerical poison。

### 3.3 求解公式与固定运算顺序

每次求解重新取当前 `x0..x3`，但使用预计算的 `K/qScale`：

```text
d1 = x1-x0
d2 = x2-x0
d3 = x3-x0
h = K1*d1 + K2*d2 + K3*d3
E = 0.5 * qScale * dot(h,h)
C = E - E0

gradient[1] = qScale * K1 * h
gradient[2] = qScale * K2 * h
gradient[3] = qScale * K3 * h
gradient[0] = -(gradient[1] + gradient[2] + gradient[3])

alphaTilde = compliance / (dt*dt)
weightedGradientSquared =
    w0*dot(g0,g0) + w1*dot(g1,g1)
  + w2*dot(g2,g2) + w3*dot(g3,g3)
denominator = weightedGradientSquared + alphaTilde

deltaLambda = (-C - alphaTilde*lambda) / denominator
nextLambda = lambda + deltaLambda
nextXi = xi + wi*deltaLambda*gradient[i]
```

解析式满足 `K0+K1+K2+K3=0`。实现用相对 `x0` 的形式求 h，并按
`g0=-(g1+g2+g3)` 求第一个梯度，避免大世界坐标的平移影响进入能量；括号和顺序
就是上式所示。求值 participant 顺序固定为 `x0 → x1 → x2 → x3`；Vec3 分量固定
为 `x → y → z`。CPU 与 CUDA 都不得用 unordered reduction 或状态 `atomicAdd`。

分支规则：

1. numerical status 已失败、constraint ID/particle ID 越界：沿既有后端防御规则
   返回/拒绝 dispatch，不写状态。
2. `restGeometryValid == 0`：no-op，lambda/positions 不变。
3. supporting cloth constraint 已 broken：no-op，lambda/positions 不变。
4. 当前 h、C、gradient、alpha 或 denominator 非有限：
   `poisonNumerically()` / device numerical status，且本 constraint 不做部分写入。
5. `denominator == 0`：no-op。
6. 先计算四个 candidate positions 和 candidate lambda；任一非有限则 poison，
   全部有限后才提交。
7. 只有 `invMass > 0` 的粒子写 position；`invMass == 0`（包括 `-0.0F`）
   的 position/previousPosition/velocity/invMass bits 必须保持完全不变。

按审核删除原规则 4：求解期不重做 current geometry 退化检查。运行时 h 是当前
位置的线性组合、E 是二次型、gradient 对 h 线性；没有除法、开方或叉乘归一化。
current stencil 重合/零面积仍有定义，继续投影；安全边界仅为规则 4～6 的有限性与
denominator/candidate 守卫。曲面 rest(`E0>0`)被压到 `h=0` 时是能量驻点：
rigid constraint 由 denominator zero 确定性 no-op，compliant constraint 可积累
有限 lambda 而位置不动，行为确定且无害。

### 3.4 为什么不需要 `|cos|` clamp

选定定式在生产求解和预计算中都不计算 normalized-normal dot，也不计算
`acos(cosTheta)`，所以不存在 `cosTheta` 因 FP32 舍入落到 `[-1,1]` 外再进入
超越函数的路径；该 NaN 类别被结构性消除，而不是靠放宽 DL-4。

测试仍覆盖这一风险：

- 构造近共面且同向 normal 的 stencil；
- 构造近共面且反向 normal 的 stencil；
- 构造一个传统 normalized-dot 参考值为 `1 + ulp` / `-1 - ulp` 的测试输入，
  参考诊断代码显式执行 `clamp(rawCos,-1,1)`；
- 断言 production isometric solver 不读取该参考 cos，状态始终有限。

如果未来新增任何只读 angle diagnostic，其规则必须是：

```text
clampedCos = min(1.0F, max(-1.0F, rawCos))
```

且 diagnostic 不得反馈到仿真状态。v0.1 不加入 angle diagnostic ABI。

### 3.5 可核对的公式单测

平面 unit stencil：

```text
x0=edgeA     = (0,  0, 0)
x1=edgeB     = (1,  0, 0)
x2=oppositeA = (0,  1, 0)
x3=oppositeB = (1, -1, 0)
```

预计算必须得到：

```text
K = (1, 1, -1, -1)
A0 = A1 = 0.5
qScale = 3
C = 0
E0 = 0
```

把当前 `x3.z` 改为 `1`，取四个 `invMass=1`、`dt=1`、`compliance=0`、
`lambda=0`，一次 solve 必须得到：

```text
h = (0,0,-1)
C = 1.5
gradient = [(0,0,-3), (0,0,-3), (0,0,3), (0,0,3)]
denominator = 36
deltaLambda = -1/24
next z = [1/8, 1/8, -1/8, 7/8]
```

该测试使用 literal expected values，不调用 production helper 生成 expected。

---

## 4. 调度、共享求解与 P1-2 断键时序

### 4.1 Stable greedy

抽取一个按 participant callback/固定 arity 工作的 engine-neutral stable-greedy
builder，供 legacy distance（arity 2）、cloth distance（arity 2）和 bend
（arity 4）共用。

对每个 family：

```text
for constraintId = 0 .. count-1:
    forbidden = 该约束所有 participant 已占用颜色的并集
    color = 从 0 开始的最小非 forbidden 颜色
    append constraintId 到 colorGroups[color]
```

由于 constraint ID 严格升序访问且只 append，color group 内 ID 自然升序。
任意共享一个粒子即冲突。禁止根据线程完成顺序、hash iteration 或 active 状态
重排 schedule。

### 4.2 固定层顺序

P1-1 每个 solver iteration 的唯一合法顺序：

```text
for legacyDistanceColor in ascending color:
    solve IDs in ascending order / one CUDA launch per color
for clothDistanceColor in ascending color:
    solve active IDs in ascending order / one CUDA launch per color
for bendColor in ascending color:
    solve non-degenerate、supported-active IDs / one CUDA launch per color
solve collision layer using existing order
```

不同 family 之间由默认 FIFO stream/CPU 顺序串行化，因此无需统一跨 family
color；该串行层顺序本身是确定性契约的一部分。后续优化不得交换层顺序或把不同层
并发。

P1-2 不删除 inactive ID、不重建 schedule；每个 kernel thread 只读自己的
`activeFlags[id]` 并 early return。

### 4.3 两套 distance family 必须共享实现

不得复制第二份 distance 公式。

- CPU：抽取唯一的 `solveDistanceConstraintXpbd(...)` 内联 helper/模板，输入是
  positions、inverse masses、A/B、restLength、compliance、lambda、dt。legacy
  和 cloth family 的 color loop 都调用它；poison/candidate-commit 语义相同。
- CUDA：保留唯一 `solveDistanceKernel` 和唯一 `SolveDistanceKernelArgs` 语义，
  legacy/cloth 只以不同 buffer handles 与 schedule offsets 各 dispatch 一次。
  禁止新增 `solveClothDistanceKernel` 复制公式。
- helper 不读取 direction/break fields；这些字段不会改变 XPBD distance 数值。
- 共享逻辑的单测对同一 A/B/rest/compliance/invMass 输入分别走 legacy/cloth
  wrapper，要求 positions 与 lambda bits 完全相同。

### 4.4 Lambda reset

每个 fixed substep 只在开始处执行一次统一 reset：

```text
legacy distance lambdas = +0.0F
cloth distance lambdas = +0.0F
bend lambdas = +0.0F
```

CPU 依 stable ID 升序清零；CUDA 对各非空数组按固定 family 顺序 launch clear。
同一 substep 的所有 solver iterations 复用累计 lambda。零 constraint family
不 launch kernel。

### 4.5 P1-2 固定 substep 时序

P1-2 在 P1-1 顺序上只加入一个固定阶段：

```text
1. clear all lambdas
2. integrate particles
3. classify cloth tears（只读 positions；每约束唯一写 activeFlags[id]）
4. repeat solverIterations:
     legacy distance
     active cloth distance
     supported-active bend
     collision
5. update velocities
```

断裂分类在 solver iterations 外每 substep 恰好执行一次。CUDA 可并行读取
positions，因为每个 thread 只写自己的 uint32 active flag；不使用浮点 atomic、
不做全局 compaction。CPU 按 ID 升序执行同一判据。

「邻域应力传播」不引入额外随机 damage 或未审定的阈值缩放：一个 edge 断裂后，
其 distance 和 supporting bend 都停止投影，后续固定子步的负载通过仍 active 的
warp/weft/shear 约束自然重分配，从而使相邻约束后续超阈。P1-2 集成测试必须证明
局部低阈值 notch 先断、随后相邻稳定 ID 在后续固定帧扩展；期望 broken-ID 集合与
首次断裂帧写成 literal，不能只断言“数量增加”。

---

## 5. C ABI v0.1

### 5.1 P1-2 是否需要新符号

结论：**需要**。只在 native 内把 active flag 清零不足以让 Unity 知道哪条模拟边
断裂；Unity 必须获得稳定 cloth-distance IDs，才能用调用 add 时保存的
`constraint ID → mesh edge` 映射更新粗网格裂口，并为 P1-3/P1-4 提供输入。

因此 v0.1 在 P1-1 就锁定并实现查询入口。P1-1 尚未执行断裂时它稳定返回空集合；
P1-2 只开始产生结果，不再新增 ABI 符号或 bump minor。

### 5.2 三个新增符号

```c
APX_API ApxResult APX_CALL apxAddClothDistanceConstraints(
    ApxWorldHandle world,
    const ApxClothDistanceConstraintDesc* constraints,
    uint32_t count,
    uint32_t* outFirstConstraintId) APX_NOEXCEPT;

APX_API ApxResult APX_CALL apxAddBendConstraints(
    ApxWorldHandle world,
    const ApxBendConstraintDesc* constraints,
    uint32_t count,
    uint32_t* outFirstConstraintId) APX_NOEXCEPT;

APX_API ApxResult APX_CALL apxGetBrokenClothDistanceConstraintIds(
    ApxWorldHandle world,
    uint32_t* outConstraintIds,
    uint32_t capacity,
    uint32_t* outCount) APX_NOEXCEPT;
```

broken-ID 查询语义：

1. 返回从 world 创建以来**累计** broken 的 cloth-distance IDs，严格升序；
   查询不消费事件，重复调用结果一致。
2. `outCount` 必须非 null。
3. `outConstraintIds == null && capacity == 0` 是合法 count-only 查询，成功并写
   required count。
4. `outConstraintIds == null && capacity > 0` 返回 invalid argument。
5. 非 null buffer 但 `capacity < required count` 返回 capacity exceeded，写
   required count，但不写任何 ID。
6. capacity 足够时完整复制并成功；零 broken count 时 buffer 可 null。
7. CPU 扫描 `activeFlags`；CUDA 在显式查询边界 sync/download active flags 后由
   host 按 ID 升序扫描，不在 GPU 用 atomic compaction。
8. 这是 Phase 1 GPU→CPU 状态回读兜底；实现处写
   `TODO(Phase 4 zero-copy/event interop)`。它不进入 resident perf 计时。
9. 使用 `validateUsableWorld`；terminal world 返回 sticky terminal result。
   查询不改变 topology/active flags。
10. 除步骤 5 的 capacity-exceeded 明确写 required count 外，invalid handle/state/
    argument、backend 或 numerical failure 都不写 `outCount` 或 caller buffer；
    成功时先完成 snapshot/scan，再一次提交 `outCount` 和全量 IDs。

### 5.3 版本和完整导出集合

```text
APX_ABI_VERSION_MAJOR = 0
APX_ABI_VERSION_MINOR = 1
```

v0.1 精确 12 个导出：

```text
apxGetAbiVersion
apxCreateWorld
apxDestroyWorld
apxAddParticles
apxAddDistanceConstraints
apxAddClothDistanceConstraints
apxAddBendConstraints
apxGetBrokenClothDistanceConstraintIds
apxSetColliderProxies
apxStep
apxMapParticleBuffer
apxUnmapParticleBuffer
```

九个 v0.0 符号、调用约定和已有 POD 的 size/offset 全部不变。特别是
`ApxDistanceConstraintDesc` 仍为 16 bytes，字段仍为 A/B/restLength/compliance。

### 5.4 四处必须同步的 exact-set

新增符号时以下四处必须在同一 native/Unity 变更链中保持完全一致：

1. `AdaptorPhysX_Native/src/abi/apx_c_api.def`
2. `AdaptorPhysX_Native/tests/cmake/verify_c_api_exports.cmake`
   （CTest 名：`c_api.exports`）
3. `AdaptorPhysX_Native/tools/sync_unity_plugin.ps1`
   的 `Assert-Exports::$expected`
4. `AdaptorPhysX/Assets/Plugins/AdaptorPhysX/Tests/EditMode/`
   `NativeWorldEditModeTests.cs` 的反射 expected set

`apx_c_api.h` 和 `apx_c_api.cpp` 当然也要声明/实现三个入口，但它们不是独立的
exact-set 守门副本。

### 5.5 会被 ABI v0.1 打挂或必须扩展的既有测试

必须明确更新：

- Unity
  `NativeWorldEditModeTests.AbiVersionMatchesLockedVersionZero`：
  现有 `minor == 0` 会失败；重命名为
  `AbiVersionMatchesLockedVersionZeroPointOne` 并断言 `0.1`。
- Unity `ManagedLayoutsMatchCAbiV0`：重命名为
  `ManagedLayoutsMatchCAbiVZeroPointOne`，保留所有旧断言并增加两个新 POD 的
  全字段 `SizeOf/OffsetOf`。
- Unity `NativeMethodsExposeExactlyTheLockedNineCdeclEntrypoints`：
  新 imports 会使 length/exact set 失败；重命名为
  `NativeMethodsExposeExactlyTheLockedTwelveCdeclEntrypoints`。
- native `c_api.exports`：DLL 新增导出后，旧 expected 9-set 必然失败。
- `sync_unity_plugin.ps1::Assert-Exports`：旧 9-set 会使 sync 失败。
- `tests/unit/c_api_exception_test.cpp`：为三个新入口增加 compile-time `noexcept`
  和 malformed-input exception-barrier 覆盖。
- `tests/unit/c_api_header_c_test.c`：增加两个 POD 的 C11 size/offset static
  assertions，并让纯 C 调用面编译三个新原型。
- `tests/unit/c_api_test.cpp`：现有 version test 跟随宏不会自动失败，但新增
  explicit `APX_ABI_VERSION_MINOR == 1` lock、三入口生命周期/输出不覆盖测试。
- native `apx_c_api.cpp`：增加两个 POD 的 `sizeof`、standard-layout assertions；
  这不是测试副本，但属于 ABI compile-time gate。

`hosts/min_c_host` 与九个旧符号的使用保持源码不变并继续通过，用作旧 consumer
后向兼容证明；不强迫旧 host 调用新 API。

### 5.6 ROADMAP decision log

P1-1 实现提交在 `ROADMAP.md` 追加 **DL-10**，内容锁定：

- C ABI v0.1 是严格 additive；
- 两个新 descriptor 的字段/size；
- 三个新符号及累计 sorted broken-ID 查询语义；
- v0.0 九符号/旧 POD 不变；
- P1-2 使用 v0.1 既有 query，不升 v0.2。

P1-4 的「topology seal 与运行时 particle split 如何共存」明确标为
**候选 DL-11**，不得复用 DL-10 或提前夹带进 P1-1/P1-2。

---

## 6. Unity 绑定计划

P1-1：

- `NativeTypes.cs` 增加 `ApxClothDirection : uint`、两个 24-byte sequential
  descriptor，并保留所有 v0.0 type 不变。
- `NativeMethods.cs` 增加三个 `DllImport`；全部
  `CallingConvention.Cdecl + ExactSpelling=true`。
- `NativeWorld` 增加：
  - `AddClothDistanceConstraints(ApxClothDistanceConstraintDesc[])`
  - `AddBendConstraints(ApxBendConstraintDesc[])`
  - count-only + caller-owned-buffer 形式的
    `GetBrokenClothDistanceConstraintIds(...)`
- managed world 保存 add 返回的 first ID；mesh component 保存 ID→edge 映射。
- P1-1 的 query smoke 断言 empty；P1-2 的 CPU/CUDA EditMode smoke 断言返回的
  exact IDs 与重复查询一致。
- 不新增 Unity 资产文件时不改任何 `.meta`；若后续确需新增 C# 文件，文件与
  `.meta` 同一提交。

P1-2 Unity 根据累计 broken IDs 更新 coarse edge 状态。实际 particle split 和
fine render mesh topology 仍属于 P1-4/P1-5，不在 P1-2 偷做。

---

## 7. 测试与验收

### 7.1 Unit：cloth distance / threshold

至少覆盖：

1. warp/weft/shear 三方向、per-constraint compliance、threshold 原值及
   `restLengthSquared/breakLengthSquared` 存取。
2. `restLength=2`、`breakThreshold=1.25` 必须预计算
   `restLengthSquared=4`、`breakLengthSquared=6.25`。
3. cloth `restLength == 0` 拒绝且 batch 无部分写入；新增独立回归证明 legacy
   `restLength == 0` 仍被接受。
4. threshold `<=1`、NaN、Inf；compliance 非法；direction 非法；product/square
   overflow 均拒绝。
5. P1-2 equality：`currentLengthSquared == breakLengthSquared` 必须断。
6. P1-2 below threshold：不触发。
7. P1-2 extreme compression：把当前端点压到完全重合
   (`currentLengthSquared=0 < restLengthSquared`) 后 classification 仍保持 active，
   world 不 poison。
8. broken constraint 重复 classification 保持 `0`，不会产生新事件/重排 ID。

### 7.2 Unit：bend

- §3.5 的 literal unit stencil/一次 solve 结果。
- 非平面 rest stencil 在 add 时存下有限 `E0>0`；未移动即求解时
  `C=E-E0` 为 bit-exact `+0.0F` 且不改状态。对同一 stencil 作刚体平移/旋转后，
  double reference 验证能量不变；不得改成存世界空间 `hRest`。
- unequal inverse masses 与 compliance 的独立 double/reference 计算。
- lambda 在同 substep 两次 iteration 持续，下一 substep 清成 `+0.0F`。
- fixed particle 用 `-0.0F invMass`，position/previous/velocity/invMass bits
  完全不变。
- rest geometry 覆盖：
  - 公共边长度 0；
  - triangle A 零面积；
  - triangle B 零面积；
  - 三点共线；
  - 每个构成 triangle 的粒子 pair 重合；
  - 两个 opposite 粒子彼此重合、但两个 triangle 各自仍非退化；
  - 近共面同向/反向 normal；
  - §3.4 的传统 cos 越界风险输入。
- rest 退化 case：返回 success/no-op，positions/lambda bits 不变，world 仍
  numerically valid，无 NaN/Inf。
- current geometry 另覆盖三角形共线与四点重合：断言结果有限、修正合法且 world
  不 poison；非驻点 case 必须产生非零 lambda/position correction，不能被当作
  退化 no-op；曲面 rest 压平的驻点按 §3.3 断言有限 lambda 与不动位置。
- supporting cloth ID 非法/端点不匹配 batch rollback；supporting edge broken 后
  bend 同 substep no-op。

### 7.3 Unit：stable-greedy 与固定层顺序

- 2-particle fixture 预期 colors：
  constraints `(0,1),(1,2),(2,3),(0,3)` →
  color 0 `[0,2]`、color 1 `[1,3]`。
- 4-particle fixture：
  bend 0 和 bend 2 共享任一 participant、bend 1 与二者无共享 →
  验证最小颜色与组内升序。
- dispatcher trace test 精确断言每 iteration：
  `legacy colors → cloth colors → bend colors → collision`。
- inactive constraints 不改变 color groups/order。

### 7.4 可量化各向异性

使用同一个 3×3、rest edge=1 的网格：

- 初始 x/y 两方向都放大到 1.2；
- 一个 corner 固定，无 gravity；
- `fixedDt=1/120`，一个 substep，8 iterations；
- warp compliance `0`；
- weft compliance `1e-2`；
- shear classification 在同批 storage test 覆盖，但本数值 fixture 不加 shear
  correction，避免混入方向耦合。

对所有非 fully-fixed warp/weft edges 计算
`strain = abs(currentLength-restLength)/restLength` 的平均值，断言：

```text
warpMeanStrain <= 0.02
weftMeanStrain >= 0.10
warpMeanStrain < 0.25 * weftMeanStrain
```

同时设置 warp `breakThreshold=1.60`、weft `2.00`，均高于 fixture 的 1.2
predicted stretch ratio；断言 threshold 与 breakLengthSquared 可观察且 P1-2
落地后第一个 substep 也不会使该 fixture 断裂。数值断言失败不得改成肉眼验收。

### 7.5 Legacy P0 bit-compatible 硬门

只含 legacy distance 的 world 必须走与 P0 完全相同的命令序列：

- cloth/bend count 为 0 时不 launch clear/solve/tear kernel；
- legacy distance 仍调用共享 helper 的同一表达式和 candidate commit 顺序；
- collision 相对 legacy distance 的位置不变。

以下既有 P0 测试文件**不作修改**，必须原样通过：

- `tests/determinism/fixed_step_determinism_test.cpp`
- `tests/determinism/cuda_distance_determinism_test.cpp`
- `tests/crosscheck/distance_cpu_cuda_test.cpp`
- 既有 C ABI determinism/crosscheck legacy fixtures

交审时附 `git diff --exit-code -- <上述文件>` 证明测试源未被改写，并记录四配置
结果。这是新分层没有破坏 P0 legacy-only 确定性的硬验收；不得通过更新 expected
或放宽容差“修复”回归。

### 7.6 新 determinism

新增含 warp/weft/shear、有效/退化 bend 和 fixed particles 的独立场景：

- CPU 同输入两次 60 frames，逐帧完整 state hash bit-exact；
- CUDA 同输入两次 60 frames，逐帧完整 state hash bit-exact；
- hash 覆盖 particles、previous positions、velocities、invMass、三类 lambda、
  active flags、directions、break derived values、schedule orders、accumulated time
  和 completed substeps。

P1-2 另把每个 constraint 的首次 broken substep 和每帧 cumulative broken-ID set
纳入 hash。

### 7.7 DL-4 CPU/CUDA crosscheck

独立 mild triangulated cloth scene：

- step 1：`atol=rtol=1e-5`；
- 不超过 60 frames：`atol=rtol=1e-4`；
- fixed particles 所有 FP32 bits exact；
- constraint counts、IDs、direction、active flags、schedule order、broken-ID set
  和首次断裂帧必须 exact，无离散容差。

阈值临界分歧策略选择「**crosscheck fixture 主动避开临界值**」，不引入量化，也
不提高 DL-4：

- 必断边在 classification 点满足
  `currentLengthSquared >= 1.21 * breakLengthSquared`；
- 必不断边满足
  `currentLengthSquared <= 0.81 * breakLengthSquared`；
- fixture/test 在执行断裂比较时同时断言该 margin 前置；不满足 margin 视为
  fixture 失效而不是放宽结果；
- CPU/CUDA broken IDs 和 broken frames 使用 `EXPECT_EQ`。

isometric K/qScale 只在 CPU 建模一次并上传，CUDA 不运行 cot/sqrt 预计算；热路径
只有加、乘、除和 dot/cross，不含 `acos`。因此弯曲主导场景仍必须守住 DL-4
`1e-4`，计划不预留更宽容差。

### 7.8 P1-2 裂口扩展

新增带局部低 threshold notch 的固定输入 cloth strip/patch：

- first broken ID 和 substep 是 literal；
- 断裂后 supporting bend 同 substep 停止；
- 后续至少一个共享端点的约束在 literal later substep 断裂；
- 每帧完整 cumulative ID set 是 literal、升序且重复 query 不消费；
- CPU/CUDA ID set 与首次断裂帧 exact。

若 fixture 需要校准，只能调整输入使其远离阈值；不得用 tolerance 比较离散结果。

### 7.9 Unity EditMode

- ABI 0.1；
- 两个 POD 的 `SizeOf/OffsetOf` 全字段；
- 精确 12 个 Cdecl/ExactSpelling imports；
- CPU add/step/query smoke；
- CUDA add/step/query smoke；本机 CUDA 可用后任何 BackendError 都是失败；
- broken-ID count-only、capacity-exceeded 不写 buffer、重复查询一致；
- 全套 0 failed、0 skipped、0 compile errors。

---

## 8. 独立 100k cloth+bend 性能 workload

不修改 `phase0_dl5_pure_distance_100k` 的代码、JSON、Markdown、阈值或 historical
observations。新增独立：

```text
benchmark = phase1_cloth_anisotropic_bend_100k
grid = 400 columns × 250 rows = 100,000 particles
fixed = top row
horizontal warp edges = 399*250 = 99,750
vertical weft edges = 400*249 = 99,600
one diagonal shear per quad = 399*249 = 99,351
total cloth distance constraints = 298,701
interior-edge bend constraints = 297,405
fixedDt = 1/120
substeps/frame = 2
solver iterations = 8
collision = off
warmup = 120 frames/window
sample = 600 frames/window
timed scope = pipeline step + sync
excluded = construction, K/qScale precompute/upload, broken-ID query, final readback
```

broken-ID query 另在 resident gate 之外测量
`sync + 298,701 activeFlags download (1,194,804 bytes) + stable host scan` 的单次
代价，并把实测值写到 Phase 4 TODO 与 P1-1 handoff；它不混入上述固定 workload。
审核修正后的 K=5 独立进程实测为
`0.5202 / 0.5160 / 0.5469 / 0.7602 / 0.5387 ms`，按最保守 median
记录为 `0.7602 ms`。

输入使用确定性小幅 z 扰动，使 bend solver 不只是全零 C 路径；rest lengths 从
初始位置计算。warp/weft/shear compliance 和 bend compliance 固定写进 benchmark
JSON；threshold 取远高于运行 strain 的有限值，P1-2 不产生断裂。

方法学沿用 DL-5/P0-10：

- absolute median `<= 8 ms`、nearest-rank p95 `< 16.667 ms` 是唯一 hard gate；
- baseline percentage 只作 review signal，不自动 fail；
- K≥5 个独立 benchmark process/window；
- 保留每个 window，不挑最快；
- conservative baseline 取最大 per-window median，其 p95 取同一个 window；
- 记录 GPU/显存、driver、CUDA、compute capability、MSVC、CMake、Ninja、sm、
  tested commit、每窗 raw median/p95/FPS；
- 独立写 `phase1_cloth_bend_*.json/.md`，不污染 DL-5 baseline。

若新 workload 未过绝对门禁，P1-1 标 `blocked`，报告真实数字和瓶颈；不得删 bend、
降低固定 workload 或改 DL-5 记录来制造通过。

---

## 9. 实施切分（仅在计划 APPROVE 后执行）

### 9.1 P1-1

1. 重读权威文档，确认 root/native/Unity 目标工作树无未确认改动。
2. 从批准基线创建 `feat/P1-1-cloth-anisotropy`；将 P1-1 置
   `doing / owner=codex`。
3. native 数据模型、generic coloring、共享 distance helper、CPU isometric bend。
4. CUDA buffers/kernel/固定分层 pipeline/snapshots。
5. ABI v0.1 三符号、12-export gates、C host/exception/layout tests、DL-10。
6. native unit/determinism/crosscheck/perf；四配置门禁。
7. Unity POD/PInvoke/NativeWorld/EditMode，先提交 managed source。
8. 遵守 §10 的 clean sync 顺序，最后提交 DLL。
9. handoff 写明 Task/What/Files/Tests/ABI/Acceptance/Open questions，P1-1 置
   `review`，不自行置 `done`。

### 9.2 P1-2

P1-1 获 `done` 后才认领 P1-2。P1-2 复用 v0.1 已存在的
`activeFlags/breakLengthSquared/supportingClothConstraint/query`，实现 §2.6 和
§4.5，不改 descriptor layout、不新增 ABI symbol、不 bump version。完成同样经过
native 四配置、Unity、sync 溯源和 CC review。

---

## 10. Native → Unity 溯源纪律

含新增 ABI 符号的任务严格按以下顺序：

1. 在 native 仓完成本任务代码、测试、`.def`、export test 和 sync
   `$expected`，运行 native 门禁并提交；native 必须 clean。
2. Unity managed POD/PInvoke/tests 先提交；Unity 必须 clean。
3. 才运行 `tools/sync_unity_plugin.ps1`。
4. sync 生成 DLL 后运行 Unity EditMode。
5. 根据脚本输出更新 Unity plugin README 的 native source baseline/SHA-256，
   最后单独提交 Unity DLL + 对应 README generated-artifact 记录。

sync 脚本 P1-0a P2 修订：

- 开头执行并打印 native `git rev-parse HEAD`；
- 打印 native dirty 状态；
- native dirty 时先 `Write-Warning`，随后 hard fail，禁止打包未提交源码；
- 写入 Unity 前检查 Unity worktree clean；dirty 时 hard fail；
- 结尾除现有 hash 外，输出可直接粘贴到 README 的 Markdown 行：

```text
- native source baseline: `<native full commit>`
- current packaged SHA-256:
  `<adaptorphysx SHA-256>`
- current packaged SHA-256:
  `<cudart64_12 SHA-256>`
```

- copy 前后继续验证两个 `.meta` hash 不变；
- `Assert-Exports::$expected` 与 §5.3 的 12-set 同步。

superproject 因 nested-repo commit 显示 gitlink pointer 变化不等于 native/Unity
worktree dirty；sync 的自动 clean gate检查两个实际 source/target nested repo。

---

## 11. 提交与停止条件

- 本计划提交只包含：
  - `docs/P1_1_P1_2_PLAN.md`
  - 已获用户授权纳入的 `docs/TASKS.md` P1-0a `review → done`，并同步修正当前阶段摘要
- commit message：
  `docs: revise P1-1/P1-2 plan [P1-1]`
- 本提交后停止，不建实现分支、不认领 P1-1、不修改 native/Unity。
- 只有 Claude Code 对本文件给出明确 `APPROVE`，才从
  `feat/P1-1-cloth-anisotropy` 开始 P1-1。
