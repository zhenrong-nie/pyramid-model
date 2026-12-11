# Pyramid-27：底边 27、面倾角 51.8° 的正四棱锥几何复算与"角度真实性"核查

**A geometric re-computation of a square pyramid with base edge 27 and slope 51.8°, and a
check of what the "51.8°" figure actually represents**

作者 / Author: **NIE, Zhenrong** (independent researcher, 独立研究者)
日期 / Date: 2026-12-08　版本 / Version: 1.1（v1.0 发表于 2026-12-06）
许可 / License: CC BY 4.0

> **AI 辅助声明 / AI assistance statement**
> 本作品在 AI 助手协助下完成（计算脚本编写、数值核验、文稿起草与元数据整理）。全部内容已由作者本人逐条审核，作者对全部内容承担全部责任。AI 未被列为作者，亦未参与任何研究判断。
> This work was prepared with the assistance of an AI assistant (computation scripting, numerical verification, drafting and metadata preparation). The author has reviewed all content and takes full responsibility for it. No AI system is listed as an author, and no AI system made any research judgement.

---

## 摘要 / Abstract

**中文**　本研究以底边 `a = 27`（无量纲单位 u）、面倾角 `θ = 51.8°` 为正四棱锥模型，复算了高、斜高、侧棱、体积、侧面积、棱面二面角等全部几何量，并给出两组各 31 行的敏感度扫描表。核心结论不是这组数字本身，而是 **51.8° 这个角度到底是什么**：胡夫金字塔实测面倾角为 51°50′40″（51.84444°），埃及标准坡度 seked 5 掌 2 指换算为 51.84277°，而 51.8° 比二者都低 0.04277°（2.566 角分）。这 2.566 角分在 `a = 27` 上损失 0.1535 % 的高度，在胡夫实际尺度上则相当于 **0.2250 m**——一到两层外壳石料。据此，用四舍五入的十进制角度反推古建坡度不稳健，应以 seked 或"高/底边"原始值为准。附带否证了"金字塔含 π"的说法：周长/高之比 `8/tan θ` 只与坡度有关、与底边无关，精确等于 2π 的角度是 51.853974°，比 seked 5.5 更陡，因此取 51.8° 反而使该比值偏离 2π 达 5 倍。

**English**　This dataset reconstructs a right square pyramid with base edge `a = 27` (unit-neutral, "u") and face slope `θ = 51.8°`, recomputing every derived quantity (height, slant height, lateral edge, volume, areas, face dihedral) and tabulating two 31-row sensitivity scans. The substantive result is not the numbers themselves but **what "51.8°" actually is**: the surveyed slope of Khufu is 51°50′40″ (51.84444°) and the canonical Egyptian seked of 5 palms 2 fingers converts to 51.84277°, so 51.8° lies 0.04277° (2.566 arcmin) below both. That gap costs 0.1535 % of the height at `a = 27` and **0.2250 m** at Khufu's real scale — one to two courses of casing stones. Rounded decimal angles are therefore an unsafe basis for inferring ancient slopes; the seked or the raw height/base pair is sturdier. The "pi in the pyramid" claim is also disconfirmed: `perimeter/height = 8/tan θ` depends on slope alone, equals `2π` exactly at 51.853974° — *steeper* than seked 5.5 — so rounding to 51.8° pushes the ratio about five times further from `2π`.

**关键词 / Keywords**: square pyramid; slope angle; seked; Khufu; Giza; geometry; sensitivity analysis; reproducibility

---

## 1. 研究问题

用户给定的两个参数是 **底边 27** 与 **倾角 51.8°**，且 51.8° 常被当作"胡夫金字塔的角度"引用。本数据集做两件事：

1. 把这组参数能推出的全部几何量精确算出并公开可复算；
2. 核查 51.8° 与被引用的两个"真值"之间的关系，量化差异的工程含义。

## 2. 定义与公式

设底边 `a`，半底 `b = a/2`，`θ` 为**面倾角**——三角面与底面在垂直剖面内的夹角（埃及学标准定义）。

| 量 | 公式 | `a=27, θ=51.8°` |
|---|---|---|
| 高 `H` | `b·tan θ` | **17.155440** |
| 斜高 `l` | `b / cos θ` | 21.830234 |
| 侧棱 `E` | `√(H² + 2b²)` | 25.667277 |
| 底对角线 `D` | `a√2` | 38.183766 |
| 体积 `V` | `a²H/3` | 4168.771895 |
| 侧面积 `S_lat` | `2al` | 1178.832638 |
| 总表面积 `S_tot` | `a² + 2al` | 1907.832638 |
| 侧棱对底面倾角 `ε` | `atan(H/(b√2))` | 41.941991° |
| 相邻面二面角 `δ` | `arccos(−cos²θ)` | 112.484218° |
| seked（掌） | `7 / tan θ` | 5.508457（5 掌 2.034 指） |

单位：以上均为 **u**（无量纲长度单位）。二面角公式的推导与两个极限验证见 `notes.md` 第 1 节。

## 3. 核心发现：51.8° 不是胡夫的角度

三个常被混为一谈的角度：

| 名称 | 数值 | 来源 |
|---|---|---|
| 胡夫实测面倾角（Petrie 1883） | 51.84444° = 51°50′40″ | 二手文献转引的测量值 |
| 埃及标准坡度 seked 5 掌 2 指 | 51.84277° = 51°50′34″ | `arctan(7/5.5)` |
| **本研究参数** | **51.80000°** | 研究设定 |

51.8° 比上述两个"真值"低 **0.04277° = 2.566 角分**。其代价：

- `a = 27`：高度少 **0.026378 u = 0.1535 %**，体积同比少 0.1535 %。
- 胡夫尺度（`a = 230.33 m`）：高度少 **0.2250 m**，约一到两层外壳石料。
- 换算回 seked：51.8° 对应 **5 掌 2.034 指**，比标准 5 掌 2 指平 0.034 指。

同时成立、且并不矛盾的两句话是：**51.8° 是埃及标准坡度一个极好的十进制近似**（误差 0.034 指），同时**它确实不是胡夫金字塔被记录的那个角度**。

## 4. 否证"金字塔含 π"

周长/高 = `4a / ((a/2)tan θ)` = **`8/tan θ`**，底边被约掉——**该比值只由坡度决定**（自检 6 用 `a=7` 与 `a=27` 得同一比值验证了这一点）。

精确等于 `2π` 的条件是 `tan θ = 4/π`，即 **θ = 51.853974° = 51°51′14.3″**。实测偏离：

| 坡度 | θ | 偏离 2π |
|---|---|---|
| 本研究 51.8° | 51.800000° | **+0.1941 %** |
| seked 5.5 | 51.842773° | +0.0402 % |
| 胡夫 Petrie | 51.844444° | +0.0342 % |
| π 精确坡度 | 51.853974° | 0 % |

结论有二：其一，2π 附近的比值是**任何接近 seked 5.5 的坡度的算术必然结果**，不是独立信号；其二，π 精确坡度比 seked 5.5 **更陡**，所以把角度取成 51.8° 会让该比值偏离 2π 约 5 倍——若真有什么在编码 π，51.8° 是取错了方向。

## 5. 正确性验证

脚本内置 7 项运行时自检，任一失败即抛 `AssertionError` 终止，当前 **7/7 通过**：正八面体二面角 `arccos(−1/3)=109.471221°` 完全吻合；两个极限（θ→90° 得 90°、θ→0 得 180°）正确；`l²=H²+b²`、`E²=H²+a²/2` 恒等式成立；π 比值与底边无关；seked 正反映射闭合。

外部一致性检验：以 Petrie 角度与底边代入 `H=b·tan θ`，得 **146.5824 m**，与公布的原高 146.59 m 残差仅 **−0.0076 m**。这只是公式与代码正确性的证明，不是新发现。

## 6. 明确不主张的内容（防误引）

1. **不做任何考古主张。** 作者未做任何测量、发掘或实地工作，全部外部数字均为二手文献转引并已如此标注。
2. **27 没有声称的来源。** 27 是本研究**自行设定的参数**，单位中性，刻意不与任何真实金字塔的任何已知尺寸等同。若按"王家腕尺 = 0.5236 m"（该值本身在文献中有争议）换算，`27 u → a = 14.137 m、H = 8.983 m`，与吉萨任何已知数据都不相符；胡夫底边的传统表述是 440 腕尺，不是 27 个任何单位。**任何读者若掌握"27"这一数字的可靠出处，须先自行给出，才能把本模型当作尺度主张复用。**
3. **不做精度主张。** 参考值（230.33 m、146.59 m）来自 19–20 世纪测量，不同出版物相差数厘米；结果打印到 6 位小数只为便于复核算术，不代表现实精度到 6 位。
4. **π 与"27"均无神秘含义。** 本文对二者都不作超出现实证据的解释。

## 7. 文件清单与复现

```
pyramid27/
├── README.md                              本文件（数据说明 + 结论）
├── LICENSE                                CC BY 4.0 全文
├── notes.md                               方法、推导、自检清单、局限与来源
├── compute_pyramid27.py                   复算脚本（标准库，无第三方依赖）
├── mechanics.md                           v1.1 增补："逐层递减"的力学判据
├── courses_decrease.py                    v1.1：分块不变性 + 施工重量对比（自带断言）
├── mechanics_criteria.py                  v1.1：四判据逐高度核验 + 单块摇摆（自带断言）
└── data/
    ├── pyramid27_summary.csv              三案例汇总（本研究 / seked / 胡夫）
    ├── pyramid27_sensitivity_theta.csv    θ 扫描 51.00–52.50°，步长 0.05°，31 行
    ├── pyramid27_sensitivity_base.csv     a 扫描 20.0–35.0，步长 0.5，31 行
    └── pyramid27_result.json              全部结果 + 自检记录 + 机器可读元数据
```

复现：`python compute_pyramid27.py`（开发于 Python 3.14，仅需标准库 `math/json/csv/pathlib`；不联网、不取外部数据、无随机性）。本文所有数字均取自该次运行的原始输出，未作手工修饰。

## 8. 引用

> NIE, Zhenrong. (2026). *Pyramid-27: geometric re-computation of a square pyramid with base edge 27 and slope 51.8°, and a check of what the "51.8°" figure represents* (Version 1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24876147

v1.0 已于 2026-12-06 正式发布。记录页：https://zenodo.org/records/24876147 ；全版本 DOI（始终解析到最新版）：https://doi.org/10.5281/zenodo.24876146 。

v1.1（2026-12-08，增补力学判据）已于 2026-12-08 通过 Zenodo「New version」正式发布。记录页：https://zenodo.org/records/24963378 ；专属 DOI：https://doi.org/10.5281/zenodo.24963378 。引用最新版请始终使用全版本 DOI：https://doi.org/10.5281/zenodo.24876146 。

> NIE, Zhenrong. (2026). *Pyramid-27: geometric re-computation of a square pyramid with base edge 27 and slope 51.8°, and a check of what the "51.8°" figure represents* (Version 1.1) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24963378

注：Zenodo 页面版本标签显示为平台自动编号 v2（即本项目的 v1.1）；两条记录的 Resource type 当前均为 Publication（原设定 Dataset），如需改回可在各自记录的 Edit 中调整。

## 9. v1.1 增补："逐层递减"的力学判据（详见 mechanics.md）

回应命题"石料有规律地递减才能更高更稳定"：砌体四条整体判据（承压、抗滑、截面开裂、整体倾覆）的阈值只由 `a/H`、`μ`、`ρgH` 决定，与分块方式无关；唯一与石块尺寸有关的单块摇摆阈值只取决于宽高比 `b/h`，按比例缩小不改变它。故**"递减→更稳定"在静力学上不成立**；递减的真实收益是**施工可行性**（示意模型中上部最重石块降至均匀方案的约 36%）。实测层厚总趋势向上变薄但大幅波动，非规则递减，且系两百余年已知现象，本研究不作为新发现署名。密度与摩擦系数为假定示意值，非实测。复现：`python courses_decrease.py`、`python mechanics_criteria.py`。

## 10. 来源说明

胡夫底边 230.33 m、原高 146.59 m、面倾角 51°50′40″ 为 Flinders Petrie 测量值经现代二手文献转引；seked 定义与 1 腕尺 = 7 掌、1 掌 = 4 指进制为埃及学对莱因德纸草书坡度算法的标准叙述；王家腕尺 0.5236 m 仅作示例换算使用。上述数字**均未经作者独立核实**；若后续论证依赖这些数字，应以原始测量报告替换之。
