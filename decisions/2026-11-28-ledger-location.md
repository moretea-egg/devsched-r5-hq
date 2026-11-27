# 2026-11-28：本试验台账放到 moretea-egg 专用仓

## 决定

Jiachen 决定：Grok Bot 云端电脑上的 DevScheduler r5 试验，台账改到 moretea-egg 下新建的专用仓（`moretea-egg/devsched-r5-hq`），并把本试验规则写入该仓。

## 同时排除

- 不再使用 [archiejc/devsched-r5-hq](https://github.com/archiejc/devsched-r5-hq) 作为本试验台账。该仓是确认稿阶段先行建立的，其中已开工单不自动关闭。
- 不把本试验工单记入 [moretea-egg/linger-hq](https://github.com/moretea-egg/linger-hq)。linger-hq 仍是 Linger 团队的工作记录库。
- [moretea-egg/hq](https://github.com/moretea-egg/hq) 保持独立，不沿用其中任务。

## 未改变的部分

- 业务代码与 PR 仍在 [archiejc/devsched-r5-lab](https://github.com/archiejc/devsched-r5-lab)。
- 入口、编排、阶段工具对照、人审边界以本仓 [RULES.md](../RULES.md) 为准；这些来自当晚确认稿（Jiachen 选择「按确认稿搭，并跑最小试验单」），以及此后对台账位置的更正。

## 背景

确认稿曾批准新建 archiejc 的 private 仓 `devsched-r5-hq` 与 `devsched-r5-lab`。随后 Jiachen 在编排会话中要求台账使用用助手邮箱注册的 moretea GitHub（账号 moretea-egg），并在决策卡片中选择「在 moretea-egg 新建本试验专用台账仓」，同时要求把规则更新到这个仓库中。
