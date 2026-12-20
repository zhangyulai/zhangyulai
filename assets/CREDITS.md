# R1 横幅与仿真数据 · Artwork and simulation data

横幅中的 R1 由仓库分拣项目的机器人网格在 Blender 中渲染。左下方三条曲线展示了仿真中左手抓取、搬运和放下纸箱时各指尖受到的法向接触力。

The banner pairs a Blender render of the Unitree R1 with a MuJoCo recording of its left Dex3-1 hand picking up, carrying and setting down a box.

| 曲线 · Trace | [数据列 · CSV column](https://github.com/zhangyulai/R1_WarehouseSorting/blob/8cc25304b043ca8bf1c023efce4559b9a436d9f8/outputs/evaluations/v1_contacts.csv) |
|---|---|
| 紫色 · Thumb | left_thumb_N |
| 青绿 · Index | left_index_N |
| 蓝色 · Middle | left_middle_N |

横轴为仿真时间，纵轴为力，单位为牛顿。每 10 个物理步取一次均值，共 738 个采样点，覆盖 14.76 秒。三条曲线使用相同的比例。

The chart spans 14.76 seconds of simulated time. It shows 738 samples per finger at 50 Hz, averaged over ten physics steps per sample. All three traces use a common scale in newtons.

- [接触力计算 · Contact forces](https://github.com/zhangyulai/R1_WarehouseSorting/blob/8cc25304b043ca8bf1c023efce4559b9a436d9f8/evaluation/audit.py#L192-L197) · [日志格式 · Log format](https://github.com/zhangyulai/R1_WarehouseSorting/blob/8cc25304b043ca8bf1c023efce4559b9a436d9f8/evaluation/report.py#L35-L59)
- [Unitree R1 model](https://github.com/unitreerobotics/unitree_ros/tree/37e8cf528f1e2bded0cd615b63b7b66b6881b3cc/robots/r1_description) · [BSD 3-Clause](./UNITREE-LICENSE.txt) · [Model sources](https://github.com/zhangyulai/R1_WarehouseSorting/blob/main/THIRD_PARTY.md)
- [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) · [Chakra Petch](https://fonts.google.com/specimen/Chakra+Petch) · [Noto Sans CJK](https://github.com/notofonts/noto-cjk) · [DejaVu Sans Mono](https://dejavu-fonts.github.io/)
- Technology icons adapted from [Simple Icons](https://simpleicons.org/) via [Shields.io](https://shields.io/). The jointed arm is an original pictogram for simulation.

## 超市购物 · R1-ShopBot

[购物动图](./shopbot.webp)节选自 [R1-ShopBot 的 V5 仿真录像](https://github.com/zhangyulai/R1_ShopBot/blob/main/docs/VIDEO.md#本次片源和场景)。使用普通货架和种子 `201200`，片段以 2 倍速播放，12 秒循环。

The 12-second loop shows excerpts from the V5 MuJoCo run with standard shelves and seed `201200`, played at 2× speed.
