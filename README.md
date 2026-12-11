# AI Fleet Skills · AI 舰队技能库

> Skills distilled from running a one-person game studio where the "team" is a fleet of AIs.
>
> 一个人指挥一支 AI 舰队做游戏，沉淀下来的技能库。

## What this is / 这是什么

I'm not a programmer. I run a small game studio by directing multiple AIs in parallel —
one builds games, one makes videos, one operates social accounts — while I set direction
and accept or reject the finished work.

我不是程序员。我经营一个小游戏工作室的方式，是并行指挥多个 AI 干活：
一个做游戏、一个做视频、一个运营账号，我负责定方向和验收成品。

These skills are the operating rules that made that work: how to dispatch a brief to
another AI, how to patrol many work lines without drowning in status noise, and how to
verify a deliverable before claiming it's done. Each one was written after a real
failure, not from theory.

这些技能是让这套打法跑通的操作规则：怎么给另一个 AI 派单、怎么巡检多条
工作线而不被状态噪音淹没、怎么在宣称完成之前先亲手验证。每一个都来自
真实翻车，不是纸上谈兵。

## Skills / 技能清单

| Skill | What it does / 用途 |
|---|---|
| [verify_before_claiming](skills/verify_before_claiming/SKILL.md) | Verify links, premises and deliverables in the recipient's environment before claiming done · 宣称完成前，先在接收方环境里亲验 |
| [accept_delegated_ai_pipelines](skills/accept_delegated_ai_pipelines/SKILL.md) | Accept multi-stage work built by another AI, stage by stage · 逐段验收另一个 AI 建的流水线 |
| [patrol_delegated_work_lines](skills/patrol_delegated_work_lines/SKILL.md) | Patrol many delegated lines from one board, surface only changes · 一块看板巡检多条线，只报变化 |
| [consolidate_feedback_before_dispatch](skills/consolidate_feedback_before_dispatch/SKILL.md) | Brief prompt + boundaries, feedback in one batch, one adjustment round · 简版派单、反馈攒批、一轮调整 |
| [confirm_negated_scope_corrections](skills/confirm_negated_scope_corrections/SKILL.md) | Parse "not X, only Y" corrections literally and sweep old docs · 否定式更正按字面执行并清扫旧文档 |
| [preflight_user_action_steps](skills/preflight_user_action_steps/SKILL.md) | Test every link and premise before asking the user to click · 让用户动手前先自测链接与前提 |
| [manage_ai_fleet_tasks](skills/manage_ai_fleet_tasks/SKILL.md) | Inventory and deduplicate scheduled tasks across your AI fleet · 盘点清理整个 AI 舰队的定时任务 |
| [serialize_shared_mac_control](skills/serialize_shared_mac_control/SKILL.md) | Serialize control of a shared Mac; classify tools by where they execute · 共享 Mac 操控串行化，按执行地分类工具 |
| [direct_delegated_video_production](skills/direct_delegated_video_production/SKILL.md) | Direct long-form AI video: locked spec, story first, verified delivery · 指挥 AI 做长视频：锁规格、故事优先、验交付 |
| [publish_games_as_xiaohongshu_mini_tools](skills/publish_games_as_xiaohongshu_mini_tools/SKILL.md) | Ship HTML games as Xiaohongshu mini tools that pass review · 把 HTML 游戏发布成小红书小工具并过审 |
| [hand_over_team_websites](skills/hand_over_team_websites/SKILL.md) | Hand over websites only after recipient-side access checks and a pilot · 网站交付先验接收方能不能打开 |
| [restore_persistent_local_services](skills/restore_persistent_local_services/SKILL.md) | Restore local services after reboot/rotation and prove recovery · 本地服务重启后恢复并证明真的活了 |

## How to use / 怎么用

Each skill is a single `SKILL.md`. Copy the folder into your agent's skills directory,
or paste the file into a conversation as operating instructions. They are written for
an AI agent to follow, in plain imperative English.

每个技能就是一个 `SKILL.md`。把文件夹放进你的 agent 技能目录，
或者直接把文件内容粘进对话当操作指令。全文是写给 AI 执行的祈使句。

## Principles / 几条原则

- **Verify before claiming.** A delegate's "done" is a claim, not evidence.
  宣称完成前先亲验，别人的「做完了」只是说法，不是证据。
- **Brief dispatch, full run.** Goal + boundaries once, then let it finish.
  简版派单、边界一次说清，然后放手干到尾。
- **Report changes, not rounds.** Silence when nothing changed.
  只报变化，不报流水；没变化就安静。
- **Unverified is a valid verdict.** Never upgrade it to "passed" to look tidy.
  「未核实」是合法结论，不许为了好看改成「通过」。

## License / 许可

MIT — use them, adapt them, ship your own fleet. · 随便用、随便改，组你自己的舰队。
