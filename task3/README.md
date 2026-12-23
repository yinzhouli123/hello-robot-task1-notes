# Hello-robot 第三次作业 · G2 自主导航与机械臂规划

在 GPUFree 的 RTX 4090 课程镜像中运行 Isaac Sim 和 RViz，使用第 10.1 与第 11.1 章的教学脚本。

## 移动底盘规划

底盘规划在平面位姿 (x, y, yaw) 上选路。全局规划从地图和目标得到可行路径，局部规划结合附近障碍和底盘运动约束更新短程轨迹，跟踪控制将轨迹转换为底盘速度指令。

## 机械臂规划

机械臂规划要在多个关节组成的配置空间中寻找可行轨迹。末端目标需要转换成可达的关节配置，规划时还要检查关节限位、自碰撞以及各连杆和环境之间的碰撞。两类规划都要避障和跟踪轨迹，区别在于底盘主要约束车体及其平面运动，机械臂必须约束整条运动链。

## 实验记录

### 第 10.1 章底盘导航

运行 `demo_navigation.py --headless` 并用本章的 `run_rviz.sh` 查看静态地图、规划路径和实际轨迹。目标为 (3.60 m, 3.20 m, 1.57 rad)。日志记录了检测动态障碍后绕行、重新跟踪全局路径及到达目标。最终位姿为 (3.50 m, 3.13 m, 1.57 rad)，平面距离目标约 0.12 m，程序报告 `SUCCEEDED`。

![RViz 中的底盘导航地图与路径](navigation.png)

### 第 11.1 章机械臂规划

运行 `demo_pick_red.py --headless`，并用本章的 `run_rviz.sh` 查看深度体素与路径标记。示例使用已知的红色物块位姿，G2 头部深度图生成 384 个边长 0.04 m 的未膨胀体素，用于工作区避障。预抓取段采用 RRT-Connect，原始路径 14 点，捷径优化将关节空间路径长度从 2.704 rad 缩短到 2.081 rad。抓取段和抬升段记录的最大关节跟踪误差均为 0.010 rad。示例通过教学用刚性附着抬起红色物块，日志报告未碰撞黄色挡板。

![RViz 中机械臂预抓取规划的深度体素与路径标记](arm.png)


## 课程资料来源

- [Datawhale Hello-robot 第 10 章 · 移动底盘规划](https://datawhalechina.github.io/hello-robot/chapter10/)
- [Datawhale Hello-robot 第 11 章 · 机械臂规划](https://datawhalechina.github.io/hello-robot/chapter11/)
- [GPUFree 云端部署指南](https://github.com/datawhalechina/hello-robot/blob/main/%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97.md)
