# 第四次学习笔记｜G2 如何根据一句话把绿色物块放进盒子？

![π0.5 控制 G2 在 Isaac Sim 中抓取绿色物块并放入盒子](pick-green.gif)

## 运行结果

先试了红块，机械臂靠近后又退了回去，没看到红块进盒，这一轮就手动停了。上面这段 GIF 录的是后来单独抓绿块的那次，剪掉了最后仿真重置的画面。

我看这段动图的时候，一直盯着绿块。夹爪把它提起来的时候，我还不敢说这次就成了。**夹爪松开退回去，绿块还在盒子里，我才觉得算成功了。** 日志里也能对上，程序在第 2 次重规划后报告任务完成。

程序输出 [日志节选](result.txt)：

```text
[动作意图] Pick up the green block and place it into the empty box.
[夹爪调试] 当前=[-0.785, -0.785] 即将执行50步 [左, 右]=
[夹爪调试] 当前=[-0.785, -0.472] 即将执行50步 [左, 右]=
[Task] green block 已通过物理抓取放入盒子（1/3）
[完成] 第2次重规划后完成green单物块入盒
```

日志里的 `1/3` 是说桌上三块里有一块进了盒子。这次只让它抓绿色，所以任务到这里就结束了。

**光看这一次，也不知道再跑几次还能不能抓到。** 红块和绿块摆的位置也不同，拿这两次结果比，还说不清是颜色还是位置影响了抓取。如果再试，我想先让绿块待在原来的位置，指令也不变，连续跑几次，看看有几次松爪后它还留在盒子里。

## 第 13 章 · 指令里有哪些信息？

课程中的 VLM 把视觉特征和文本放在一起处理，可以描述桌面场景或给出任务步骤。比如要求模型输出「目标物、操作、目的地」，这三个字段可以直接对照场景检查：目标物是绿色物块，动作是抓取并放置，目的地是空盒。不要求模型凭一张 RGB 图片猜出未经标定的三维坐标。

第 13 章导航示例先用 YOLO-World 给出候选，再由 Qwen3-VL 按图像与指令选择目标，最后由 Nav2 导航。本节是对课程示例的分析。

本次用第 14 章的单目标入口，脚本生成的指令是 **Pick up the green block and place it into the empty box.** 颜色指定抓哪个物体，空盒指定放到哪里。单独运行绿块可以把选物和放置这两个环节看清楚。

## 第 14 章 · 从观测到动作

课程脚本先让 G2 回到数据集初始姿态，再从头部和两只手腕采集三路图像。头部视角可以观察物块与盒子的相对位置，手腕视角能看到夹爪附近的局部情况。客户端把图像、关节状态和文字指令传给 π0.5。与输出文字描述的 VLM 相比，这里的 VLA 会输出一段连续动作，交给控制器执行。下一次预测前，程序重新读取图像和状态。

本次服务返回的状态维度与动作维度都是 16：左右臂各 7 个关节，另有两个夹爪值。模型一次预测 50 步绝对关节目标，默认执行整个动作块，每步对应 4 个物理步。这样做能减少请求模型的频率，但如果夹爪在执行前几步就偏了，要到下一次观测时才有机会重新预测。

在这次单目标实验里，判断成功要看松爪和物块位置。课程脚本在夹爪闭合量低于 0.45 时才检查物块位置，检查包括盒内的水平范围和高度范围。只看到手臂移到盒子上方，还无法判断是否完成了放置。

## 复现条件

使用 GPUFree Datawhale-hello-robot 课程镜像、单卡 RTX 4090。第 14 章直接加载课程提供的微调检查点，执行仿真推理。本次没有重新训练权重。

服务端：

```bash
cd /root/hello-robot/code/code_chapter14
source ../../deployment/openpi_env.sh
export OPENPI_DATA_HOME=/root/gpufree-data/hello-robot/shared/openpi
openpi/.venv/bin/python serve_model.py --model finetuned \
  --checkpoint /root/gpufree-data/hello-robot/chapter14/checkpoints/pi05_g2_color_blocks/color_blocks_lora_v1/9999 \
  --port 8000
```

仿真端：

```bash
cd /root/hello-robot
source env.sh
/root/isaacsim/python.sh code/code_chapter14/run_inference.py --host 127.0.0.1 --port 8000 --target-color green --max-replans 18 --debug-actions
```

## 课程来源

- [Datawhale Hello-robot](https://github.com/datawhalechina/hello-robot) · [第 13 章](https://datawhalechina.github.io/hello-robot/chapter13/) · [第 14 章](https://datawhalechina.github.io/hello-robot/chapter14/)
- [GPUFree 部署指南](https://github.com/datawhalechina/hello-robot/blob/main/%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97.md)
