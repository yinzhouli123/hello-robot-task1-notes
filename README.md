# Hello-robot 第一期学习笔记

## Isaac Sim 环境与基本操作

本次实验在 GPUFree 的 RTX 4090 实例上完成，使用 Datawhale-hello-robot 镜像内的 Isaac Sim 5.0.0。

Isaac Sim 用 USD 描述场景和机器人。Stage 面板可以检查对象层级，Viewport 可以观察机器人在仿真中的姿态和运动。G2 在仿真中作为 articulation 加载，控制程序按关节名查找要驱动的关节，再随仿真步更新控制目标。

## G2 结构与控制

G2 由移动底盘、带升降机构的躯干、头部和左右机械臂组成。底盘有四个独立转向的轮组，每组各有一个转向关节和一个驱动关节。给定机器人坐标系中的前向速度、横向速度和偏航角速度，底盘逆运动学会把指令换算成各轮的转向角和驱动轮速。转向关节接收位置目标，驱动关节接收速度目标，因此底盘能前进、横移和原地转向。

左右机械臂各有七个旋转关节，末端为夹爪。关节空间控制给定目标关节角，并通过插值让手臂逐步到达目标。指定夹爪目标位置或位姿时，先把目标表达在机械臂基座坐标系中，再用逆运动学求目标关节角。正运动学可以根据关节角计算夹爪中心的位姿，用于检查执行结果。

## 实验截图与观察

### 底盘速度控制（第 4 章）

实验入口为 `code/code_chapter4/demo_velocity_control.py`。示例依次执行前进、向左横移、原地左转、斜向移动并旋转、平滑停车。一次运行的最终位姿为 x = 2.117 m、y = 3.723 m、yaw = 0.926 rad。停车后，由轮速反算的前向速度、横向速度和偏航角速度分别为 −0.005 m/s、0.003 m/s 和 0.002 rad/s。

![Isaac Sim 中 G2 底盘完成控制序列后的场景](g2-base.png)

### 双臂关节控制（第 5 章）

实验入口为 `code/code_chapter5/demo_joint_control.py --arm both`。左右臂先同步到 HOME 姿态，再依次对 J1 至 J7 施加目标角。以 J1 为例，程序给左臂 +17.2°、右臂 −17.2°，让镜像安装的双臂在视觉上向同一方向运动。演示结束时，日志中左右臂各关节的最大绝对误差均为 0.003°。

![Isaac Sim 中 G2 执行双臂关节控制时的姿态](g2-arm.png)

## 课程资料来源

本文的原理与实验脚本来自 Datawhale Hello-robot 课程。两张截图和实测数值均来自本次 Isaac Sim 实验。

- [课程仓库｜Datawhale Hello-robot](https://github.com/datawhalechina/hello-robot)
- [第 1 章｜Isaac Sim 环境配置与安装](https://datawhalechina.github.io/hello-robot/chapter1/)
- [第 2 章｜Isaac Sim 基本使用](https://datawhalechina.github.io/hello-robot/chapter2/)
- [第 4 章｜移动底盘运动学与控制](https://datawhalechina.github.io/hello-robot/chapter4/)
- [第 5 章｜机械臂运动学与关节控制](https://datawhalechina.github.io/hello-robot/chapter5/)
- [GPUFree 云端镜像与实验命令｜课程部署指南](https://github.com/datawhalechina/hello-robot/blob/main/%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97.md)
