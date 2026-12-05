# quxueshe_kazike

数字生命卡兹克（@KKKKhazix）两个写作类开源 Skill 的**完整离线快照**，附一份写给零基础用户的上手指南。

做这个仓库的原因很直接：上游随时可能改版甚至下架，而这套东西的价值全在"规则"上——规则一变，你已经调好的手感就没了。这里存的是一份不会变的版本。

## 30 秒上手

已经有 Claude Code 或 Codex，只想赶紧用：

```powershell
$dst = "$env:USERPROFILE\.claude\skills"
New-Item -ItemType Directory -Force -Path $dst | Out-Null
Copy-Item ".\upstream\khazix-skills\khazix-writer" -Destination $dst -Recurse -Force
Copy-Item ".\upstream\human-writing\human-writing" -Destination "$dst\human-writing" -Recurse -Force
```

然后对 Agent 说"帮我写篇文章"，它就会按这套规则干活。

没装过命令行工具、不知道 Skill 是什么的，看 **[上手指南.md](./上手指南.md)**，从装 Node.js 讲起。

## 装的是什么东西

| 目录 | 是什么 | 一句话 |
| :--- | :--- | :--- |
| `upstream/khazix-skills/khazix-writer/` | 卡兹克文风写作 | 用他的口吻写公众号长文，带四层自检 |
| `upstream/human-writing/human-writing/` | 活人感写作（通用版） | 不模仿谁，只治"AI 味"，适合写自己的东西 |
| `upstream/khazix-skills/hv-analysis/` | 横纵分析法 | 纵向追历史、横向比竞品，出万字研究报告 |
| `upstream/khazix-skills/leader/` | 领导 | 把模糊想法变成可执行任务书 |
| `upstream/khazix-skills/storage-analyzer/` | 清理垃圾 | 扫全盘出分级清理报告，删文件要你确认 |
| `upstream/khazix-skills/aihot/` | AI 资讯 | 一句话拿 AI 日报，无需 API Key |
| `upstream/khazix-skills/neat-freak/` | 洁癖 | 对齐项目文档、规则文件与 Agent 记忆 |

**新手建议先玩 `human-writing`**，它不会把你带成别人的腔调。

## 仓库结构

```text
quxueshe_kazike/
├── 上手指南.md                零基础操作指南
├── 快照与更新说明.md           来源、校验、更新策略
├── upstream/                 源码快照（可直接复制安装）
├── releases/                 上游 Release 安装包 + SHA256
└── history/                  完整 git 历史（bundle）
```

## 版本

| 项目 | 版本 | commit | 快照日期 |
| :--- | :--- | :--- | :--- |
| khazix-skills | v1.3.1 | `76fc0f8` | 2026-12-05 |
| human-writing | v1.2.0 | `288297b` | 2026-12-05 |

## 三条使用红线

1. **不用于公文、合同、技术文档、代码、翻译**——这类 Skill 会主动清掉小标题、列表和冒号，正式文书会被拆坏。
2. **它不替你编经历**。缺真实细节的地方它会留括号等你补，这是特性不是 bug。
3. **不要盲目跟上游更新**。规则变多不等于变好，升级前拿同一篇素材对比新旧两版。

## 许可

上游两个项目均为 MIT 协议，可自由使用、修改、再分发，保留版权与许可声明即可。各目录内的 `LICENSE` 为原文，未作改动。

本仓库的 `上手指南.md`、`快照与更新说明.md`、`README.md` 由本仓库自行撰写，同样以 MIT 发布。

原项目地址：

- https://github.com/KKKKhazix/khazix-skills
- https://github.com/KKKKhazix/human-writing
