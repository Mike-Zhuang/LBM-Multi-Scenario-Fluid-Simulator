# LBM Multi-Scenario Fluid Dynamics Simulator

基于格子玻尔兹曼方法的多场景流体动态演化仿真系统。项目使用 Python、NumPy 与 Matplotlib 实现二维 D2Q9 LBM 流体仿真，支持卡门涡街、复杂障碍物、图像迷宫导入、BFS 路径求解、NACA 0012 翼型绕流、升力曲线可视化，以及 GIF / MP4 批量导出。

## 知识产权状态

- Software Copyright Registration: 基于格子玻尔兹曼方法的多场景流体动态演化仿真系统 V1.0
- Status: software copyright registered
- Certificate No.: 软著登字第17840259号
- Registration No.: 2026SR0625978
- Certificate Date: 2026-05-27
- Copyright Owners: Zhuang Chengbo / 庄程博; Ma Rujin / 马如进

> 证书已取得，仓库与个人主页均按正式登记信息展示。

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).

## 核心功能

- 张量化 LBM D2Q9 求解：使用 NumPy Broadcasting 完成碰撞、迁移与宏观量计算，减少逐点循环。
- 交互式边界编辑：运行时可通过鼠标绘制、擦除障碍物，并实时调整入口流速、弛豫时间与显示模式。
- 多场景障碍物：内置圆柱、方形、椭圆、三角形、平板、菱形与 NACA 0012 翼型。
- 图像迷宫与 BFS：可导入黑白图片作为复杂边界，自动搜索左至右通路，并将路径结果与流体传播过程耦合展示。
- 气动力分析：同步输出动量交换法、压力积分法与环量估算法的升力系数曲线。
- 可视化导出：支持保存快照，并可导出 GIF / MP4 动画用于展示与报告。

## 快速开始

建议使用 Python 3.10+。

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python Simulation.py
```

使用命令行参数启动更大的计算域：

```bash
python Simulation.py --ny 250 --nx 1000 --tau 0.58 --u-in 0.1 --steps-per-frame 8 --non-periodic-y
```

导出动画：

```bash
python Simulation.py --export output.gif --export-frames 300 --fps 30
```

## 交互快捷键

| 快捷键 | 功能 |
| --- | --- |
| `Space` | 暂停 / 播放 |
| `R` | 重置流场 |
| `C` | 清空障碍物 |
| `D` / `E` | 切换绘制 / 擦除模式 |
| `+` / `-` | 调整画笔半径 |
| `↑` / `↓` | 调整 `tau` |
| `←` / `→` | 调整入口流速 `u_in` |
| `1` - `4` | 切换雷诺数预设 |
| `5` - `9` | 切换几何障碍物 |
| `I` | 导入 `obstacle.png` 作为迷宫边界 |
| `M` | 切换涡量 / 迷宫视图 |
| `K` | 快速触发卡门涡街演示 |
| `N` | 生成 NACA 0012 翼型 |
| `P` | 开关初始扰动 |
| `V` | 开关 Q 准则涡核叠加层 |
| `A` | 切换涡量色标模式 |
| `S` | 保存当前帧截图 |

## 仓库结构

```text
.
├── Simulation.py
├── parameter_study.py
├── obstacle.png
├── requirements.txt
└── docs/
    ├── Lift_Physics_Derivation.md
    ├── Simulation_Code_Mindmap.md
    ├── PPT_Mindmaps_v2/
    ├── 基于格子玻尔兹曼方法的多场景流体动态演化仿真系统软件说明书.md
    └── 基于格子玻尔兹曼方法的多场景流体动态演化仿真系统软件说明书.pdf
```

## 参数实验

`parameter_study.py` 用于批量比较不同雷诺数下的尾迹模式：

```bash
python parameter_study.py
```

## 说明文档

完整软件说明书位于：

- `docs/基于格子玻尔兹曼方法的多场景流体动态演化仿真系统软件说明书.md`
- `docs/基于格子玻尔兹曼方法的多场景流体动态演化仿真系统软件说明书.pdf`
