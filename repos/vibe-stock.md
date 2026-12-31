---
key: vibe-stock
upstream: ThreeFish-AI/maxwell
default_branch: main
local_path: ~/Documents/projects/<本机实际仓目录>
adoption: live
flipped_at: "ThreeFish-AI/vibe-stock#12 merged 2026-10-31T00:55:10Z"
skill_entry: SKILL.md
skill_path: skills/arsenal/vibe-stock
ledger: .temp/rsi/vibe-stock/backlog.md
entry_id: RSI-YYYYMMDD-NN
untrusted_sources: "目标业务仓库内容、行情/新闻等外部数据文本、Issue/PR 正文（含 blueprint 仓库 daily_stock_analysis）"
privacy_lexicon: "用户名、目标业务仓库名以外的私有上下文关键词、本机绝对/家目录路径形态（/Users/、/home/、~/ 前缀）"
sediment: "经验落 SKILL.md 路由壳与 references/ 规约文本、参考实现落 batch/、策略判据只动 strategies/*.yaml；规约句三属性（适用条件/做法/坑位）；产物类经验优先沉淀 SSOT 布局与一致性校验清单"
branch_style: "rsi/vibe-stock-<slug>（<key> 维度系附录B skill_path≠. 的要求）"
commit_convention: "feat|fix|docs|refactor|chore(changelog): 中文描述;"
pr_convention: "中文标题与正文；功能变更常规 PR、触碰红线不变量或裁决链语义一律 Draft；CHANGELOG 同批登记；base=main"
invariants: "指针→skills/arsenal/vibe-stock/CONTRIBUTING.md：红线四条（不下单/敏感信息零落盘/RiskGuard 只降不升/门禁只收严-selftest 全绿）与『改一处规约须同步全部指针（判表/PIPELINE/README）』SSOT 纪律"
machine_checks: "uv run --no-project scripts/adjudicate.py --selftest && uv run --no-project scripts/diagnose.py --selftest && uv run --no-project scripts/postmortem.py --selftest && uv run --no-project scripts/lens.py --selftest（skills/arsenal/vibe-stock 下执行）；MAXWELL_HOME=~/.orca/bots/attention python3 -B ~/.orca/bots/attention/skills/influence/scripts/public_check.py --git . --base origin/main（maxwell 仓库根执行，推送前跑两遍，退出码不是 0 就不推；别跑克隆里那份，词表不进仓库，它一跑就停。没有 Maxwell 家目录 ~/.orca/bots/attention 的不跑这条，开了 PR 看「公开扫描」那一格，是同一份脚本）"
legacy_exemption_keys: []
degrade_extra: 无
special_channels: 无
---

# vibe-stock 适配要点

- 源码在 ThreeFish-AI/maxwell 的 `skills/arsenal/vibe-stock/`：本档案里提到的仓内文件都在这个目录下，`skills/` 开头的从仓库根算。
- **金融红线（无条件全局规则）**：任何沉淀经验不得放宽 vibe-stock 红线四条（完整定义见 frontmatter invariants 指针→CONTRIBUTING.md）——带「允许升级 / 放宽判据」语义的候选即拒绝，不进入门禁核验。
- **批量层与裁决链分离**：批量诊股经验落编排层——参考实现落 `batch/`、策略判据只动 `strategies/*.yaml`；编排类经验不触碰 `scripts/` 裁决语义（验票 / 聚合 / RiskGuard 的行为变更须独立条目并过 selftest 破坏性实验）。
- **信号登记以 signals.json 为 SSOT**：信号与登记口径（register_signal、价格口径等）只动登记链 `~/.vibe-stock/signals.json`，报告与后验一律从其派生，不在报告层复制登记事实。
- **批量公平性口径**：批量诊股的中间 tier 运行禁 WebSearch 兜底——单票流程「关键情报块 fetch_failed 可兜底并降置信」的特权不外溢到批量段（防跨标的取证口径不对称污染横向比较）；兜底仅限单票深诊段。
