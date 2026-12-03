# Physical AI、世界模型与VLA面试问答索引

这套笔记不是学习路线，而是面试问题与回答资料。建议先自己口述，再展开阅读原理和追问。

如果对机器人状态、动作、Flow Matching、世界模型或控制频率缺少基础，请先阅读：

**[从零理解Physical AI、VLA与世界模型：面试原理教材](physical-ai-vla-world-model-principles-for-beginners.md)**

该文使用“机械臂把红色方块放进盒子”的同一个例子，从时间步、episode、坐标系和动作语义开始，逐步讲到VLA、行为克隆、Flow Matching、世界模型、MPC、仿真和实时部署。

## 1. 基础概念与机器人知识

[Physical AI与机器人基础面试问答](physical-ai-interview-qa-foundations.md)

包括：Physical AI、VLM/VLA/Policy/World Model、系统分层、机器人状态、动作空间、坐标系、Robot Adapter、Agent Harness、安全层、数据Scaling、仿真和LIBERO。

## 2. VLA模型、数据与训练

[VLA模型、数据与训练详细面试问答](vla-interview-detailed-qa.md)

包括：完整训练/推理流程、语言与状态输入、Action Chunk、连续/离散动作、Diffusion、Flow Matching、行为克隆、DAgger、HIL、微调、跨机器人数据、评测与排障。

## 3. 机器人世界模型

[机器人世界模型详细面试问答](world-model-interview-detailed-qa.md)

包括：MDP/POMDP、显式/潜在/视频世界模型、MPC、Dreamer、动作条件性、训练目标、误差累积、不确定性、模型利用、数据生成和评测。

## 4. 数据、仿真、部署与系统设计

[Physical AI数据、仿真、部署与系统设计详细面试问答](physical-ai-engineering-interview-detailed-qa.md)

包括：数据采集、质量检查、失败数据、LIBERO、Sim-to-Real、同步/异步、控制频率、运行时安全、排障、分拣系统设计、上线回归和项目表达。

## 5. 关联专题

- [通用大模型如何控制机器人](general-models-for-robot-control.md)
- [SmolVLA原理、数据、微调与部署](smolvla-finetuning-and-deployment.md)
- [机器人实时推理](robot-real-time-inference.md)
- [VLA训练数据获取与后训练实施调研报告](VLA训练数据获取与后训练实施调研报告.md)

## 回答使用方法

每道题使用五步表达：

```text
一句话定义
→ 输入、处理、输出
→ 为什么这样设计
→ 失败案例和排查
→ 证据与适用边界
```

若只能背出定义，不能说明数据流、动作语义和验证方法，说明还没有真正掌握。

