# Hello-robot 第二期 · G2 视觉感知与建图

实验在 GPUFree 的 RTX 4090 上使用 Datawhale-hello-robot 镜像运行。

## 第 7 章 · YOLO 目标检测

输入是 G2 头部前置相机在仓库场景中的 RGB 图像。YOLO 在图像上标注目标框、类别和置信度。目标框告诉我们物体在画面里的位置。还需要深度和坐标变换，才能定位物体在机器人或世界坐标系中的三维位置。

用课程预置的 YOLO26s 权重，在 `warehouse` 场景运行 120 帧，置信度门槛为 0.25。最后一帧输出 1 个检测框，标签为 `suitcase`，显示分数为 0.49。框大致套住了货架下层的纸箱，但类别与肉眼观察不符。这一帧可以把框的位置和类别是否正确分开检查。

![G2 头部相机的 YOLO 检测结果](yolo.jpg)

保持相机、场景和帧数不变，用 `--conf 0.60` 重跑，最后一帧由 1 个检测框变成 0 个。门槛只决定是否保留预测。原来的低分误检被滤掉，纸箱也没有被重新标成正确类别。

![将检测门槛提高到 0.60 后的同场景图像](yolo-conf60.jpg)

## 第 8 章 · 双激光雷达 2D 建图

双雷达扫描融合后，结合机器人位姿把观测投到同一张二维栅格。雷达射线经过的空间提供空闲证据，命中障碍物的位置提供占据证据。导出的图中，黑色是达到占据阈值的格子，接近白色的是达到空闲阈值的格子。未观测区域使用固定灰色，尚未达到两个阈值的格子也会用中间灰度表示。

这张地图使用 `--max-frames 900 --no-ros --disable-loop --perfect-odometry` 生成。脚本共保留 38 个关键帧，导出 1029 × 1168 格、分辨率为 0.05 米/格的地图。图中大片接近白色的区域是射线反复扫过的空闲地面，深色边界记录了障碍物命中。本次采用理想里程计做对照，回环数量为 0。

![课程脚本导出的 2D 占据栅格地图](map.png)

## 课程来源

- [Datawhale Hello-robot 官方仓库](https://github.com/datawhalechina/hello-robot)
- [第 7 章 · 视觉感知算法](https://datawhalechina.github.io/hello-robot/chapter7/)
- [第 8 章 · 雷达点云建图](https://datawhalechina.github.io/hello-robot/chapter8/)
- [GPUFree 部署指南](https://github.com/datawhalechina/hello-robot/blob/main/%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97.md)

原理和实验脚本来自课程，图像和数值来自本次运行。
