---
key: vibe-tts
upstream: ThreeFish-AI/maxwell
default_branch: main
local_path: ~/Documents/projects/<本机实际仓目录>
adoption: live
flipped_at: "ThreeFish-AI/dub#1 merged 2026-10-13T08:19:07Z"
skill_entry: SKILL.md
skill_path: skills/arsenal/vibe-tts
ledger: skills/arsenal/vibe-tts/docs/.agents/issue.md（仓内 ledger；仓库根的 docs/.agents/issue.md 是 maxwell 自己的，不往里写）
entry_id: RSI-NNN（三位递增，从 ledger 既有最大号顺延）；在途占号避让见 protocol §3 编号式样注
untrusted_sources: 待配音的文本内容、用户提供的声音样本及其来源说明；上游 vibe-video 的 Issue 正文，上游教训一律写全 URL 引用
privacy_lexicon: 声音样本生物特征纪律——样本路径、音频、样本指纹与说话人身份绝不进任何 RSI 材料；输出目录与数据目录的实际路径；公共托管域名不入表；本机绝对/家目录路径形态（/Users/、/home/、~/ 前缀——G4a 已有通用扫描，此列补 G4b 词表层对目标仓特定路径的覆盖）
sediment: "机制契约改动走 references/（CONTRACT/ENGINES/STYLES/ENV/VOICE-REFS）与 SKILL.md（正文守 8000 字符预算）；CHANGELOG [Unreleased] 登记；ledger 条目回填 PR 与 commit 链接；复发不新开编号，原条目追加带日期复盘点"
branch_style: rsi/vibe-tts-NNN-<topic>（<key> 维度系附录B skill_path≠. 的要求）
commit_convention: "{Header}(Topic): 中文摘要;（Header 取 feat|fix|docs|refactor|test|chore，Topic 为英文简称）"
pr_convention: 标题中文 conventional、单条或攒批编号都入标题；描述含 G0–G4 核验回执表（统一协议 §5 格式）；触碰不变量逐项点名；base=main
invariants: "vibe-tts 的 SKILL.md「授权铁律」「服务生命周期」「关键不变量」三节与 references/STYLES.md、VOICE-REFS.md（清单本体留仓内：风格预设只增不改、缓存摘要格式冻结并以黄金哈希钉死、index-tts 实跑须 --final-voice 具名授权、声音样本不入库、库模块 vibe_tts_ 前缀防撞名、服务只按端口起停绝不 pkill -f 等）；执法测试 tests/test_digest.py（黄金哈希；vibe-video 经委托继承同一份实现，不留镜像副本）、tests/test_module_names.py、tests/test_watchdog.py"
machine_checks: "uv run --no-project --with pytest --with numpy --with mutagen --with soundfile --with fastapi --with httpx --with pydantic --with uvicorn python -m pytest tests -q（skills/arsenal/vibe-tts 下执行）；MAXWELL_HOME=~/.orca/bots/attention python3 -B ~/.orca/bots/attention/skills/influence/scripts/public_check.py --git . --base origin/main（maxwell 仓库根执行，推送前跑两遍，退出码不是 0 就不推；别跑克隆里那份，词表不进仓库，它一跑就停。没有 Maxwell 家目录 ~/.orca/bots/attention 的不跑这条，开了 PR 看「公开扫描」那一格，是同一份脚本）"
legacy_exemption_keys: []
degrade_extra: 拷贝式安装时大声退出，绝不改无版本控制副本；是不是拷贝式按协议 §2 入账硬条件③ 判，不看 skill 目录有没有 .git（maxwell 的子目录本来就没有）；例外：Maxwell 家目录里那份（没有 .git、往上三级的目录里有 SOUL.md）不算拷贝式安装，改动同样走 maxwell 的 PR；出路=GitHub Issue 草稿或 clone maxwell 迁移条目
special_channels: 无
---

# vibe-tts 适配要点

- 源码在 ThreeFish-AI/maxwell 的 `skills/arsenal/vibe-tts/`：本档案里提到的仓内文件都在这个目录下，`skills/` 开头的从仓库根算。
- vibe-tts 是 vibe-video 配音（TTS）机制的 SSOT：风格预设、缓存摘要、HTTP 客户端、版本库原语与 IndexTTS 服务端住在这里，vibe-video 的 `tts.py` 定位后 import 并再导出。改动这些原语的 PR 以 vibe-tts 的 `tests/test_digest.py` 黄金哈希为唯一判据；vibe-video 经委托继承同一份实现，不留镜像副本，无需双仓核对。
- 切换后本仓为**单仓薄钩子**形态：`references/rsi-hook.md` 是指针 stub，无独立 RSI.md；ledger 在仓内 `docs/.agents/issue.md`，条目 `RSI-NNN` 三位递增。
