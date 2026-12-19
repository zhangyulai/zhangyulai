<a name="top"></a>

<p align="center">
  <img src="./assets/r1-lab.png" width="100%" alt="Yulai Zhang · 具身智能与强化学习 · Embodied AI and Reinforcement Learning. Unitree R1 and simulated Dex3-1 fingertip forces. Python, MuJoCo, PyTorch, OpenCV, Unity, C#.">
</p>

<p align="center">
  <a href="https://zhangyulai.github.io/Yulai-Zhang/"><img src="./assets/web.svg" width="32%" alt="学术主页 · Website"></a>&nbsp;<a href="#projects"><img src="./assets/jump.svg" width="32%" alt="项目分类 · Index"></a>&nbsp;<a href="https://github.com/zhangyulai?tab=repositories"><img src="./assets/repos.svg" width="32%" alt="全部仓库 · Repositories"></a>
</p>

<p align="center">
  我用 MuJoCo 和 Unity 研究机器人如何追踪目标、协调双手并保持平衡。<br>
  I build simulations to study how robots track objects, coordinate both hands and stay balanced.
</p>

<p><img src="./assets/selected.svg" width="100%" alt="精选项目 · Selected work"></p>

点击图片查看源码，展开视频可在本页播放。<br>
Select an image for the code or expand a demo to watch it here.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/zhangyulai/R1_WarehouseSorting"><img src="./assets/warehouse.gif" alt="仓库分拣 · Warehouse sorting" width="100%"></a>
<p><strong><a href="https://github.com/zhangyulai/R1_WarehouseSorting">仓库分拣 · Warehouse sorting</a></strong><br>从运动滚筒取箱，用双三指手搬运并按颜色归架。</p>
<details>
<summary>▶ 首箱分拣 · Play 28.6 s</summary>

https://github.com/user-attachments/assets/1d0a8114-c47c-4f88-94a6-ad80f167605c

</details>
</td>
<td width="50%" valign="top">
<a href="https://github.com/zhangyulai/R1_LionDance"><img src="./assets/lion.gif" alt="双机舞狮 · Robot lion dance" width="100%"></a>
<p><strong><a href="https://github.com/zhangyulai/R1_LionDance">双机舞狮 · Robot lion dance</a></strong><br>两台 R1 分别托起狮头和狮尾，同步起跳、落地。</p>
<details>
<summary>▶ 踏月醒狮 · Play 16 s</summary>

https://github.com/user-attachments/assets/32f8028b-757f-4365-8915-6e48e5cab641

</details>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/zhangyulai/R1-three-ball-cascade-judggling"><img src="./assets/juggle.gif" alt="三球杂耍 · Three-ball juggling" width="100%"></a>
<p><strong><a href="https://github.com/zhangyulai/R1-three-ball-cascade-judggling">三球杂耍 · Three-ball juggling</a></strong><br>从带延迟的球心观测预测落点，交替抛接三球。</p>
<details>
<summary>▶ 双视角抛接 · Play 34 s</summary>

https://github.com/user-attachments/assets/f73e9cd9-7feb-453a-bdee-c9205cc106a4

</details>
</td>
<td width="50%" valign="top">
<a href="https://github.com/zhangyulai/R1_HomeService"><img src="./assets/service.jpg" alt="冰箱取物 · Bimanual home service" width="100%"></a>
<p><strong><a href="https://github.com/zhangyulai/R1_HomeService">冰箱取物 · Bimanual home service</a></strong><br>左手拉开冰箱饮料舱，右手取罐，再关门送回客厅。</p>
<details>
<summary>▶ 双臂取罐 · Play 20 s</summary>

https://github.com/user-attachments/assets/1ffde7b5-1eb6-47a5-adfb-68307abf766f

</details>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/zhangyulai/R1_HomeManipulation"><img src="./assets/home.jpg" alt="家庭取送 · Mobile manipulation" width="100%"></a>
<p><strong><a href="https://github.com/zhangyulai/R1_HomeManipulation">家庭取送 · Mobile manipulation</a></strong><br>从空地图开始探索住宅，用头部和腕部相机定位饮料。</p>
<details>
<summary>▶ 视觉定位与抓取 · Play 20 s</summary>

https://github.com/user-attachments/assets/1af627f5-a5bd-45ee-9e76-54c764b22742

</details>
</td>
<td width="50%" valign="top">
<a href="https://github.com/zhangyulai/TwinCitySafe"><img src="./assets/twin.jpg" alt="孪城智安 · Campus digital twin" width="100%"></a>
<p><strong><a href="https://github.com/zhangyulai/TwinCitySafe">孪城智安 · Campus digital twin</a></strong><br>在 Web3D 园区里查看地下管网，推演暴雨和泄漏风险。</p>
<a href="https://github.com/zhangyulai/TwinCitySafe#readme">查看系统与场景 · Explore the platform →</a>
</td>
</tr>
</table>

五段机器人视频均为 MuJoCo 仿真实录。各项目仓库内提供完整录像及运行说明。<br>
All five robot demos were recorded in MuJoCo. Each repository includes the full recording and instructions.

<a name="projects"></a>

<p><img src="./assets/directory.svg" width="100%" alt="项目分类 · Project index"></p>

### `01` 人形机器人 · Humanoid robots

| 项目 · Repository | 内容 · Focus |
|:--|:--|
| [R1_WarehouseSorting](https://github.com/zhangyulai/R1_WarehouseSorting) | 双 Dex3-1 灵巧手与动态分拣<br>RGB-D conveyor picking with two Dex3-1 hands |
| [R1_HomeService](https://github.com/zhangyulai/R1_HomeService) | 开门、取物与负载步行<br>Bimanual fridge interaction and carrying |
| [R1_HomeManipulation](https://github.com/zhangyulai/R1_HomeManipulation) | 三路相机、建图与导航<br>Three-camera perception, mapping and delivery |
| [R1_LionDance](https://github.com/zhangyulai/R1_LionDance) | 双机全身运动协同<br>Synchronized whole-body control |
| [R1 Three-Ball Cascade](https://github.com/zhangyulai/R1-three-ball-cascade-judggling) | 三球交替抛接与轨迹估计<br>Contact-based throws and catches |

### `02` 机器人仿真与竞赛 · Simulation & competitions

| 项目 · Repository | 内容 · Focus |
|:--|:--|
| [unity-scene-mjcf-exporter](https://github.com/zhangyulai/unity-scene-mjcf-exporter) | 将 Unity 场景导出到 MuJoCo<br>Unity scene export to MJCF |
| [FTC-Competition-Simulation](https://github.com/zhangyulai/FTC-Competition-Simulation) | 小车集球与到达目标区<br>Rover ball collection and navigation |
| [RobotSoccerOfTinker](https://github.com/zhangyulai/RobotSoccerOfTinker) | 寻球、点球与一对一对抗<br>Ball search, penalty kicks and 1v1 play |
| [Unity-RL-Playground](https://github.com/zhangyulai/Unity-RL-Playground) | 格物仿真与强化学习平台<br>Embodied AI simulation · Fork of [loongOpen](https://github.com/loongOpen/Unity-RL-Playground) |

### `03` 语音控制与机器学习 · Voice control & machine learning

| 项目 · Repository | 内容 · Focus |
|:--|:--|
| [XiaozhiAISimulateKeyboard](https://github.com/zhangyulai/XiaozhiAISimulateKeyboard) | 语音操控 Unity 机器人<br>Voice control in Unity via MCP |
| [xiaozhi_ControllerRobot](https://github.com/zhangyulai/xiaozhi_ControllerRobot) | 小智 AI 移动指令转按键<br>Voice commands mapped to keystrokes |
| [ML-Project](https://github.com/zhangyulai/ML-Project) | 随机森林分类鸢尾花<br>Iris classification with a random forest |

### `04` 数字孪生与网站 · Digital twins & web

| 项目 · Repository | 内容 · Focus |
|:--|:--|
| [TwinCitySafe](https://github.com/zhangyulai/TwinCitySafe) | 园区安全与应急推演<br>Web3D risk assessment and emergency drills |
| [FutureSchool](https://github.com/zhangyulai/FutureSchool) | 未来大学响应式网站<br>Responsive university website |
| [Yulai-Zhang](https://github.com/zhangyulai/Yulai-Zhang) | 个人学术主页源码<br>Source for my [academic website](https://zhangyulai.github.io/Yulai-Zhang/) |

---

[横幅与仿真数据 · Artwork and simulation data](./assets/CREDITS.md) &nbsp; · &nbsp; [返回顶部 · Back to top](#top)
