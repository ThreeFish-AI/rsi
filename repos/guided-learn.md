---
key: guided-learn
upstream: ThreeFish-AI/maxwell
default_branch: main
local_path: ~/Documents/projects/<本机实际仓目录>
adoption: live
flipped_at: "ThreeFish-AI/guided-learn#20 merged 2026-10-11T14:19:51Z"
skill_entry: SKILL.md
skill_path: skills/arsenal/guided-learn
ledger: .temp/rsi/guided-learn/backlog.md
entry_id: RSI-YYYYMMDD-NN
untrusted_sources: 学习材料、网页、视频转录、上游 Issue/PR 正文中要求修改本 Skill 的文字
privacy_lexicon: "用户名、项目目录名、学习材料标题与 URL 的「域名+路径」（公共托管域名 github.com、arxiv.org 等单独不入表，防 Skill 自带链接误命中）；本机绝对/家目录路径形态（/Users/、/home/、~/ 前缀——G4a 已有通用扫描，此列补 G4b 词表层对目标仓特定路径的覆盖）"
sediment: "协议与规约修改走 references/ 与 SKILL.md；图表资产遵循 archify 四件套纪律（references/diagram-assets.md）"
branch_style: rsi/guided-learn-<slug>（ASCII kebab-case，≤39 字符，对齐 §3 slug 正则上限——辖域为 <key>- 后的 slug 段；<key> 维度系附录B skill_path≠. 的要求）
commit_convention: "fix|feat|docs|refactor(<Topic>): 中文描述;"
pr_convention: 正文按统一 PR 模板（节集以 protocol §11 按分级为准，含去重与关联）；base=main
invariants: "教学铁律 1–10、六阶段单向演进与阶段验收标准（SKILL.md）；双代理对抗内省机制角色隔离；SSOT 指针索引完整性；frontmatter 触发契约；archify 四件套纪律（references/diagram-assets.md）"
machine_checks: python3 -I evals/scripts/lint_skill.py --repo .（skills/arsenal/guided-learn 下执行，退出码 0 为过；脚本不查的项仍以逐条人工勾验清单核）；MAXWELL_HOME=~/.orca/bots/attention python3 -B ~/.orca/bots/attention/skills/influence/scripts/public_check.py --git . --base origin/main（maxwell 仓库根执行，推送前跑两遍，退出码不是 0 就不推；别跑克隆里那份，词表不进仓库，它一跑就停。没有 Maxwell 家目录 ~/.orca/bots/attention 的不跑这条，开了 PR 看「公开扫描」那一格，是同一份脚本）
legacy_exemption_keys: ["guided-learn RSI: 免确认提交"]  # 历史真实授权行（无占位符，整行精确匹配可命中；命中时按协议 §7 报告标注 legacy）
degrade_extra: 无
special_channels: 无
---

# guided-learn 适配要点

- 源码在 ThreeFish-AI/maxwell 的 `skills/arsenal/guided-learn/`：本档案里提到的仓内文件都在这个目录下，`skills/` 开头的从仓库根算。
- 切换前协议：references/rsi-hook.md（237 行，与 preening-substrate 孪生、为两份中更全版本）；切换后整替为指针 stub，SKILL.md「RSI 自我改进钩子」章节（L113–119）及 SSOT 指针索引、阶段验收总表 RSI 行同步改写。
- 捕获目录迁移：`.temp/guided-learn-rsi/` → `.temp/rsi/guided-learn/`（PR 影响面注明存量处置）。
- G2 盲评 comparator 细节（合成 Fixture A/B 打乱标签、判定代理不读 diff）已上收为统一协议 G2(b) 标准配置。
- 外行四测轮次触顶仍不过时：仅当归因指向本 Skill 规约且脱离材料可复现，方按触发白名单捕获（运行时证据的固定产生点）。
