---
key: vibe-video
upstream: ThreeFish-AI/maxwell
default_branch: main
local_path: ~/Documents/projects/<本机实际仓目录>
adoption: live
flipped_at: "ThreeFish-AI/vibe-video#43 merged 2026-10-11T14:15:03Z"
skill_entry: SKILL.md
skill_path: skills/arsenal/vibe-video
ledger: skills/arsenal/vibe-video/docs/.agents/issue.md（仓内 ledger；仓库根的 docs/.agents/issue.md 是 maxwell 自己的，不往里写）
entry_id: I-NNN（三位递增，从仓内 ledger 既有最大号顺延；刻意不用 ISSUE- 前缀——ISSUE- 指上游 negentropy 台账的 ISSUE-162 类条目，跨仓区分由 protocol §7 <repo-key>/<编号> 指称承载）；在途占号避让见 protocol §3 编号式样注
untrusted_sources: 视频工作区内容、上游 negentropy Issue 正文；上游教训一律写全 URL 引用
privacy_lexicon: 声音样本生物特征纪律——样本路径与音频绝不进任何 RSI 材料；工作区/集目录名；公共托管域名不入表；本机绝对/家目录路径形态（/Users/、/home/、~/ 前缀——G4a 已有通用扫描，此列补 G4b 词表层对目标仓特定路径的覆盖）
sediment: "规格修改走 references/ 与 SKILL.md（按需加载表等量压缩守 8000 字预算）；CHANGELOG [Unreleased] 登记；ledger 条目回填 PR 与 commit 链接；复发不新开编号，原条目追加带日期复盘点"
branch_style: rsi/vibe-video-NNN-<topic>（<key> 维度系附录B skill_path≠. 的要求）
commit_convention: "feat(rsi): 中文描述（I-0NN）;"
pr_convention: "标题中文 conventional、单条或攒批编号都入标题；描述含 G0–G4 核验回执表（统一协议 §5 格式）；触碰不变量逐项点名；base=main；CHANGELOG 体例参数式样：分类 bullet 归位（[Unreleased] 下 ### Added/Changed/Fixed，破坏性变更另立 ### Breaking 节）、条目单物理行、粗体标题后括注「（I-NNN，PR [#N]（本仓 PR 链接））」、本仓 PR 链接全条只出现一次（PR 号回填只填标题括注一处，句尾不再追加「[PR #N]（链接）」；他仓 PR 写全 URL、不计入本仓链接计数）、句尾以「背景见 [台账]（指向 docs/.agents/issue.md）。」收尾"
invariants: "不变量清单（RSI.md 第九节，清单本体留仓内：阶段编号对齐、narration.md 唯一 SSOT、frozen Remotion skeleton、复制不共享边界、SKILL.md 路由壳纪律、建模手册有界等）；部分条目自带执法测试标记（上游清单内注）"
machine_checks: "VIBE_TTS_HOME=$PWD/../vibe-tts uv run --no-project --with pytest --with numpy --with pillow --with mutagen --with soundfile python -m pytest tests -q（skills/arsenal/vibe-video 下执行；VIBE_TTS_HOME 指到克隆里旁边那份 vibe-tts，不带就去主目录找装好的，没装的话一条都跑不起来）；MAXWELL_HOME=~/.orca/bots/attention python3 -B ~/.orca/bots/attention/skills/influence/scripts/public_check.py --git . --base origin/main（maxwell 仓库根执行，推送前跑两遍，退出码不是 0 就不推；别跑克隆里那份，词表不进仓库，它一跑就停。没有 Maxwell 家目录 ~/.orca/bots/attention 的不跑这条，开了 PR 看「公开扫描」那一格，是同一份脚本）"
legacy_exemption_keys: []
degrade_extra: 拷贝式安装时大声退出，绝不改无版本控制副本；是不是拷贝式按协议 §2 入账硬条件③ 判，不看 skill 目录有没有 .git（maxwell 的子目录本来就没有）；例外：Maxwell 家目录里那份（没有 .git、往上三级的目录里有 SOUL.md）不算拷贝式安装，改动同样走 maxwell 的 PR；出路=GitHub Issue 草稿或 clone maxwell 迁移条目
special_channels: "RSI.md 保留节——触发分流四象表（视频内容问题走既有 QA 回路不进 RSI）；建模经验分支（第十节：Generator/Reflector/Curator 分权、权重生命周期、压缩阶梯、check_playbook.py 执法）；$T worktree 与候选行交接契约；SKILL.md 描述/路由改动的 evals 新旧对拍（RSI.md §四仓内附加执法资产）"
---

# vibe-video 适配要点

- 源码在 ThreeFish-AI/maxwell 的 `skills/arsenal/vibe-video/`：本档案里提到的仓内文件都在这个目录下，`skills/` 开头的从仓库根算。
- 切换方式为外科手术拆分：RSI.md（131 行）保留「一、触发与分流」四象表、「十、建模经验分支」全文与仓内特殊节；通用流程（登记纪律通用部分、旧四道门、子代理通用协议、PR 规范通用部分、失败出路、统一降级）上收统一协议，原地改指针。
- 门禁映射：旧 G1–G4 → 统一 G1/G2(a)/G2(b)/G3（见统一协议附录A）；ledger 既有历史条目引用保持可读。
- 建模经验分支是内容侧唯一 RSI 通道：制片中主 Agent 只许向 MODELING-PLAYBOOK 候选区追加一行（+用户/−用户/+主 三种信号），策展与晋升由 fresh-context 子代理攒批处置——该主流程内嵌行为留在仓内，不走统一 PR 回路。
- 主 Agent 自评为弱信号（w=1），不得单独推动条目晋升；删并既有条目 ≥3 条或触发压缩时另起独立核验子代理。
