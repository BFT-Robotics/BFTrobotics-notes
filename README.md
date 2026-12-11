# 机器人资料库

面向高校实验室与科研用户的公开资料集合：产品规格整理、论文解读、技术分享、选型参考。

所有文档用 Markdown 编写，在浏览器里可直接阅读，无需下载。

---

## 产品资料

| 文档 | 内容 | 更新 |
| --- | --- | --- |
| [Franka FR3 规格与选型要点](products/franka-fr3.md) | 七轴力控协作臂，参数、适用场景、常见误用 | 2026-11 |
| [PiPER 轻量机械臂](products/piper-arm.md) | 六轴轻量臂，性价比选型参考 | 2026-11 |

> 原厂完整手册（PDF）不在此库，请向对接人索取或访问厂商官网。

## 论文解读

| 文档 | 主题 | 更新 |
| --- | --- | --- |
| [ReVAMP：把学习引入运动规划](papers/2025-revamp-informed-planning.md) | 杂乱环境下的实时操作规划 | 2026-11 |
| [TiltXter：用电刺激渲染倾角](papers/2024-tiltxter-electro-tactile.md) | 电触觉反馈 / 遥操作，Omega.7 主端实验 | 2026-12 |
| [lambda.7 在轨卫星服务：622 ms 时延下的共享控制](papers/2026-shared-control-satellite-servicing.md) | 遥操作 / 共享控制，Force Dimension lambda.7 | 2026-12 |

新写一篇时，复制 [`papers/_template.md`](papers/_template.md) 开始。

## 技术分享

来自实际项目的技术方案与实战经验：论文解读拆别人的工作，这里沉淀我们自己的工程实践。

| 文档 | 主题 | 更新 |
| --- | --- | --- |
| [π0.5 机械臂训练与 RTC 调优实验方案](tech-sharing/pi05-rtc-tuning-experiment-plan.md) | 训练与实时控制的对照实验设计、故障定位 | 2026-12 |
| [机器人数据采集与模型落地：实战分享](tech-sharing/piper-openpi-data-collection-deployment.md) | Piper + OpenPI 全流程：采集、体检、训练、部署 | 2026-12 |

## 使用说明

- 图片统一放在 `assets/`，文中用相对路径引用：`![说明](../assets/图片名.png)`
- 文件名用小写英文与连字符，保证分享出去的链接可读
- 引用他人图表须在同一段落标注出处与链接

## 联系

技术问题与资料索取：请通过仓库 Issue 留言，或联系对接销售。
