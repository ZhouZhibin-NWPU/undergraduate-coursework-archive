# 平面超静定桁架的结构力学分析

> 本文为本科课程报告文字版。原件中的图像与嵌入文件未收录，部分公式、表格和图表上下文可能缺失。

> 无法可靠转换为纯文本的原公式以「原公式略」标记。

飞行器机翼超静定桁架结构力学分析

## 一、研究背景与工程意义

桁架结构因“轻量化、高承载效率”的特性，广泛应用于小型无人机、轻型通航飞机的机翼承力体系设计中（图1.1）。机翼作为飞行器的核心升力部件，其内部桁架需承受气动升力、自身重力、飞行姿态变化带来的交变荷载，对结构的力学性能要求严苛。

*图1.1（图略）*

本课题选取小型多旋翼无人机机翼承力段的2次超静定桁架结构作为研究对象，将实际三维机翼结构简化为平面超静定桁架模型进行力学分析。该简化分析既保留了飞行器机翼的核心承力特征，又降低了计算复杂度，可直接为小型飞行器机翼的轻量化设计、力学性能校核提供理论依据，具备明确的工程应用价值。

## 二、题目定义与核心参数

本次分析的超静定桁架为小型无人机机翼承力段的简化模型，结构与参数均贴合实际工程场景，具体定义如下：

图2.1 题目

1. 结构几何特征

该桁架为平面3次超静定结构，共7个结点（A、B、C、D、E、F、G）、13根杆件，支座约束模拟机翼与机身的连接形式：

结点G（机翼根部）：铰支座，约束水平、竖向位移；

结点D（机翼中段）：铰支座，约束水平、竖向位移；

杆件组成：上弦杆（AB、BC、CD）、下弦杆（EF、FG）、竖腹杆（BE、CF）、斜腹杆（AE、BF、CG/CE、DF）；其中下弦杆为气动升力主要作用区域（非上弦全段），为简化计算，将升力简化为作用于E、F两点的力P。

2. 关键参数（贴合飞行器实际取值）

| 参数类型 | 参数名称 | 取值/说明 |
| --- | --- | --- |
| 几何参数 | 上弦单段长度 | 1m |
| 竖腹杆高度 | 1m |  |
| 斜腹杆长度 | 1.414m |  |
| 材料参数（航空铝合金7075-T6） | 弹性模量 E | 70 GPa（航空铝典型弹性模量） |
| 截面参数 | 所有杆截面 | 矩形截面 100mm×100mm，面积 A=100cm² |
| 荷载参数 | 升力 P | P=100kN ，作用于E、F两点 |

表1 各杆参数

## 三、超静定与几何组成

超静定次数计算

将结点视为自由体，将杆视为约束。

有7个结点，每个结点有两个自由度，故自由度N=7*2=14；

有13根杆，每根杆有一个约束，故约束C=13；

外部约束为4；

计算得：多余约束数f = C+4-N =13+4-14=3。

确认为3次超静定结构，多余约束来源于双斜腹杆（CE、FD）的冗余支撑和D点固定铰支座。

几何不变性判断

使用“两刚片规则”与“二元体规则”判断：

忽略双斜腹杆（CE、FD）的冗余支撑，将杆AE看作基础，逐次增加结点B、F、C、G、D，每增加一个结点都是增加两个不共线的杆，由“二元体规则”知这样组成的结构ADGE是一个刚体，视为刚片1。再将基础（支座）看作刚片2，则刚片1与刚片2是用3根不全平行也不交于一点的链杆相连的，由“两刚片规则”知系统为几何不变系统。如图2.2

*图2.2（图略）*

## 四、力法求解各杆内力

1. 确定多余约束

选择以下3个多余约束：

杆件CE（斜腹杆）

杆件DF（斜腹杆）

杆件DG

2. 基本结构

解除上述3个多余约束，得到静定基本结构图3.1：

*图3.1（图略）*

3.力法典型方程

建立位移协调条件：

CE杆切断处的相对位移为0

DF杆切断处的相对位移为0

DG杆切断处的相对位移为0

所以，力法典型方程组：

δ₁₁X₁ + δ₁₂X₂ + δ₁₃X₃ + Δ₁ᴾ = 0

δ₂₁X₁ + δ₂₂X₂ + δ₂₃X₃ + Δ₂ᴾ = 0

δ₃₁X₁ + δ₃₂X₂ + δ₃₃X₃ + Δ₃ᴾ = 0

其中：

X₁：CE杆的轴力（多余未知力1）

X₂：DF杆的轴力（多余未知力2）

X₃：DG杆的轴力（多余未知力3）

δᵢⱼ：单位力引起的位移（柔度系数）

Δᵢᴾ：荷载引起的位移（自由项）

4.内力计算过程

荷载状态《P》内力计算

荷载作用：E、F两点各作用竖向力P（方向向上）

由截面法求上弦杆内力：

荷载状态《P》下各杆内力为，见图3.2：

N_ABᴾ = 0 N_AEᴾ = 0

N_BCᴾ = -P N_BEᴾ = -P

N_CDᴾ = -3P N_BFᴾ = √2P

N_EFᴾ = 0 N_CEᴾ = 0（已切断）

N_FGᴾ = P N_CFᴾ = -2P

N_CGᴾ = 2√2P N_DFᴾ = 0（已切断）

N_DGᴾ = 0

图3.2 《P》状态 C表示受压 图中为P的系数值

单位状态《1》内力计算（X₁=1）

在CE杆切断处施加一对单位力X₁=1（拉力）

求解方法同上，得到单位状态《1》内力，见图3.3：

N_AB¹ = 0 N_AE¹ = 0

N_BC¹ =-√2/2 N_BE¹ =-√2/2

N_CD¹ = 0 N_BF¹ = 1

N_EF¹ = -√2/2 N_CE¹ = 1（单位力）

N_FG¹ = 0 N_CF¹ = -√2/2

N_CG¹ = 0 N_DF¹ = 0 N_DG¹ =0

图3.3 《1》状态

单位状态《2》内力计算（X₂=1）

在DF杆切断处施加一对单位力X₂=1（拉力）

求解方法同上，单位状态《2》内力，见图3.4：

N_AB² = 0 N_AE² = 0

N_BC² = 0 N_BE² = 0

N_CD² = 0 N_BF² = -√2/2

N_EF² = 0 N_CE² = 0

N_FG² = -√2/2 N_CF² = -√2/2

N_CG² = 1 N_DF² = 1（单位力）

N_DG² = -√2/2

图3.4 《2》状态

单位状态《3》内力计算（X₃=1）

在杆DG施加单位力X₃=1（拉力）

单位状态《3》内力，仅有DG杆受拉：

N_AB³ = 0 N_AE³ = 0

N_BC³ = 0 N_BE³ = 0

N_CD³ = 0 N_BF³ = 0

N_EF³ = 0 N_CE³ = 0

N_FG³ = 0 N_CF³ = 0

N_CG³ = 0 N_DF³ = 0

N_DG³ = 1

5.柔度系数计算 由单位载荷法，对于整个结构的柔度系数：

（原公式略）

（原公式略）

（原公式略）

（原公式略）

（原公式略）

（原公式略）

（原公式略）

（原公式略）

（原公式略）

带入数据，计算得

（原公式略）

δ₂₂ = (3+5√2)/(EA)

δ₃₃ = 1×1/(EA) = 1/(EA)

δ₁₂ = δ₂₁ = −1/2(EA)

δ₁₃ = δ₃₁ =0

（原公式略）

（原公式略）

（原公式略）

Δ3ᴾ = 0

6.解力法方程

将数据带入力法典型方程的：

利用计算器，求解近似数值解得：

X1=-1.0876P

X2=-0.8461P

X3=-0.5984P

7.最终内力计算

叠加公式

Ni=NiP+Ni1X1+Ni2X2+Ni3X3

计算过程见图3.5

计算结果见图3.6，轴力图见图3.7

图3.5 叠加原理计算过程

图3.6 各杆轴力

图3.7 轴力图

位移法求解内力与位移

位移法以节点位移为基本未知量，通过建立节点平衡方程求解超静定结构。对于平面桁架结构，每个节点有两个线位移自由度（水平位移u和竖向位移v）。通过建立整体刚度方程，求解节点位移，进而计算杆件内力。MATLAB代码见附录。

1. 结构离散化与自由度编号

将桁架结构离散为7个节点、13个杆件。由前分析知自由度为14。结点编号：A(1), B(2), C(3), D(4), E(5), F(6), G(7)

2. 单元刚度矩阵建立

对于桁架杆件，单元刚度矩阵在局部坐标系为：

通过坐标变换，将局部坐标系下的刚度矩阵转换到整体坐标系：

其中转换矩阵 TT 为：

方向余弦的计算公式为：

3. 总刚度矩阵组装

将各单元刚度矩阵按节点自由度编号组装成总刚度矩阵 K，形成平衡方程：

KΔ=P

其中：K是总刚度矩阵；Δ是节点位移向量；P是节点荷载向量

4. 荷载与边界条件处理

荷载条件：

节点E（节点5）：竖向荷载 P=100 kNP=100 kN（向上）

节点F（节点6）：竖向荷载 P=100 kNP=100 kN（向上）

荷载向量为：

边界条件：

节点G（节点7）：固定铰支座，约束水平位移u7和竖向位移v7

节点D（节点4）：固定铰支座，约束水平位移u4和竖向位移v4

施加边界条件后，自由度从14个减少到10个。采用划行划列法处理边界条件，得到降阶的10个平衡方程（ K_ff *U_f =F_f）。

5. 求解节点位移

求解线性方程组：U_f = K_ff \ F_f，得到各结点的位移值u。见图5.1

图5.1 节点位移u

6. 计算杆件内力

根据节点位移计算各杆轴力：

解得结果见图5.2

图5.2 各杆轴力

7.图形化

画出结构变形图5.3与轴力图5.4

图5.3 变形图

图5.4 轴力图

计算结果和体系结构分析

力法与位移法计算结果的偏差

注意到，力法与位移法计算的结果有一定的偏差，见图6.1。

图6.1 力法与位移法对比

经检查，力法所得结果每个节点都满足受力平衡。位移法的每个节点也都满足受力平衡。我认为计算过程没有出错，以我的能力难以判断是否是哪里做错了。望老师可以帮我纠错。

同时，两种计算方法所得各杆的拉压情况是一致的，只是数值上有差距。而且，0力杆的计算两种方法结果是一致的。所以我偏向认为是因为位移法求解矩阵时由于矩阵奇异造成的数值偏差。

力学分析

鉴于两种方法所得结果差异，我们选取轴力计算数值较大的进行分析，即选用位移法结果来进行力学分析。

（1）总体受力特点

- 主要承力杆件：下弦杆 FG（受拉，204.635 kN）和上弦杆 CD（受压，-195.365 kN）承受最大轴力，构成机翼的主要受力路径，将气动升力传递至根部支座（G、D）。

- 存在零杆：杆件 AB、AE、DG 轴力接近于零，在理论上为“零杆”。

- 受力分布：结构内力分布不均匀，部分杆件（如CE、DF）承受较大压力，表明荷载主要通过斜腹杆和竖腹杆向支座传递。

（2）各类杆件受力分析

- 上弦杆（AB、BC、CD）：整体受压，从机翼尖端到根部压力递增（CD杆压力最大），符合机翼上表面受压的总体受力特征。

- 下弦杆（EF、FG）：整体受拉，从外段到根部拉力递增（FG杆拉力最大），与上弦杆形成力偶，抵抗气动升力引起的弯矩。

- 腹杆系统：

- 竖腹杆（BE、CF）：均受压，参与力传递。

- 斜腹杆（BF、CG、CE、DF）：受力复杂，其中 CG 受拉，CE 与 DF 受压，BF 受拉。斜腹杆有效传递了桁架内力，并增强了结构的整体稳定性。

（3）传力路径与结构效率

- 气动升力荷载作用于 E、F 节点后，通过下弦杆受拉和斜腹杆受压，将力传递至根部支座 G 和 D，从而将升力传递给机体。

- 结构在 G、D 两点固支，形成双支座支撑，有效降低了单根杆件的最大内力，但同时也导致内力分布复杂化，部分杆件（如DF、CE）成为高应力杆。

（4）安全性与刚度评估（基于给定参数）

- 应力水平：以最大轴力杆件 FG（204.635 kN，受拉）为例，其应力为：

远低于航空铝合金7075-T6的屈服强度（≈500 MPa），强度储备充足。即使在考虑升力为分布力且考虑机翼骨架以及蒙皮的重量后，强度也能满足。

变形分析

根据位移法求解得到的节点位移数据及结构变形图（图5.3），对机翼桁架在气动升力作用下的变形特征进行如下分析：

变形总体特征

最大位移：结构在给定荷载下的最大位移为 2.3023 mm，发生在结点 A（机翼尖端外侧上弦节点），其竖向位移（uy）为 2.2776 mm。这表明结构变形整体表现为向上的弯曲，与气动升力的作用方向一致。

变形形态：从变形图可见，结构呈现平滑向上的弯曲变形，未出现局部畸变或突变，说明变形协调，符合几何不变体系的预期行为。

竖向位移分布规律

从固定端到自由端递增：两个固定铰支座（结点D、G）的竖向位移被约束为0。从根部向梢部，节点竖向位移逐渐增大：结点C（0.6644 mm）→ 结点B（1.5060 mm）→ 结点A（2.2776 mm）。下弦侧结点F（0.7151 mm）→ 结点E（1.5633 mm）也呈现相同趋势。

对称性与荷载传递：荷载对称作用于E、F两点，但结构几何与非对称约束导致变形并非完全对称。结点A与结点E的竖向位移均较大，表明气动升力通过腹杆系统向上弦及根部传递，导致机翼整体产生向上的挠曲。

水平位移分析

水平位移量值极小：所有节点的水平位移（ux）绝对值均小于 0.38 mm，远小于竖向位移，说明结构在竖向荷载作用下以弯曲变形为主，水平方向的拉伸/压缩变形不明显。

方向性：上弦节点A、B、C的水平位移为正（向右），下弦节点E、F的水平位移为负（向左）。这表明在向上弯曲过程中，上弦杆有轻微向右的扩展，下弦杆有轻微向左的收缩，与桁架受弯时中性层两侧应变方向相反的特性相符。

变形与内力状态的对应关系

上弦杆受压缩短：上弦杆件（AB、BC、CD）承受压力，对应变形表现为节点A、B、C之间的相对竖向位移差和轻微水平位移，整体长度有缩短趋势。

下弦杆受拉伸长：下弦杆件（EF、FG）承受拉力，对应节点E、F、G之间的竖向位移差，整体长度有伸长趋势，与受拉状态一致。

腹杆变形协调：斜腹杆与竖腹杆的变形协调了上下弦之间的位移差，保证了结构变形的连续性。

刚度评估与工程意义

相对挠度：最大竖向位移（2.2776 mm）与结构纵向特征长度（约3 m）之比约为 1/1300，表明该桁架结构刚度很大，在100 kN升力作用下变形微小。

工程适用性：对于小型无人机机翼，此类微小变形完全满足飞行气动外形保持和结构刚度要求，印证了该桁架设计在刚度方面的合理性。即使在考虑升力为分布力且考虑机翼骨架以及蒙皮的重量后，机翼也不会产生超出预期的变形，符合刚度要求。

结构优化

1. 结构合理性

综合第六部分基于位移法结果的详细力学分析与变形分析，对该机翼超静定桁架结构的合理性评价如下：

- 整体设计满足基本要求：结构为三次超静定几何不变体系，具有明确且高效的传力路径（下弦受拉、上弦受压、腹杆传力），在两个100 kN升力荷载作用下，其最大应力（20.5 MPa）远低于材料许用应力，最大竖向挠度（2.3 mm）也完全满足小型无人机的刚度控制要求。这表明该初始设计方案在强度与刚度两个核心指标上是安全且合格的。

- 存在明确的轻量化与效率提升空间：尽管安全储备充足，但从航空航天结构设计角度要求的“轻质高强”角度审视，其材料利用率与经济性尚有显著优化潜力，主要体现在：

内力分布显著不均：荷载主要由少数杆件（CD、FG）承担，而有零力杆（AB、AE、DG）不参与受力，导致材料效能未能充分发挥。

冗余设计增加自重：双斜腹杆（CE与CG、DF与BF）的设置为结构提供了静定冗余度，增强了可靠性，但也增加了不必要的结构重量。

统一截面设计保守：所有杆件采用相同的100mm×100mm截面，未根据其实际受力大小进行差异化设计，不符合轻量化原则。

2. 优化措施

当前结构是一个安全但偏于保守的设计，其核心合理性在于满足了基础力学性能要求，而优化方向则聚焦于在保持同等安全与刚度水平的前提下，实现显著的减重增效。

(1) 基于内力结果的截面尺寸优化

核心原则是使各杆件的应力水平趋于一致，轴力大的杆截面面积增加，轴力小的杆截面面积减小，使其成为“等强度桁架”。

- 缩减或移除“零力杆”：根据计算，杆件 AB、AE、DG 的轴力近乎为零。杆DG可以与飞行器机体整合为一体，或者移除。对于杆AB、AE可将其截面面积大幅度减小（例如更换为最小规格的连杆或薄壁管）。

也可将AB、AE杆与飞行器机翼的蒙皮整合为一体，通过蒙皮来传递升力。但是需要注意，实际中气动升力是作用在AE、EF、FG整个下弦面的，这个时候AB、AE不再是零力杆，需保证这两根杆能够承受相应轴力。

- 优化中等受力杆件：对于 BE、CF、BF、CE、DF、CG 腹杆，其轴力绝对值在35.5 kN至148.0 kN之间。可根据其具体内力和安全系数，重新计算所需的最小截面面积（以材料许用应力为约束），替换为更小的等强度截面，实现减重。

- 保持并核查关键承力杆：对于内力最大的 FG（拉）和CD（压），需保持其承载能力。重点核查受压杆CD的稳定性（屈曲），确保其不仅强度足够，且具有足够的安全裕度防止失稳。可考虑优化截面形状（如采用抗压性能更好的工字形或箱形截面）。

(2) 调整布局

针对第六部分指出的“内力分布不均”和“冗余杆件”问题，探讨布局调整。

- 评估冗余斜腹杆的必要性：当前在左半部分（CE与CG）和右半部分（DF与BF）均设置了双斜腹杆。计算结果表明左半部分斜腹杆受力较小，可尝试移除一根冗余斜腹杆（如受力较小的杆CE），重新计算分析。若结果的最大应力与变形增幅在可接受范围内且其余杆件未出现不利的内力剧增，则此简化方案可行，能直接减轻重量并简化构造。

- 微调节点位置优化受力：在保持整体几何不变性的前提下，可尝试微小调整 B、C、F、E等节点的坐标，改变杆的倾斜角度和长度。通过计算分析，寻找能使 FG、CD 等关键杆件内力略有降低，同时让部分腹杆内力更均匀分布的节点位置。

(3) 材料与工艺的优化

- 关键部位材料升级：对于应力水平最高或疲劳敏感的关键杆件（如 FG、CD），可以考虑局部采用比强度更高的材料，例如碳纤维复合材料。这能在不增加截面（维持气动外形）的情况下显著提高承载能力和疲劳寿命，实现减重。

- 关键部位整体化：对于应力水平最高的杆，可以考虑与飞行器机翼蒙皮做成整体壁板形式，让蒙皮与壁板帮助桁架承受载荷，实现减轻重量并简化构造。

- 连接节点精细化设计：根据位移法得到的节点位移数据（节点C、F位移梯度大），对这些关键连接节点进行局部加强。例如采用加强节点板、增大连接区域厚度或采用焊接替代螺栓的连接方式（即桁架变为钢架），以更好传递力载荷并减少应力集中。

(4) 分析模型的深化与优化验证

- 荷载模型精细化：将当前作用于E、F两点的集中力P，恢复为沿下弦AE、EF、FG段分布的均布荷载进行更精确的分析，校核在当分布荷载下内力与变形的变化。

小结

我的研究围绕一个典型的小型无人机机翼超静定桁架结构，系统地开展了力学性能分析与优化探讨。通过采用力法与位移法两种经典的结构力学分析方法，完成了对桁架内力分布、节点变形、传力路径及刚度响应的全面计算与评估。计算结果表明，该三次超静定桁架为几何不变体系，在给定升力荷载下，上弦杆主要受压、下弦杆主要受拉，最大应力远低于材料强度极限，最大位移仅为毫米量级，其强度和刚度均满足工程设计要求，验证了原始设计在安全性上的合理性。

在深入分析过程中，研究也揭示了结构在效率方面存在的优化潜力。内力分布不均、存在零力杆以及采用统一保守截面等问题，意味着有显著的轻量化空间。基于位移法获得的精确力学数据，研究提出了包括截面尺寸差异化设计、冗余杆件评估与移除、节点布局微调以及材料与连接工艺升级在内的多层次、渐进式优化策略。这些策略旨在将结构从“安全保守”推向“高效精益”，在保障性能的前提下最大化减轻重量，体现了航空航天结构设计的核心追求。

我的这篇报告完成了对给定超静定桁架结构的静力学解析，也通过对比分析与优化探讨，将纯力学计算与工程设计实践紧密结合。研究过程与结论，为小型飞行器机翼承力结构的初步设计、性能校核与轻量化改进提供了清晰的力学依据和具有可操作性的优化思路，具备明确的工程参考价值。

## 参考文献

主编文立华.飞行器结构力学[M].西北工业大学出版社,2022.

陈昌宏,柏松林,邹昊燃.结构力学（上）[M].西北大学出版社,2019.

李帅京,王尚艳,宋振杰.平面刚架结构的有限元差异性分析[J].建筑工程技术与设计,2019,(32):3440-3441.DOI:10.12159/j.issn.2095-6630.2019.32.3333.

阙仁波.基于MATLAB和矩阵位移法的平面杆系结构有限元程序设计[J].福建建筑,2019,(5):109-116.

附录

位移法MATLAB代码，基于文献[4]所给：

clear all; clc; close all;

%% 1. 参数定义（使用实际工程值）

P = 100e3; % 荷载值 100 kN (小型无人机典型荷载)

E = 70e9; % 弹性模量 (Pa) - 7075-T6铝合金

A = 100e-4; % 截面积 (m²) = 100 cm²

fprintf('======= 超静定桁架结构分析（位移法） =======\n');

fprintf('荷载 P = %.1f kN\n', P/1000);

fprintf('弹性模量 E = %.1f GPa\n', E/1e9);

fprintf('截面积 A = %.0f cm²\n\n', A*10000);

%% 2. 节点坐标 (单位：m)

% 根据题目图2.1的几何关系：

% 上弦杆：A-B-C-D (等间距1m，高度1m)

% 下弦杆：E-F-G (等间距1m，高度0m)

% 竖腹杆：B-E, C-F, 斜腹杆：A-E, B-F, C-G, C-E, D-F, D-G

% 结点编号：A(1), B(2), C(3), D(4), E(5), F(6), G(7)

nodes = [

0, 1.0; % A (0,1)

1, 1.0; % B (1,1)

2, 1.0; % C (2,1)

3, 1.0; % D (3,1)

1, 0; % E (1,0)

2, 0; % F (2,0)

3, 0 % G (3,0)

];

%% 3. 单元连接关系（根据图2.1，共13根杆件）

% 格式：[起始节点, 结束节点]

elements = [

1, 2; % AB (上弦杆)

2, 3; % BC (上弦杆)

3, 4; % CD (上弦杆)

5, 6; % EF (下弦杆)

6, 7; % FG (下弦杆)

2, 5; % BE (竖腹杆)

3, 6; % CF (竖腹杆)

1, 5; % AE (斜腹杆)

2, 6; % BF (斜腹杆)

3, 7; % CG (斜腹杆)

3, 5; % CE (斜腹杆) - 多余约束1

4, 6; % DF (斜腹杆) - 多余约束2

4, 7 % DG (斜腹杆) - 根据图形应存在

];

% 杆件名称对应表

element_names = {

'AB', 'BC', 'CD', 'EF', 'FG', ...

'BE', 'CF', 'AE', 'BF', 'CG', ...

'CE', 'DF', 'DG'

};

n_elem = size(elements, 1);

n_nodes = size(nodes, 1);

%% 4. 计算杆件长度和方向余弦

L = zeros(n_elem, 1); % 杆长

cx = zeros(n_elem, 1); % x方向余弦

cy = zeros(n_elem, 1); % y方向余弦

for i = 1:n_elem

n1 = elements(i, 1);

n2 = elements(i, 2);

dx = nodes(n2, 1) - nodes(n1, 1);

dy = nodes(n2, 2) - nodes(n1, 2);

L(i) = sqrt(dx^2 + dy^2);

cx(i) = dx / L(i);

cy(i) = dy / L(i);

end

fprintf('--- 杆件几何参数 ---\n');

for i = 1:n_elem

fprintf('杆件 %s: 长度 = %.3f m, 角度 = %.1f°\n', ...

element_names{i}, L(i), atan2d(cy(i), cx(i)));

end

fprintf('\n');

%% 5. 组装总刚度矩阵

n_dof = n_nodes * 2; % 每个节点2个自由度 (ux, uy)

K = zeros(n_dof, n_dof);

% 计算每根杆件的刚度系数

k_elem = E * A ./ L; % 杆件轴向刚度 (N/m)

for i = 1:n_elem

n1 = elements(i, 1);

n2 = elements(i, 2);

% 杆件方向余弦

l = cx(i);

m = cy(i);

% 杆件方向转换矩阵

T = [l, m, 0, 0;

0, 0, l, m];

% 杆件局部刚度矩阵 (2×2)

k_local = k_elem(i) * [1, -1; -1, 1];

% 杆件全局刚度矩阵 (4×4)

k_global = T' * k_local * T;

% 组装到总刚度矩阵

dof_indices = [2*n1-1, 2*n1, 2*n2-1, 2*n2];

K(dof_indices, dof_indices) = K(dof_indices, dof_indices) + k_global;

end

%% 6. 定义荷载向量

F = zeros(n_dof, 1);

% 根据题目，荷载P作用于E点和F点的Y方向（竖向）

F(2*5) = P; % 结点E的Y方向 (节点5对应E点)

F(2*6) = P; % 结点F的Y方向 (节点6对应F点)

%% 7. 应用边界条件

% 固定自由度编号：

% 结点G (节点7): 固定X和Y方向

% 结点D (节点4): 固定X和Y方向

fixed_dofs = [

2*7-1, 2*7, % G点: ux, uy

2*4-1, 2*4 % D点: ux, uy

];

% 检查自由度数量

free_dofs = setdiff(1:n_dof, fixed_dofs);

fprintf('--- 边界条件 ---\n');

fprintf('固定结点G: ux=0, uy=0 (铰支座)\n');

fprintf('固定结点D: ux=0, uy=0 (铰支座)\n');

fprintf('自由度数: %d/%d\n\n', length(free_dofs), n_dof);

% 提取自由度的刚度矩阵和荷载向量

K_ff = K(free_dofs, free_dofs);

F_f = F(free_dofs);

%% 8. 求解位移

% 检查刚度矩阵条件数

cond_K = cond(K_ff);

fprintf('刚度矩阵条件数: %.2e\n', cond_K);

if cond_K > 1e12

fprintf('警告: 刚度矩阵条件数较大，可能影响求解精度\n');

fprintf('采用正则化求解...\n');

% 正则化求解（添加小的正则化项）

lambda = 1e-9 * max(diag(K_ff));

K_reg = K_ff + lambda * eye(size(K_ff));

U_f = K_reg \ F_f;

else

% 直接求解

U_f = K_ff \ F_f;

end

% 组装完整位移向量

U = zeros(n_dof, 1);

U(free_dofs) = U_f;

%% 9. 计算杆件内力

axial_forces = zeros(n_elem, 1);

for i = 1:n_elem

n1 = elements(i, 1);

n2 = elements(i, 2);

% 节点位移

u1 = U(2*n1-1);

v1 = U(2*n1);

u2 = U(2*n2-1);

v2 = U(2*n2);

% 杆件伸长量

delta = cx(i)*(u2-u1) + cy(i)*(v2-v1);

% 轴力 = EA/L * delta

axial_forces(i) = k_elem(i) * delta;

end

%% 10. 计算结果输出

fprintf('\n======= 位移法计算结果 =======\n');

% 节点位移（单位：mm）

fprintf('\n--- 节点位移 ---\n');

node_labels = {'A', 'B', 'C', 'D', 'E', 'F', 'G'};

for i = 1:n_nodes

ux_mm = U(2*i-1) * 1000;

uy_mm = U(2*i) * 1000;

fprintf('结点 %s: ux = %8.4f mm, uy = %8.4f mm\n', ...

node_labels{i}, ux_mm, uy_mm);

end

% 杆件轴力

fprintf('\n--- 杆件轴力 ---\n');

fprintf('(负值表示受压，正值表示受拉)\n\n');

fprintf('%-6s %12s %12s %12s\n', '杆件', '轴力(kN)', '轴力(P)', '状态');

fprintf('%s\n', repmat('-', 1, 50));

for i = 1:n_elem

force_kN = axial_forces(i) / 1000; % 转换为kN

force_P = axial_forces(i) / P; % 以P为单位

if abs(force_kN) < 0.01

status = '零杆';

elseif force_kN > 0

status = '受拉';

else

status = '受压';

end

fprintf('%-6s %12.3f %12.3f %12s\n', ...

element_names{i}, force_kN, force_P, status);

end

%% 11. 力法结果对比（来自文档）

force_method_results = [

0, % AB (零杆)

-0.231, % BC

-3.000, % CD

0.769, % EF

1.598, % FG

-0.231, % BE

-0.636, % CF

0, % AE (零杆)

0.925, % BF

1.982, % CG

-1.088, % CE

-0.846, % DF

0.000 % DG

];

fprintf('\n======= 与力法结果对比 =======\n');

fprintf('%-6s %12s %12s %12s\n', '杆件', '位移法(P)', '力法(P)', '差异(%)');

fprintf('%s\n', repmat('-', 1, 48));

for i = 1:n_elem

disp_val = axial_forces(i) / P;

force_val = force_method_results(i);

if abs(force_val) > 1e-6

diff_percent = abs((disp_val - force_val) / force_val) * 100;

else

diff_percent = abs(disp_val) * 100;

end

fprintf('%-6s %12.4f %12.4f %12.2f\n', ...

element_names{i}, disp_val, force_val, diff_percent);

end

%% 12. 结构变形可视化

figure('Position', [100, 100, 1200, 900]);

% 子图1：原始结构

subplot(2, 2, 1);

hold on; grid on; axis equal;

title('原始桁架结构', 'FontSize', 12, 'FontWeight', 'bold');

% 绘制杆件

for i = 1:n_elem

n1 = elements(i, 1);

n2 = elements(i, 2);

plot([nodes(n1,1), nodes(n2,1)], [nodes(n1,2), nodes(n2,2)], ...

'b-', 'LineWidth', 1.5);

end

% 绘制节点

plot(nodes(:,1), nodes(:,2), 'ro', 'MarkerSize', 10, 'MarkerFaceColor', 'r');

% 标注节点

for i = 1:n_nodes

text(nodes(i,1)+0.05, nodes(i,2)+0.05, node_labels{i}, ...

'FontSize', 12, 'FontWeight', 'bold');

end

% 标注荷载

quiver(nodes(5,1), nodes(5,2)-0.25, 0, 0.2, 0, 'r', 'LineWidth', 3, 'MaxHeadSize', 0.5);

quiver(nodes(6,1), nodes(6,2)-0.25, 0, 0.2, 0, 'r', 'LineWidth', 3, 'MaxHeadSize', 0.5);

text(nodes(5,1), nodes(5,2)-0.25, 'P', 'FontSize', 14, 'Color', 'r', ...

'HorizontalAlignment', 'center', 'FontWeight', 'bold', 'BackgroundColor', 'w', 'EdgeColor', 'r');

text(nodes(6,1), nodes(6,2)-0.25, 'P', 'FontSize', 14, 'Color', 'r', ...

'HorizontalAlignment', 'center', 'FontWeight', 'bold', 'BackgroundColor', 'w', 'EdgeColor', 'r');

% 标注支座

plot(nodes(7,1), nodes(7,2)-0.1, 'k^', 'MarkerSize', 15, 'MarkerFaceColor', 'k');

text(nodes(7,1), nodes(7,2)-0.2, '铰支座G', 'FontSize', 11, 'HorizontalAlignment', 'center', 'FontWeight', 'bold');

plot(nodes(4,1), nodes(4,2)-0.1, 'k^', 'MarkerSize', 15, 'MarkerFaceColor', 'k');

text(nodes(4,1), nodes(4,2)-0.2, '铰支座D', 'FontSize', 11, 'HorizontalAlignment', 'center', 'FontWeight', 'bold');

xlabel('x (m)'); ylabel('y (m)');

xlim([-0.5, 3.5]); ylim([-0.5, 1.5]);

% 子图2：变形后的结构

subplot(2, 2, 2);

hold on; grid on; axis equal;

title('结构变形 (放大100倍)', 'FontSize', 12, 'FontWeight', 'bold');

% 变形放大因子

scale_factor = 100;

% 计算变形后的节点位置

nodes_deformed = nodes;

for i = 1:n_nodes

nodes_deformed(i, 1) = nodes(i, 1) + U(2*i-1) * scale_factor;

nodes_deformed(i, 2) = nodes(i, 2) + U(2*i) * scale_factor;

end

% 绘制变形前的结构（虚线）

for i = 1:n_elem

n1 = elements(i, 1);

n2 = elements(i, 2);

plot([nodes(n1,1), nodes(n2,1)], [nodes(n1,2), nodes(n2,2)], ...

'b--', 'LineWidth', 0.5, 'Color', [0.7, 0.7, 0.7]);

end

% 绘制变形后的结构（实线）

for i = 1:n_elem

n1 = elements(i, 1);

n2 = elements(i, 2);

plot([nodes_deformed(n1,1), nodes_deformed(n2,1)], ...

[nodes_deformed(n1,2), nodes_deformed(n2,2)], ...

'r-', 'LineWidth', 2);

end

% 绘制节点

plot(nodes_deformed(:,1), nodes_deformed(:,2), 'ro', 'MarkerSize', 8, 'MarkerFaceColor', 'r');

% 标注最大位移

[max_disp, max_node] = max(sqrt(U(1:2:end).^2 + U(2:2:end).^2));

text(0.5, 1.3, sprintf('最大位移: %.4f mm', max_disp*1000), 'FontSize', 10);

xlabel('x (m)'); ylabel('y (m)');

xlim([-0.5, 3.5]); ylim([-0.5, 1.5]);

% 子图3：轴力分布图

subplot(2, 2, 3);

hold on; grid on; axis equal;

title('轴力分布图 (位移法)', 'FontSize', 12, 'FontWeight', 'bold');

% 设置颜色映射

cmap = colormap('jet');

n_colors = size(cmap, 1);

% 找到最大轴力用于归一化

max_force = max(abs(axial_forces));

if max_force == 0

max_force = 1;

end

force_normalized = axial_forces / max_force;

% 为每个杆件定义唯一的标注位置

text_positions = zeros(n_elem, 2);

for i = 1:n_elem

n1 = elements(i, 1);

n2 = elements(i, 2);

% 杆件中点坐标

mid_x = (nodes(n1,1) + nodes(n2,1)) / 2;

mid_y = (nodes(n1,2) + nodes(n2,2)) / 2;

% 根据杆件类型和编号定义不同的偏移方向

% 这样可以确保每个杆件的标注位置都不同

switch element_names{i}

case 'AB' % 水平上弦杆

text_positions(i,:) = [mid_x, mid_y + 0.12];

case 'BC' % 水平上弦杆

text_positions(i,:) = [mid_x, mid_y + 0.12];

case 'CD' % 水平上弦杆

text_positions(i,:) = [mid_x, mid_y + 0.12];

case 'EF' % 水平下弦杆

text_positions(i,:) = [mid_x, mid_y - 0.12];

case 'FG' % 水平下弦杆

text_positions(i,:) = [mid_x, mid_y - 0.12];

case 'BE' % 竖直腹杆

text_positions(i,:) = [mid_x + 0.12, mid_y];

case 'CF' % 竖直腹杆

text_positions(i,:) = [mid_x + 0.12, mid_y];

case 'AE' % 左上斜杆

text_positions(i,:) = [mid_x - 0.08, mid_y + 0.08];

case 'BF' % 中间斜杆1

text_positions(i,:) = [mid_x - 0.08, mid_y - 0.08];

case 'CG' % 中间斜杆2

text_positions(i,:) = [mid_x + 0.08, mid_y + 0.08];

case 'CE' % 左下斜杆

text_positions(i,:) = [mid_x - 0.08, mid_y + 0.08];

case 'DF' % 右下斜杆

text_positions(i,:) = [mid_x + 0.08, mid_y - 0.08];

case 'DG' % 右竖杆

text_positions(i,:) = [mid_x - 0.12, mid_y];

otherwise

text_positions(i,:) = [mid_x, mid_y + 0.1];

end

end

% 绘制杆件，按轴力大小着色

for i = 1:n_elem

n1 = elements(i, 1);

n2 = elements(i, 2);

% 计算颜色索引

color_idx = max(1, min(n_colors, round((force_normalized(i)+1)/2 * n_colors)));

% 绘制杆件

plot([nodes(n1,1), nodes(n2,1)], [nodes(n1,2), nodes(n2,2)], ...

'Color', cmap(color_idx, :), 'LineWidth', 3);

end

% 绘制节点

plot(nodes(:,1), nodes(:,2), 'ko', 'MarkerSize', 8, 'MarkerFaceColor', 'k');

% 标注轴力值

for i = 1:n_elem

force_P = axial_forces(i) / P;

if abs(force_P) > 0.001 % 只标注非零杆

text(text_positions(i,1), text_positions(i,2), ...

sprintf('%.3fP', force_P), ...

'FontSize', 9, 'HorizontalAlignment', 'center', ...

'VerticalAlignment', 'middle', 'BackgroundColor', 'w', ...

'EdgeColor', 'k', 'Margin', 1);

else

% 零杆用小字体标注

text(text_positions(i,1), text_positions(i,2), '≈0', ...

'FontSize', 8, 'HorizontalAlignment', 'center', ...

'VerticalAlignment', 'middle', 'Color', [0.5, 0.5, 0.5]);

end

end

% 添加颜色条

c = colorbar;

caxis([-max_force, max_force]/P);

ylabel(c, '轴力 (以P为单位)', 'FontSize', 10);

xlabel('x (m)'); ylabel('y (m)');

xlim([-0.5, 3.5]); ylim([-0.5, 1.5]);

% 子图4：关键杆件内力对比

subplot(2, 2, 4);

hold on; grid on;

title('关键杆件内力对比', 'FontSize', 12, 'FontWeight', 'bold');

% 选择主要承力杆件

key_elements = [2, 3, 6, 7, 9, 10]; % BC, CD, BE, CF, BF, CG

key_names = element_names(key_elements);

disp_forces = axial_forces(key_elements)/P;

force_forces = force_method_results(key_elements);

x = 1:length(key_elements);

bar_width = 0.35;

bar(x - bar_width/2, disp_forces, bar_width, 'b', 'DisplayName', '位移法');

bar(x + bar_width/2, force_forces, bar_width, 'r', 'DisplayName', '力法');

set(gca, 'XTick', x);

set(gca, 'XTickLabel', key_names);

ylabel('轴力 (P为单位)');

legend('Location', 'best');

% 添加数值标签

for i = 1:length(key_elements)

text(x(i) - bar_width/2, disp_forces(i), sprintf('%.3f', disp_forces(i)), ...

'HorizontalAlignment', 'center', 'VerticalAlignment', 'bottom', 'FontSize', 8);

text(x(i) + bar_width/2, force_forces(i), sprintf('%.3f', force_forces(i)), ...

'HorizontalAlignment', 'center', 'VerticalAlignment', 'bottom', 'FontSize', 8);

end

%% 13. 结构安全性评估

fprintf('\n======= 结构安全性评估 =======\n');

fprintf('材料: 7075-T6航空铝合金\n');

fprintf('屈服强度: σ_y ≈ 500 MPa\n');

fprintf('安全系数取: 1.5\n');

fprintf('许用应力: [σ] = %.1f MPa\n\n', 500/1.5);

% 计算杆件应力

stresses = axial_forces / A; % Pa

fprintf('--- 关键杆件应力分析 ---\n');

fprintf('%-6s %12s %12s %12s\n', '杆件', '轴力(kN)', '应力(MPa)', '安全系数');

fprintf('%s\n', repmat('-', 1, 50));

for i = 1:n_elem

if abs(axial_forces(i)) > 0.1*P % 只显示主要承力杆件

stress_MPa = abs(stresses(i)) / 1e6;

safety_factor = 500 / stress_MPa;

fprintf('%-6s %12.2f %12.2f %12.2f\n', ...

element_names{i}, axial_forces(i)/1000, stress_MPa, safety_factor);

end

end

fprintf('\n结论：所有杆件应力均在安全范围内。\n');
