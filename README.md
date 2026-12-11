# 机器人资料库

面向高校实验室与科研用户的公开资料集合：产品选型、规格整理、论文解读、技术分享。

所有文档用 Markdown 编写，在浏览器里可直接阅读，无需下载。

---

## 选型指南

不告诉你买哪个，告诉你按什么标准挑。

| 文档 | 解决的问题 |
| --- | --- |
| [机械臂怎么选](products/arm-selection.md) | 负载、臂展、精度、有没有力矩反馈，四个参数怎么权衡 |
| [灵巧手怎么选](products/dexterous-hand.md) | 主动自由度、拇指对掌能力、触觉，为什么自由度总数不说明问题 |
| [夹爪怎么选](products/gripper.md) | 行程按对角线算、夹持力怎么估、电动与气动怎么分 |
| [移动底盘怎么选](products/mobile-base.md) | 四种驱动形式的边界，以及倾覆力矩为什么比负载更要紧 |

## 型号资料

| 型号 | 产品线 | 文档 |
| --- | --- | --- |
| Franka FR3 | 协作机械臂 | [规格与选型要点](products/franka-fr3.md) |
| PiPER | 协作机械臂 | [轻量机械臂](products/piper-arm.md) |

> 原厂完整手册（PDF）不在此库，请向对接人索取或访问厂商官网。

## 论文解读

| 论文 | 方向 | 关联产品 |
| --- | --- | --- |
| [DLR 在轨卫星服务的共享控制架构](papers/2026-shared-control-satellite-servicing.md) | 时延下的力反馈与虚拟夹具 | Force Dimension lambda.7 |
| [TiltXter：用电刺激把软管倾角送回指尖](papers/2024-tiltxter-electro-tactile.md) | 电触觉反馈与遥操作 | 两指夹爪 |
| [ReVAMP：把学习引入运动规划](papers/2025-revamp-informed-planning.md) | 杂乱环境下的实时操作规划 | Franka FR3 |

新写一篇时，复制 [`papers/_template.md`](papers/_template.md) 开始。

## 技术分享

来自实际项目的技术方案与实战经验：论文解读拆别人的工作，这里沉淀自己的工程实践。

| 文档 | 解决的问题 |
| --- | --- |
| [π0.5 机械臂训练与 RTC 调优实验方案](tech-sharing/pi05-rtc-tuning-experiment-plan.md) | 训练与实时控制调优的对照实验设计、故障定位 |
| [机器人数据采集与模型落地：实战分享](tech-sharing/piper-openpi-data-collection-deployment.md) | 从数据采集、体检、训练到真机部署的全流程 |

## 使用说明

- 图片统一放在 `assets/`，文中用相对路径引用：`![说明](../assets/图片名.png)`
- 文件名用小写英文与连字符，保证分享出去的链接可读
- 引用他人图表须在同一段落标注出处与链接
- 数据以官方最新规格书为准，发现错误欢迎开 Issue 指出

## 联系

技术问题与资料索取：请通过仓库 Issue 留言，或联系对接销售。
