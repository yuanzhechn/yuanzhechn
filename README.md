# Yuan Zhe

<img align="right" width="23%" src="./assets/quadruped.svg" alt="四足机器人步态示意图">

我关注**机器人学习**与**计算机视觉**，尤其是四足机器人运动策略从仿真到真机的迁移（Sim2Real）。我也开发用于实验监控和图像标注的工具。

<yuanzhechn@foxmail.com> · [全部仓库](https://github.com/yuanzhechn?tab=repositories)

## 四足机器人

**[Go1 运动策略部署](https://github.com/yuanzhechn/sim2real_go1)** · Python<br>
为 Unitree Go1 实现策略推理与关节映射。基于高程图的策略已完成离线验证，尚待真机测试。

**[Go2 运行监控](https://github.com/yuanzhechn/kaiwu-go2-runtime-monitor)** · Python、JavaScript<br>
在网页上实时对比目标速度与实际速度，结合定位数据和推理耗时分析运动偏差。

## 计算机视觉

**[AnnotaFlow 图像标注](https://github.com/yuanzhechn/AnnotaFlow)** · C++、Qt<br>
点选目标后，本地 SAM 2 模型会生成候选框。标注可导出为 YOLO 或 COCO 格式。

**[LeNet-5 服饰分类实验](https://github.com/yuanzhechn/nn_and_dl_bigwork)** · PyTorch<br>
在 Fashion-MNIST 上对比 5 种网络配置的分类准确率与计算量，每组使用 3 个随机种子。
