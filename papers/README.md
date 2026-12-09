# 论文解读

每篇一篇，文件名格式：`年份-论文短名-关键词.md`，例如 `2025-revamp-informed-planning.md`。
新写一篇时复制 [`_template.md`](_template.md)。

| 论文 | 方向 | 关联产品 | 更新 |
| --- | --- | --- | --- |
| [ReVAMP：把学习引入运动规划](2025-revamp-informed-planning.md) | 实时运动规划 | Franka FR3 | 2026-11 |
| [TiltXter：用电刺激渲染倾角](2024-tiltxter-electro-tactile.md) | 触觉反馈 / 遥操作 | Omega.7 | 2026-12 |
| [lambda.7 在轨卫星服务：622 ms 时延下的共享控制](2026-shared-control-satellite-servicing.md) | 遥操作 / 共享控制 | Force Dimension lambda.7 | 2026-12 |

## 写作纪律

1. **数字必须带三件套**：对照对象、测试条件、样本量。缺一个就不写进结论。
2. **不把算法的能力写成本体的能力**。跟踪进度、判断状态是模型在做，机械臂只负责执行。
3. **区分论文结论与我们的判断**。我们的复现建议单独成段，标明是推测还是实测。
