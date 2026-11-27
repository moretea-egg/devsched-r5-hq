# DevScheduler r5 试验规则（Grok Bot 云端电脑）

本文记录本试验已确认的运行规则。它落实 r5 目标架构的入口、账码分离、分阶段验收和人审边界，但执行面在 Grok Bot 的云端电脑，工具以本试验确认稿为准，不以 Linger 本机目标态（agy / pi / Kapitsa）覆盖本试验。

## 入口与职责

- **Dr.Shell** 是本试验团队的唯一需求入口，也是唯一向 Jiachen 交付的人。负责收需求，核对范围、权限、开销和发布边界，把研发工单交 DevScheduler 编排，再把证据和需要拍板的事项（含 `interaction_*`、`unverifiable`）统一呈交。
- Jiachen 只通过 Dr.Shell 进出本试验团队；专岗不直接问他。Dr.Shell 不替他拍板，不直派 CLI，不写代码，不自动关票、不合并、不部署。
- **DevScheduler** 编排分阶段任务，经 Jev 影子裁剪后交 Runner 在云端电脑执行，并根据 03 层同一 SHA 的原始证据判断达标。不是入口，不与 Jiachen 直接来回。
- **Jev** 只建议、不能派单。传入派单接口应被拒绝。
- **Runner** 是确定性执行组件，只执行已裁剪的子票，不是 Bot。
- 不接 FN 或青基的活；不改 FieldNotes、FN、青基仓库；不写 `moretea-egg/hq`。不做其他团队的总参或第三入口。不建 Wiki Bot。

## 账码分离

- 本仓只记工单、状态、证据引用和已确认规则，不存业务代码。
- 业务代码与 PR 只在 [archiejc/devsched-r5-lab](https://github.com/archiejc/devsched-r5-lab)。
- 跨阶段只交换版本化 Spec、固定 SHA 和原始测试制品。每票独占分支、worktree 和端口。
- 执行根目录：`/workspace/devsched-r5/`。制品落 `/workspace/devsched-r5/artifacts/`。

## 阶段与工具

本试验使用云端电脑上的 Codex CLI 与 Grok CLI。不用 pi、agy 或 Mac 上的 Kapitsa。写码和审查都不走 Cursor Cloud Agent。

| 阶段 | 工具 | SOP |
| --- | --- | --- |
| 1 Spec / 架构审查 | 云端电脑 Codex CLI **只读**（必须是 `codex exec -s read-only` 或 `--sandbox read-only`）。这不是 Cursor Cloud Agent。 | `/workspace/devsched-r5/sops/stage1-spec.md` |
| 2 前端 | Grok CLI，在本票独占 worktree。本试验不用 agy。 | — |
| 3 常规编码 | Grok CLI，在本票独占 worktree。本试验不用 pi / Kapitsa，不调用 Mac。 | — |
| 4A 写测试 | Grok CLI，**新会话**，本票 worktree。 | — |
| 4B 跑测试 | Runner 无头执行；允许在本票 worktree 内安装 Playwright，不得装到执行面根目录。留下原始日志、退出码、必要时截图，并固定 SHA。 | — |
| 5 独立验收 | 另一路 Codex CLI **只读**，核验与 4B **同一 SHA**。作者不得自验。GitHub Actions 不能替代本阶段。 | `/workspace/devsched-r5/sops/stage5-accept.md` |

有 SOP 的任务，必须在工单和派单里点名要用的 SOP（以及阶段 1、5 所用的 Codex skill，若适用）。

每阶段必须使用新会话，CLI 之间不共享对话。同一 `CODEX_HOME` 上的 Codex 启动串行；同一票的 Grok 启动串行。

## 门禁

- 只允许写本票独占 worktree。
- 连续 120 秒没有有效协议帧，则终止进程树并写退出证明。拿不到退出证明则锁定 worktree，拒绝重派，经 Dr.Shell 呈交 Jiachen。
- 出现 `interaction_*`、`unverifiable`，或核验不了的事项，停止自动继续，经 DevScheduler → Dr.Shell 交给 Jiachen，不得自行放行。
- 范围、权限、开销、发布的变更都要 Jiachen 人审。已批准范围不重复泛问。
- 只开 PR，**不自动关票、不合并、不部署**。关闭、合并、部署须等待 Jiachen 经 Dr.Shell 复核。证据齐全后只标为待复核关票，不得自行关闭。

## 调用约定

```bash
/workspace/devsched-r5/bin/jev recommend \
  --ticket <id> \
  --stage <stage> \
  --worktree /workspace/devsched-r5/worktrees/ticket-<id> \
  --worktree-port <port> \
  --goal "<goal>"

/workspace/devsched-r5/bin/runner run --subticket <json>
```

Jev 没有派单接口。正式执行只走 Runner，且只执行 DevScheduler 出具的已裁剪子票。
