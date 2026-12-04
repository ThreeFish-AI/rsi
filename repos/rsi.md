---
key: rsi
upstream: ThreeFish-AI/rsi
default_branch: main
local_path: ~/Documents/projects/<本机实际仓目录>
adoption: live
flipped_at: "bootstrap"
skill_entry: SKILL.md
ledger: .temp/rsi/rsi/backlog.md
entry_id: RSI-YYYYMMDD-NN
untrusted_sources: RSI 运行时接触的一切外部文本（目标业务仓库内容、学习材料、网页、Issue/PR 正文）
privacy_lexicon: 用户名、目标业务仓库名、私有上下文关键词；公共托管域名不入表；本机绝对/家目录路径形态（/Users/、/home/、~/ 前缀——G4a 已有通用扫描，此列补 G4b 词表层对目标仓特定路径的覆盖）
sediment: "协议改动走 references/protocol.md 与三份子代理底稿，适配档案增改走 repos/*.md，两者分级与 Draft 形态均按协议 §12 自举条款；SKILL.md 触发契约（description）改动须同批更新 evals/trigger-evals.json 并过正负例（声明与数据同批改）；README 仓库结构表与注册仓库表为本仓索引，新增/改名文件同批登记"
branch_style: rsi/<slug>
commit_convention: "feat|fix|docs|refactor(protocol|adapter|skill)|chore(changelog): 中文描述;"
pr_convention: "正文按统一 PR 模板；触碰协议一律 Draft PR；CHANGELOG [Unreleased] 同批登记；base=main；CHANGELOG 体例参数式样：分类 bullet 归位（### 新增/更改/修复）、条目单物理行、尾注式「（…）（#N）」（#N 紧贴句号前；源自行「（源自 RSI-YYYYMMDD-NN）」）、外部仓 PR 一律限定式指称 <owner>/<repo>#N、引文含 @/+ 形态先对协议 §5 G4a email 正则自命中自查、同批多 T1 的 PR 号回填可合并一个 commit（（#N1, #N2））、条目顺序（条件：向 [Unreleased] 分类列表登记新条目；做法：新条目置所在分类列表首位，按合并先后新者在上，不按 PR 号降序插入，PR 号序与合并序分叉时（建得早、号小而合并晚的 PR）仍置首；坑位：现值号序单调的段落读起来像 PR 号降序，锚定现值只看分类标题下的插入位，多 PR 在途时各自置首、合并解冲突按后合并者在上）"
invariants: "零可执行代码（扫描以协议内嵌 bash 呈现，仓内不携带 scripts/）；G 门禁只增不减、编号与语义冻结（改动即 T3）；门禁判据单调演化律（判据见协议 §12，本档案不复述）；SSOT 三层切分原则本身（协议在本仓/仓内事实在各仓/适配档案仅指针与参数）；全部适配档案 invariants 指针有效（死链即 G1 失败）"
machine_checks: 无（以逐条人工勾验清单替代）
legacy_exemption_keys: []
degrade_extra: 无
special_channels: 无
---

# rsi 适配要点（自举）

- 本仓库是统一机制的宿主，恒为 `adoption: live`；对本协议、子代理底稿、适配档案的改动按语义分级、一律 Draft PR，判据见 [protocol.md §12 自举](../references/protocol.md#12-注册与自举)。
- 新仓库接入：向本仓提 PR 新增 `repos/<repo-key>.md`（adoption: pending）+ 目标仓薄指针 Hook 切换 PR；后者合并后本档案系统内该仓置 live，SSOT 原子翻转。
- Context-Reviewer 回路发现的「本协议可改进」类 Finding，只能登记新条目走下一轮 Draft PR（分级按协议 §12），不得当场自改（递归防护）。
