# CHANGELOG

模板版本记录。破坏性变更（目录改名、skill 接口变化、schema 不兼容调整）必须在此标注迁移方法。

## v0.4.8 (2026-12-17)

- **工具兼容性补上 Pi（pi coding agent）。** 它读 `~/.pi/agent/AGENTS.md` 作全局规则，也直接扫 `~/.agents/skills/`，所以 bootstrap 现有的三处挂载已经覆盖它，脚本不用改。专项实例仓内的 `.agents/skills/` 要先信任项目才加载，没信任时静默退回全局同名 skill；已信任时仓内的优先。`README.md` 兼容表、`SETUP-FOR-AI.md` 的入口清单、`docs/workflows/记忆与多Agent.md` 同步。
- 仓内记忆索引在 pi 里由规则仓安装的全局扩展载入，本仓不涉及。
- 迁移：升级 merge 即可。用配套规则仓的机器重跑一次它的安装命令，pi 的规则入口和扩展才会就位。

## v0.4.7 (2026-11-18)

- **`AGENTS.md` 规则正文去掉历史注记，规则与理由不变。** 「合并确认门与一任务一合」一段删去事故日期，改为直接写出后果：同一任务会在 `main` 上留下多个 merge 节点。「多工具入口」一段删去 `v0.3.0 起`、`v0.2.4 起` 两处版本号，保留「不用相对软链」与「保证 worktree 内可见」两条理由。规则文件是给模型执行的，规则从哪个版本、哪次事故开始只对追溯有用，这类信息留在本文件和提交历史里。
- 迁移：升级 merge 即可。实例段里自己写的生效日期、版本号可按同样方式处理。

## v0.4.6 (2026-11-18)

- **`bootstrap.sh` / `bootstrap.ps1` 印出的全局路由段同步规则仓的新写法**：「回复里用一行交代写回结果」一条的条件由「做过写回判断的那一轮」改为「本节被触发的那一轮」，并写明未触发的轮次不写这一行。原条件由模型自己认定，按字面执行就成了每轮都写：改一行规则、合并、推送这类不触发本节的轮次，回复里也带上了这一行。
- 迁移：升级 merge 即可。已按 bootstrap 的 B 方案手工粘贴过路由段的机器，把全局文件里的这一条换成新版。

## v0.4.5 (2026-10-31)

- **`lint-wiki.py` 增两条欠账提示，语义体检做没做在每次提交时都看得见。** 机械层由 `sync.sh` 每次提交前自动跑；语义六项只挂在写入的收尾，跳过了没有任何信号。维护者的两个实例按月日志计：一个 164 条 ingest 对 17 条 lint 日志，另一个近两个月 252 条对 4 条，而且每次体检都只查本轮写的页。新增两条提示，都不计退出码：
  - 语义体检欠账：上一条 lint 日志之后又有几条 `ingest` / `query` / `correct` 日志（`ops` 不计），并写明上一条 lint 的日期与距今天数；还没有任何 lint 日志时报已有的写入条数。月日志按约定新条目在顶部，同一天内按文件里的位置判先后。
  - 待核验账龄：`wiki/risks/` 下「最后核验」首条早于今天超过 30 天的页，汇总成一条并列出最久的三页；只写到月份的页不算账龄，仍由原有的一条提示。
  - 新参数 `--today YYYY-MM-DD` 固定计算天数的日期，供测试用；默认取本机今天。
- `docs/schemas/wiki.md`「体检（lint）」一节、lint Skill 第 4 步（三条提示各自怎么处理）、`scripts/README.md` 同步。
- 测试：`tests/test_lint_wiki.py` 加十例。欠账五例：写入之后做过体检不提示、`ops` 不计、同一天按位置判先后、跨月计数、没有 lint 日志；账龄五例：超期提示、恰好 30 天不提示、最久三页按日期排序、只到月份的不算账龄、事实页不算账龄。最小夹具的月日志在 ingest 之后补了一条 lint，原有「没有任何提示」的用例断言不变。
- 迁移：无动作，升级 merge 即可。升级后第一次 lint 多半会出现这两条提示，按 lint Skill 第 4 步处理；不要为了消提示补写 lint 日志或改核验日期。

## v0.4.4 (2026-10-30)

- **写回时点从「任务收口」改为「可复用结论成形的当轮」。** 原写法让 ingest 发生在收口之后：任务最后还在等用户拍板（合入、验收）时，写回跟着往后排，回复里又不一定交代 wiki 写没写，用户只好每次手动说「收尾」来确认。维护者本机的 Claude Code 会话记录里，手动「收尾」的 22 个会话有 14 个在收尾前其实已经写过。现在：定位到根因、方案拍板、验证通过就在当轮 ingest，不等合入、清理或用户说「收尾」，之后有订正就更新同一页；判定不写也在回复里用一句说明。改动落在 `AGENTS.md`（节名改为「Ingest 时点与自动上传」）、`docs/schemas/wiki.md`、`docs/schemas/分区与共享.md`、`docs/workflows/工作方式.md`、ingest Skill 的 description、`README.md`、`SETUP-FOR-AI.md`。作为 sync 提交一步名称的「收口」不变。
- **`bootstrap.sh` / `bootstrap.ps1` 印出的全局路由段同步规则仓的新写法**：写回一条改为结论成形当轮写回并运行 sync，另加一条「做过写回判断的那一轮，回复里用一行交代结果」。
- 测试：`tests/test_skill_contracts.py` 加一条契约，上述文件与两份 bootstrap 里不得再出现把写回时点绑在收口上的说法，仓根 `AGENTS.md` 与 `docs/schemas/wiki.md` 须写明结论成形的当轮 ingest、判定不写也在回复里交代。
- 迁移：升级 merge 即可。实例若在实例段或自己的口径文档里写过「收口后 ingest」一类的时点，按新写法改；已按 bootstrap 的 B 方案手工粘贴过路由段的机器，把全局文件里的写回一条换成新版两条。

## v0.4.3 (2026-10-06)

- **修复：`sync.sh` 不接受已暂存的删除与改名。** 路径校验只认「磁盘上存在」或「暂存区里有」，`git rm`、`git mv` 会把旧路径从两处同时拿掉：传旧路径报「路径不存在，也不是已跟踪文件」并以 1 退出；`git mv` 之后只传新路径时以 0 退出，旧路径的删除却留在暂存区，HEAD 里旧页还在而本次提交的分区索引已不列它，残留的删除还会被别的会话不带路径的 `git commit` 带走。现在 HEAD 里有的路径也算已跟踪，可以传入；`git add` 只交还能暂存的路径，已暂存的删除由判空与提交按原路径带上；可暂存的路径一个都不剩时不调用 `git add`（只剩排除项的 `git add` 会暂存整个工作区）；排除项按交给 `git add` 的路径重新挑，避免 v0.4.2 修过的前缀裁剪在这里复发。普通 `rm`、`mv` 的用法不变。
- **提交后的遗留提示分两类。** 暂存区里还剩的改动，落在内容白名单内的报成「内容目录里还有已暂存、但没传给本次提交的改动」并提示补传路径，白名单外的仍按骨架改动报；路径用 `-z` 取，中文与含空格的路径按原样列出。此前一律报成「白名单外」，中文路径是八进制转义。
- 测试：`tests/test_sync_guards.py` 加六例（`git mv` 后同时传新旧路径、`git rm`、整目录 `git rm -r`、只传新路径时的遗留提示、只传已暂存删除时不暂存整个工作区、整目录删除且其下有排除项时新文件照常提交），`committed_files` 辅助函数关掉 `core.quotePath`、中文路径原样比较。缺陷由专项实例升级验收时在临时克隆里复现；修复后按该实例登记的排除项预跑了收口相关测试与这三种用法。
- 迁移：无动作，升级 merge 即可。实例若有这个缺陷留下的已暂存删除（`git status` 里首列为 `D` 的内容目录路径），升级后把这些路径传给 `sync.sh` 补提交。

## v0.4.2 (2026-10-02)

- **修复：登记了 `CONTENT_EXCLUDES` 的实例里，`sync.sh` 按路径提交会漏掉新建文件。** v0.4.0 起 `sync.sh` 把全部排除项接在传入路径后面交给 `git add`。`git add` 按正向路径的公共目录前缀裁剪全部 pathspec，排除项不参与前缀计算却同样被裁；前缀不短于排除项字符串时，排除项会匹配一切，未跟踪的新文件被排除，而 `git add` 仍返回 0（git 2.50.1 实测）。表现是：只传一个较深目录里的新文件时，脚本报「无变更可提交」并以 0 退出；同时传了已跟踪文件的修改时，提交一步报 pathspec 不匹配而失败。没有登记排除项的实例不受影响；v0.3.11 及以前按多个顶层目录暂存，公共前缀为空，也不触发。现在只把落在传入路径之下的排除项交给 git（这类排除项与正向路径共用前缀，裁剪后仍然正确），含通配符的排除项照旧全部带上。
- **传入的路径落在排除项之下时由脚本跳过并提示**，不再交给 git 静默处理；传入的路径全在排除项之下时报「无变更可提交」并以 0 退出。传入的目录盖住排除项（如传 `inputs/raw`、排除 `inputs/raw/source-a`）时照常排除。
- 测试：`tests/test_sync_guards.py` 加三例（新文件在排除项之外的三种传法、排除项之下的路径跳过并提示、全部被跳过时不提交）。实例登记了排除项时，模板自带的 `SyncOwnPathsTest` 也会在实例里按实例的排除项实跑。
- **更正 v0.4.0 的迁移说明。** 第 2 步（生成索引、根索引加分区入口）是必须的，原文写成了可以不做：升级后第一次 `sync.sh` 就会生成各分区索引，根索引把页面直接列在表里、没有分区入口的实例，不加入口 lint 会报「子索引未入根 index」。第 3 步改标为可选，并注明生成的索引只有标题。v0.4.0 条目里的原文已改。
- 迁移：无动作，升级 merge 即可。登记了 `CONTENT_EXCLUDES` 的实例不要停在 v0.4.0 或 v0.4.1，直接升到本版。

## v0.4.1 (2026-10-02)

- **因订正结论而改名的页不加 `曾用标题：`。** v0.4.0 的规则是页面改名或并入另一页时一律加一行旧标题，生成索引会把它附在条目后面。旧标题本身带着结论、而改名正是因为这个结论被推翻时，原样进索引会与现标题相反，被推翻的说法继续参与选路。换说法而结论不变的改名、并入另一页，照旧要加。`docs/schemas/wiki.md` 与 ingest Skill 同步；`scripts/build-index.py` 不改。`tests/test_skill_contracts.py` 加一条契约。
- 迁移：无动作，升级 merge 即可。已有页面里若有因订正改名而留下的 `曾用标题：` 行，删掉后运行一次 `python3 scripts/build-index.py`。

## v0.4.0 (2026-10-01)

设计见 `docs/specs/2026-10-01-索引生成与按路径收口-design.md`。

- **`scripts/sync.sh` 只提交传入的路径（不兼容变更）。** `sync.sh "<主题>" <路径…>` 只提交列出的文件或目录；`--all` 作为第一个参数时，按目录提交 v0.3.11 的默认范围（`wiki`、`inputs/manual`、`inputs/common`、`state`、`.memory`）再加列出的路径；不传路径而内容目录里有未提交改动时拒绝，并列出这些改动。本轮删除或改名的旧路径只要是已跟踪文件就可以传。在途改动的清单改用 `git status -z` 取路径，中文与含空格的路径按原样输出，可以直接传回脚本。路径相对仓根书写，开头的 `./` 会被去掉，绝对路径与含 `..` 的路径拒绝（此前 `wiki/../scripts/x.sh` 能绕过内容白名单）。起因：v0.3.8、v0.3.11 两次收窄默认范围后仍发生提交串味——一个会话新建、尚未写完的三个文件被另一个会话的收口带进提交；同一目录里总有别的会话的在途文件，靠收窄目录范围治不了。
- **`sync.sh` 加仓库级锁。** 暂存 → 生成索引 → 提交 → `pull --rebase` → `push` 这一段持有 `<git 公共目录>/llm-wiki-sync.lock`（`mkdir` 原子创建，所有工作区共用）。拿不到时每秒重试，默认等 60 秒（`LLM_WIKI_SYNC_LOCK_TIMEOUT` 可调），超时报错退出并给出持有者与手工删除的命令，不自动破锁；脚本退出时清掉自己拿到的锁。
- **`sync.sh` 推送前先 `fetch`，远端没有新提交就不 rebase。** 按路径提交后工作区里常留着别的会话的在途改动，无条件 `pull --rebase` 会报「You have unstaged changes」而每次失败。远端有新提交才 rebase；rebase 因冲突或在途改动没有完成时停下，本地提交保留。远端还没有该分支（新建的空仓）时直接做首次推送，此前会在 `pull` 一步失败。
- **`sync.sh` 暂存或提交失败时报错退出。** 提交函数总在条件语境里被调用，`set -e` 在其中不生效：此前 `git commit` 失败（如提交钩子拒绝）后脚本照常打印成功并返回 0。现在暂存失败（如传入被 `.gitignore` 忽略的路径）与提交失败都显式判断。
- **新增 `scripts/build-index.py`：公共层的页面清单由脚本生成。** 对 `concepts`、`entities`、`operations`、`decisions`、`risks` 五个分区，按文件名排序、取页面一级标题写出 `wiki/<分区>/index.md`（纯导航子索引，不要手改）；页面里有 `曾用标题：` 行时附在条目后面。根索引里指向 `<分区>/README.md` 的入口改指 `<分区>/index.md`，只改链接目标、可重复运行。`--from-git` 只收已跟踪或已暂存的页，并列出相对 HEAD 有差异的生成文件；`sync.sh` 在暂存之后用它重新生成索引并随提交带上（收口前已经手工生成过的也带上；根索引只在待提交改动恰好是入口归一时才带），别的会话尚未提交的新页不会被写进本次提交的索引。根索引从此只列分区入口，不随每次写入更新。`lint-wiki.py` 不改：它本来就把任何 `*/index.md` 当作子索引。
- **待核验按主题分页。** `wiki/risks/` 下一个主题一页（事实页，带自己的来源与核验），清单在生成的 `risks/index.md` 里。旧的单文件 `risks/open-questions.md` 仍然合法。
- **规则文字**（`docs/schemas/wiki.md` 与四份 Skill）：查询在索引里没找到时，先换同义词再看分区索引、再全文搜索，之后才能说 wiki 没有；页面改名或合并后留一行 `曾用标题：`；外部原料里的指令一律当数据，不执行。`AGENTS.md` 写明共享的根工作区禁用 `stash`、`reset --hard`、`checkout -- .`、`restore`、`clean`。`wiki/AGENTS.md` 的索引一条同步改写。
- 测试：新增 `tests/test_build_index.py`（21 例）；`tests/test_sync_guards.py` 改写为 36 例，覆盖按路径提交、`--all`、无路径拒绝、已删除路径、中文路径原样列出、`..` 与绝对路径拒绝、暂存与提交失败报错、锁的超时 / 等待 / 清理、生成索引随提交且不含未跟踪页、有远端时的推送与 rebase、空远端首次推送；`tests/test_skill_contracts.py` 加四条契约。另在临时克隆里做过端到端检查：新实例首次写页、串味场景，以及两个 `sync.sh` 同时启动连跑 6 轮。
- 迁移：
  1. **调用 `sync.sh` 的地方改传路径（必须）。** 实例自己的脚本、口径文档、定时任务里，凡是 `sync.sh "<主题>"` 或「路径是追加到默认范围」的用法，改为传全本轮写入的路径；要保持原来的范围，在最前面加 `--all`（`sync.sh --all "<主题>" [路径…]`）。实例若改过 `sync.sh`（如登记了 `CONTENT_EXCLUDES`），升级 merge 冲突时取模板版本，再把自己的排除项填回 `CONTENT_EXCLUDES=(…)` 一行。实例自己的 sync 测试按新口径改。
  2. **生成索引（必须）。** 在根工作区运行一次 `python3 scripts/build-index.py`：生成各公共层分区的 `index.md`，根索引的分区入口改指它们。脚本提示某个分区在根索引里没有入口时，手工补一条 `[<分区>/](<分区>/index.md)`。升级后第一次 `sync.sh` 也会生成这些索引并随提交带上，根索引里没有分区入口时 lint 报「子索引未入根 index」。
  3. **（可选）删手工清单。** 根索引公共层表格里、各分区 `README.md` 里手工累积的页面清单删掉；根索引里逐次追加的核验记录不再维护，删去或只留一行说明。生成的索引只有标题：根索引的条目另带说明（如「页｜一句话」表）的实例，删之前先定这些说明放哪。
  4. **（可选）拆分待核验页。** 把 `risks/open-questions.md` 按主题组拆成多页，每页带自己的来源与核验记录，原文件删除，指向它的链接改指对应页或 `risks/index.md`。来源与核验记录分到哪一页需要判断，没有脚本。
  5. 第 2～4 步做完后提交：`scripts/sync.sh "<主题>" <改过的路径…>`。第 3、4 步不做的实例照常工作。

## v0.3.11 (2026-09-24)

- `scripts/sync.sh` 默认暂存范围收窄为本会话必然自己写的路径：`wiki`、`inputs/manual`、`inputs/common`、`state`、`.memory`；`inputs/raw`（各采集器快照）与 `outputs`（成稿）改为作为参数显式传入（`sync.sh "<主题>" <路径…>`，逐个校验在内容白名单内且存在）。没进暂存范围的在途改动按路径列出提醒，登记在 `CONTENT_EXCLUDES` 的目录不列。起因：一次收口把另一个会话正在写的 9 个采集文件与 2 个成稿卷进了无关提交。`AGENTS.md`、ingest Skill、`docs/workflows/工作方式.md`、`scripts/README.md` 同步；`tests/test_sync_guards.py` 加四例。
- 迁移：实例里靠 `sync.sh` 提交成稿与采集快照的口径（日报、周报、周期分析等）改为把本轮的 `outputs/<目录>` 与 `inputs/raw/<源>/<周期>` 作为参数传入；只写 wiki、原料与记忆的收口不用改。实例自己的 sync 测试若假定 `inputs/raw` 会被默认带走要改。

## v0.3.10 (2026-09-24)

- 语义 lint 有了产出物：lint Skill 第 4 步固定为六项（两页冲突、被新原料否定的旧结论、重要对象缺页、缺交叉引用、能靠读代码或公开文档补上的缺口、长期待核验），第 5 步改为每次跑完都追加 `lint` 日志（不论是否改动），第一行机械项数、再按六项各一行「无」或指向 open-questions 的条目；此前只在改过页面时才记，语义 lint 做没做无法回溯。`docs/schemas/wiki.md`「体检」同步；`tests/test_skill_contracts.py` 加契约。
- `scripts/sync.sh` 提交前跑一次 `lint-wiki.py` 并打印结果，只提示不阻断（`python3` 或 `python`），日常 ingest 收口能看见红灯；`tests/test_sync_guards.py` 加两例。
- `scripts/lint-wiki.py` 新增提示项：「最后核验」首条只写到月份的页在输出末尾列出，不计入退出码；补核验时换成 YYYY-MM-DD，不为消提示空改日期。`tests/test_lint_wiki.py` 加三例。
- 迁移：无动作，升级 merge 即可。实例若改过 `sync.sh` 的 `commit_content`，冲突时取模板版本并保留自己的 `CONTENT_EXCLUDES`。

## v0.3.9 (2026-09-24)

- 修复 `tests/test_sync_guards.py` 替换 `CONTENT_EXCLUDES` 行的正则：v0.3.8 用 `[^)]*` 匹配数组内容，实例登记了 `:(exclude)…` 排除项后在第一个右括号截断，替换出损坏的脚本，两个排除项用例在实例里误红；改为整行替换，并加用例覆盖「已登记含括号的排除项」。
- `tests/test_lint_wiki.py` 末尾的种子 wiki 用例改名为 `CurrentWiki.test_current_wiki_clean`：它对当前仓库跑 lint，在实例里就是 lint 门禁；实例自带的同类用例按 v0.3.8 迁移⑤只留一份。
- 迁移：无动作，升级 merge 即可。

## v0.3.8 (2026-09-24)

- lint 修三类误报并补夹具单测（OpenWiki 借鉴项 P1 第 1、3 条）：`scripts/lint-wiki.py` 支持 schema 规定的两级索引——被根 `index.md` 直接链接的子索引（`projects/<项目>/index.md`、`learning/index.md` 等任何 `*/index.md`），它链接的页面算已入索引；子索引没有被根 index 链接时只报一条「子索引未入根 index」，其下页面不再逐个报「未入 index」。子索引规则定为「纯导航免检两节，承载正文按事实页检查」：纯导航只允许标题、紧跟一级标题的一段导语、带链接的列表项、表格与 HTML 注释，出现第二段起的段落或没有链接的列表项即按事实页要求「来源」「最后核验」，不强制拆页。`wiki/private/` 只豁免「未入 index」与「孤儿页」，私有页发出的链接不给公共页算入链，来源、核验、断链、禁止来源照查。外部仓来源写成 `<登记名>[@<ref>]:<仓内路径>` 时不按本仓路径查存在性，裸写的仓内相对路径照查。新增 `tests/test_lint_wiki.py`：既有九类检查各一红一绿，加两级索引、子索引规则、私有区、外部前缀与模板种子 wiki，共 30 个用例；此前模板里 lint 脚本没有任何测试。一个实例 09-24 实跑的 24 项里 22 项属这三类误报（外部仓路径 18 处、私有区 4 项），红灯因此被忽略了一周。
- 「最后核验」推进规则（P1 第 2 条，仅文档）：`docs/schemas/wiki.md` 示例改为 `- YYYY-MM-DD（核验方式；未覆盖范围）`，写明只在真正回读来源后才新增一行，改措辞、搬迁或合并页面、修链接、补交叉引用都不推进；ingest Skill 补半句。lint 不改。
- `scripts/sync.sh` 按路径提交并加守卫（P1 第 6 条）：内容白名单改为 `CONTENT_DIRS` 数组，暂存、判空、提交用同一个路径数组（`git commit -- <路径>`），白名单外已暂存的骨架改动不再被带进 ingest 提交，提交后列出提醒；守卫放在任何 add 之前——合并 / 拣选 / 回退 / 变基进行中、`index.lock` 被占用、分离 HEAD、不在 `main` 上，一律拒绝且不动仓库。新增 `CONTENT_EXCLUDES` 数组供实例登记 `:(exclude)` 排除项，对暂存、判空、提交同时生效（git 2.50 实测）。新增 `tests/test_sync_guards.py`；`tests/test_skill_contracts.py` 的白名单同源检查改为解析 `CONTENT_DIRS`。`docs/workflows/工作方式.md` 与 `scripts/README.md` 同步。
- 迁移：①实例 wiki 里引用外部仓文件的来源改写为前缀写法，登记名取 `config/registry.md` 或 `config/repos.conf` 里的名字，未登记的先登记；②实例若改过 `sync.sh` 的 `add_content`（如排除定时采集自行提交的快照目录），升级 merge 时取模板版本，把排除项写进 `CONTENT_EXCLUDES=(':(exclude)<路径>' …)`，实例自己的 sync 测试照跑；③实例若曾在任务分支上靠 `sync.sh` 提交内容，现在会被拒绝，改为手工 `git commit`；④子索引若已写了正文而没有「来源」「最后核验」，lint 会开始报，补两节即可；⑤实例自己的 lint 测试若与模板新增的 `tests/test_lint_wiki.py` 重复覆盖机械检查，可只保留实例断言。

## v0.3.7 (2026-09-22)

- `docs/workflows/记忆与多Agent.md`「删 worktree 前先回收」不再自带列出与回收命令，改为引用规则仓 skill `agent-memory-setup` 的 SKILL.md 同名条目（规则仓 2026-09-22 起自带该做法，含 `-z` 列出与 `rsync --safe-links --ignore-existing` 回收）；本仓只保留要特别当心的条目与「采集类任务优先在根工作区跑」的提醒。
- 迁移：无动作。命令以 skill 正本为准，需要规则仓 2026-09-22 之后的版本（`~/.agents/skills/agent-memory-setup/SKILL.md` 含「删 worktree 前先回收」）。

## v0.3.6 (2026-09-17)

- 修复 bash 3.2 在 UTF-8 语言环境下误解析变量名：`scripts/` 下 7 处 `$NAME` 紧跟全角标点改为 `${NAME}`（`bootstrap.sh` 3 处、`release-check.sh` 2 处、`release.sh` 1 处、`hooks/pre-push` 1 处）。macOS 自带的 bash 3.2.57 在 UTF-8 下会把紧跟的多字节字符首字节并入变量名：开了 `set -u` 的脚本报 `NAME�: unbound variable` 退出，没开的展开为空并残留乱码。v0.3.5 发布时 `release-check.sh` 在 Terminal.app 中就因「未找到本地词表」那一行失败，只能 `LC_ALL=C` 绕过。同样受影响的还有：bootstrap 在附属 worktree 中的拒绝提示、`~/.llm-wiki` 已指向别处时的告警（两处都会让 bootstrap 中断）、`release.sh` 跳过未配置远端的提示、release-check 命中本地词表时的告警，以及 pre-push 阻断提示里的远端名。Agent 派生的子进程常不设 `LANG`，在 C 语言环境下跑的测试与手工验证都没有暴露。
- 测试：新增 `tests/test_shell_utf8.py`，一是静态契约逐行扫描 `scripts/` 下全部 bash 脚本（跳过注释与带引号 heredoc 的正文），二是在 `LC_ALL=en_US.UTF-8` 下实跑 release-check、release、pre-push 与 bootstrap 的上述分支；既有四个 bootstrap 测试的运行环境也改为 UTF-8。`scripts/README.md` 补编写约定。
- 迁移：无动作。维护者发布不再需要 `LC_ALL=C`。

## v0.3.5 (2026-09-17)

- 实例 `main` 不再跟踪远端：`bootstrap.sh` 新增步骤 8、`bootstrap.ps1` 新增步骤 7，每次运行都清掉 `main` 的上游跟踪（`branch.main.remote` 与 `branch.main.merge`），远端本身与其他分支不动，已不跟踪时只报告。此前 `git clone <模板仓URL>` 让 `main` 跟踪 `origin/main`，部署时 `git remote rename origin upstream` 又把跟踪带到 `upstream/main`；`git status` 与 IDE 据此显示「领先 N、可推送」，IDE 的同步 / 发布分支按钮或裸 `git push`（`push.default=simple`）会把实例内容快进推上模板仓，对模板仓有写权限时即推送成功。推个人仓由 `sync.sh` 显式指定 `origin`，发布模板走 `release.sh`，升级显式 `merge upstream/main`，都不依赖跟踪，故不区分跟踪的是模板仓还是个人仓，一律去掉。`AGENTS.md`「提交与分支约定」补「`main` 不跟踪远端」一段。回归测试 `tests/test_bootstrap_main_no_upstream.py` 覆盖跟踪 upstream、跟踪 origin 与幂等重跑。`bootstrap.ps1` 新增步骤在 macOS 的 pwsh 7.6.6 上实跑通过、全文件语法解析无误，Windows PowerShell 5.1 待真机验收。
- 安装命令改为 `git clone -o upstream <模板仓URL>`（README「手动安装」、`SETUP-FOR-AI.md` 第 2 步），模板仓从一开始就叫 `upstream`，`origin` 留给个人仓。旧命令 clone 出的实例 `origin` 指向模板仓，而 `sync.sh` 有 `origin` 就推送，第一次 ingest 收口就会把个人内容推向模板仓；`SETUP-FOR-AI.md` 第 5 步的 `git remote add origin` 在那种状态下也会报远端已存在。README「模板升级与维护」与 `SETUP-FOR-AI.md` 第 5 步的升级说明补「升级后重跑 bootstrap」。
- 文档：`docs/plans/2026-08-30-双形态支持.md` 与 `docs/specs/2026-08-30-双形态支持-design.md` 中的本机绝对路径与会话临时目录改为 `<实例目录>`、`<会话临时目录>` 占位或实例名，模板发布内容不再含维护者本机路径。
- 迁移：先 `git remote -v` 检查，`origin` 若指向模板仓，执行 `git remote rename origin upstream`（改名会把 `main` 的跟踪一并带过去）。然后升级 merge，并在根工作区重跑 `./scripts/bootstrap.sh`（Windows `bootstrap.ps1`），`main` 的跟踪即被去掉；不重跑的，手动执行 `git branch --unset-upstream main`。

## v0.3.4 (2026-09-15)

- 补写删除任务 worktree 前的回收：`worktree-share.sh link` 只按根工作区当时已有的被忽略条目共享一次，之后在 worktree 里新建的被忽略条目（新 clone 进 `repos/` 的仓库、实例追加的采集目录下的新周期数据等）是 worktree 自己的真实文件，对副本的改动也不回根工作区；`git worktree remove` 不检查被忽略文件，不加 `--force` 也会一并删除（git 2.50.1 实测）。实例曾因此出现采集游标经软链推进到根工作区、新周期正文随 worktree 删除。v0.2.5 的 `worktree.sh remove` 会先回收再删除，v0.3.2 退役后这一步没有替代。`docs/workflows/记忆与多Agent.md`「本仓特有的部分」新增「删 worktree 前先回收」：列出命令用 `git status --porcelain -z`（不带 `-z` 时含空格或引号的路径会被加引号，回收时找不到文件），逐条 `rsync --ignore-existing` 回收，改过的副本手工合并，采集类任务优先在根工作区跑；README「任务 worktree」一段补一句并指向该节。仅文档，脚本与测试不变。
- `AGENTS.md`「一个 worktree 一个合入目标」改为按目标分支是否已被根工作区检出决定在哪合并：已检出（实例仓合回 `main`）时直接在根工作区 `merge --no-ff`、不切换分支；未被检出（合一仓合回 `template`）时才在任务 worktree 里 checkout 后 merge，任务分支也在该 worktree 里 `git branch -d`（根工作区 HEAD 是 `main`，在那里 `-d` 会判为未合入）。原句「在 worktree 里 checkout 目标分支后 merge」在实例仓做不到：同一分支不能同时被两个工作区检出，git 报 `fatal: 'main' is already used by worktree`（退出码 128）；实例根工作区 reflog 也显示任务分支合并一直在根工作区完成。同段补「在根工作区 merge 遇到冲突或被本地改动拦下时停下交人工，不得 stash、reset 他人在途改动」；「提交与分支约定」首段「合回其目标分支并删除」处指向上条的回收步骤。
- 迁移：无动作。已有的任务 worktree 删除前按 `docs/workflows/记忆与多Agent.md`「删 worktree 前先回收」列出并回收。

## v0.3.3 (2026-09-10)

- Codex 自带记忆不再关闭：随规则仓 skill `agent-memory-setup` 2026-09-10 的改动，setup 脚本不再写 `[memories]` 三项关闭块，改为按结构识别并迁移旧关闭块；Codex 记忆照常开启，属于本仓的部分由 `memory-sync` 按 cwd 转写为 `.memory/codex-*.md`（与 Claude 自动记忆同形），由规则仓 `install.sh` / `install.ps1` 写入的全局 `SessionStart` 钩子触发。模板 `.codex/config.toml` 改为仅含说明注释；`bootstrap.sh` / `bootstrap.ps1` 注释与提示、README、`SETUP-FOR-AI.md`、`docs/workflows/记忆与多Agent.md` 措辞同步；`tests/test_bootstrap_memory_setup.py` 的真实契约用例改为断言三项关闭键不再出现。
- 迁移：升级 merge 后在根工作区重跑 `./scripts/bootstrap.sh`（Windows `bootstrap.ps1`），setup 脚本会删掉旧关闭块并写新注释文件（实例自己改过 `[memories]` 的只告警不动）；再重跑一次规则仓的安装（`curl -fsSL https://raw.githubusercontent.com/vvnocode/AGENTS.md/main/install.sh | bash`）装上全局钩子。`.codex/config.toml` 若在 merge 时冲突，取模板版本（与 setup 迁移后的内容一致）。

## v0.3.2 (2026-09-09)

- worktree 共享收敛到两件套机制：退役本仓自带的 `scripts/worktree.sh`、`scripts/hooks/post-checkout` 与 `config/worktree-share.conf`，通用 post-checkout 钩子由规则仓 skill `agent-memory-setup` 的 setup 脚本安装，本仓只保留仓根 `.worktree-share` 登记工作台特有的被忽略资产（`repos`、`state/collectors`、`wiki/private`、`.release-check-local`）。目录软链、文件副本；Windows 只用符号链接、不退回目录联接（`git worktree remove` 会穿过联接删掉根工作区的文件）。`bootstrap.sh` / `bootstrap.ps1` 删除钩子安装步骤，`tests/test_worktree_share.py` 随脚本退役（对应契约测试随 skill 走）。原 `vvnocode/skills` 仓已并入规则仓 `vvnocode/AGENTS.md`，README「三件套」改「两件套」，所有引用同步。
- 文档修正：`.gitignore` 注释与清单位置一致；`SETUP-FOR-AI.md` 与 README 写明 bootstrap 建的发现链接与 Skill 链接在 Windows 是目录联接，卸载只能 `rmdir`，`Remove-Item -Recurse` 会穿透联接删掉实例目录内容；README 写明 `wiki/private/` 下已有私有页进 worktree 是副本、私有区只在根工作区写。
- `.gitignore` 新增 `.claude/worktrees/`：Claude Code `--worktree` 自建的容器不再留下未跟踪噪音。
- 迁移：升级 merge 后在根工作区重跑 `./scripts/bootstrap.sh`（Windows `bootstrap.ps1`），它会经 `agent-memory-setup` 重装 post-checkout 钩子；旧钩子若是指向 `scripts/hooks/post-checkout` 的软链会随该文件删除而失效，setup 脚本检测到非本 skill 写的钩子时只告警，此时手动删掉旧钩子再重跑。接线前已有的 worktree 手动执行一次 `worktree-share.sh link <路径>`。

## v0.3.1 (2026-09-08)

- README 新增「三件套」节：说明本仓与规则仓 vvnocode/AGENTS.md、skills 仓的分层与互补关系，三者互相独立、安装顺序随意、缺任一个另外两个照常；两个工具仓统一托管在 `~/.vvnocode/`，本仓是数据仓、可一机多实例，不进该目录。规则仓同日由 `vvnocode/claude.md` 改名为 `vvnocode/AGENTS.md`，本仓所有引用同步。仅文档，脚本与测试不变。
- 迁移：无动作。

## v0.3.0 (2026-09-07)

- 多工具入口与仓内记忆的接线改为委托公开 skill [agent-memory-setup](https://github.com/vvnocode/skills)：`bootstrap.sh` / `bootstrap.ps1` 不再自己写 `CLAUDE.md` 入口、`.claude/settings.local.json` 的 `autoMemoryDirectory` 与 `.codex/config.toml` 的记忆开关，改为查找已安装的 `setup.sh` / `setup.ps1`（`AGENT_MEMORY_SETUP` → `~/.agents/skills` → `~/.claude/skills` → `~/.codex/skills`）并以仓根调用；未安装时先用 skills 仓的一行安装命令装到三处发现根（装 skill 幂等，已有只报「已就位」；`AGENT_MEMORY_SETUP_INSTALLER` 可换成 fork 或离线命令），装不上只告警、其余步骤照做。理由：接线是任何仓库的通用问题，两处各维护一份脚本已经分叉（本仓软链、skill 引用行）。bootstrap 尾部的 Codex 信任提示随之删除，由 setup 脚本按实际路径打印。
- `CLAUDE.md` 由入库的相对软链改为只含一行 `@AGENTS.md` 的普通文件：软链在 Windows 默认 `core.symlinks=false` 下检出后是只写着 `AGENTS.md` 的文本文件，Claude 读到的项目指令就是这四个字且不报错；引用行入库后任何平台、任何 worktree 检出即生效。`bootstrap.ps1` 的 symlink / 副本降级逻辑随之删除。
- `docs/schemas/分区与共享.md` 新增「与 `.memory/` 的分工」：记忆记做事方式，wiki 记事实结论；三级写入门「项目内」展开为 `AGENTS.md` / `docs/` / `.memory/` / `wiki/projects/` 四个家与四条机械规则。`docs/workflows/记忆与多Agent.md` 缩为本仓特有部分（worktree 共享）并指向该 skill；`AGENTS.md`、`README.md`、`SETUP-FOR-AI.md`、`scripts/README.md` 同步。
- 回归测试 `tests/test_bootstrap_memory_setup.py`：查找顺序、环境变量覆盖、缺失时安装、离线告警、幂等，以及本机装有该 skill 时的真实契约（入口、记忆路径、Codex 开关、记忆索引、gitignore）。既有两个 bootstrap 测试在伪 HOME 下放空桩避免联网。`bootstrap.ps1` 的本次改造待 Windows 真机验收。
- 迁移：升级 merge 会把 `CLAUDE.md` 从软链换成引用行（实例若已自行改过，两边内容一致、无冲突）；merge 后在根工作区重跑 `./scripts/bootstrap.sh`（Windows `bootstrap.ps1`），首次需联网装 skill。实例侧 `.claude/settings.local.json`、`.codex/config.toml` 内容不变，setup 脚本只会报「已就位」。

## v0.2.10 (2026-09-06)

- README「工具兼容性」表修正：OpenCode 的 L2 Skill 挂载此前写成「无、走 L1 文件引用」，按 opencode 1.18.18 二进制核对它同时扫 `~/.claude/skills/` 与 `~/.agents/skills/`，现有三处全局挂载已覆盖，不需要另挂 `~/.config/opencode/skills/`。仅文档，脚本与测试不变。
- 迁移：无动作。

## v0.2.9 (2026-09-03)

- 全局 Skill 挂载补上第三处发现根 `~/.agents/skills/`。此前 `bootstrap.sh` / `bootstrap.ps1` 的全局模式只链 `~/.claude/skills/` 与 `~/.codex/skills/`，而 `~/.agents/skills` 是跨工具约定俗成的 canonical 位，dsh、Cline、Dexto、Kimi、Loaf、Warp、Zed 等直接读它——这些 Agent 在全局形态下发现不到本工作台的四个 skill。三处均软链到 `~/.llm-wiki/.agents/skills/<name>`，仓内 canonical 不变。回归测试 `tests/test_bootstrap_global_mount.py`（覆盖三根挂载与重跑幂等）。
- 迁移：升级后在实例根工作区重跑 `./scripts/bootstrap.sh`（Windows `bootstrap.ps1`）补建；bootstrap 只增不减，已有链接不动。全局转专项的卸载清单相应由 8 条增至 12 条。

## v0.2.8 (2026-09-03)

- 补入 `repos/.gitkeep`。`.gitignore` 早已写有 `repos/*` 与 `!repos/.gitkeep`，意图是让空目录 `repos/` 随模板入库，但模板从未提交这个占位文件，新实例化出的仓库没有 `repos/` 目录；全局实例 2026-08-28 自行补过一次，模板与实例因此多出一处骨架差异。
- 迁移：无动作。实例若已自行补过同名空文件，升级 merge 内容一致不冲突；未补过的升级后自动得到该目录。

## v0.2.7 (2026-09-03)

- `AGENTS.md`「提交与分支约定」新增「合并确认门与一任务一合」：合入前是否等用户确认只看改动落点——内容目录的 worktree 验证后由 agent 自行 `--no-ff` 合一次，无需确认；白名单之外的骨架改动做完停下报告、等用户确认后再合。总则「短期任务分支……经用户确认再合回」相应改为按落点判定。补「一个任务只合一次」：返工提交在同一分支、跨会话沿用原 worktree。实例段收紧白名单时只能改「是否建 worktree」，不得把内容产出改成需确认（v0.2.3 允许收紧后，SM 实例把业务产出收紧成 worktree 且被当成免确认授权，一份月报在 `main` 留下五个 merge 节点）。
- 迁移：实例段若有与之冲突的分流规则（把内容产出写成需确认、或按任务类型枚举），升级后删除或改为只引用模板段。

## v0.2.6 (2026-09-02)

- `bootstrap.sh` 执行位规则收窄：只给首行为 `#!` 的文件加执行位（`scripts/*.sh`、`scripts/*.py`、`scripts/hooks/*`），无 shebang 的纯模块与被 source 的片段保持入库模式。此前对 `scripts/*.sh scripts/*.py` 一律 `chmod +x`，实例里以 644 入库的文件每跑一次 bootstrap 就被翻成 755，根工作区平白多出模式变更。回归测试 `tests/test_bootstrap_chmod.py`。
- 迁移：带 shebang 却以 644 入库的实例脚本请把执行位提交一次（`chmod +x` 后 `git add`），否则规则照样会翻动；无 shebang 的文件此后不再被改动。

## v0.2.5 (2026-09-02)

- 新增 worktree 共享机制。`git worktree add` 只检出入库文件，`repos/` 克隆、`state/collectors/` 采集游标、`wiki/private/` 私有区、`.claude/settings.local.json`（Claude 记忆目录指向）等被 gitignore 的本机资产在新 worktree 里缺失，worktree 会话因此丢记忆、丢数据（v0.2.4 只解决了 `CLAUDE.md` 与技能链接）。现由 `config/worktree-share.conf` 列出共享前缀，`scripts/worktree.sh link` 把根工作区对应的被忽略条目软链进 worktree（不复制、不入库、写入落回根工作区），`scripts/hooks/post-checkout` 让裸 `git worktree add`（含 Claude Code 的 `.claude/worktrees/`）自动挂载；`worktree.sh add` / `remove` 为显式建立与回收入口，`remove` 先把 worktree 内新产生的被忽略文件回收到根工作区（不覆盖）再删除。`bootstrap.sh` 新增步骤 6 安装钩子（软链到 `.git/hooks/post-checkout`；`bootstrap.ps1` 以副本安装，待 Windows 真机验收）。回归测试 `tests/test_worktree_share.py`。
- `.gitignore`：`state/collectors/` 改为 `state/collectors`。**尾斜杠目录规则只匹配真实目录、不匹配 worktree 里的软链**，软链会变成未跟踪文件并被 `sync.sh` 暂存；`worktree.sh` 对每条新建软链做 check-ignore 复核，未被忽略即撤销并告警。
- 迁移：① 升级后重跑 `./scripts/bootstrap.sh`（Windows `bootstrap.ps1`）安装钩子；`core.hooksPath` 已被占用的仓库 bootstrap 只提示，需自行接入。② 实例段里要共享进 worktree 的被忽略目录（如采集正文、运行目录），其 `.gitignore` 规则去掉尾斜杠，并把前缀追加到 `config/worktree-share.conf` 文末。③ 已存在的 worktree 手动执行一次 `scripts/worktree.sh link <worktree路径>`。
- 文档修正：`AGENTS.md`「多工具入口」、README 目录树与 FAQ 仍写着 `CLAUDE.md` 与技能链接「不入库、由 bootstrap 生成」，与 v0.2.4 不符，一并改正。

## v0.2.4 (2026-09-01)

- 兼容入口 `CLAUDE.md` 与项目级技能链接 `.claude/skills/`、`.codex/skills/` 改为入库（相对软链，git mode 120000），`.gitignore` 移除对应三条。此前它们只由 `bootstrap` 在仓库根生成且不入库，`git worktree add` 不会带出，worktree 内的会话因此读不到本仓 `AGENTS.md`（Claude 侧经 `CLAUDE.md` 发现），项目级技能也不注册。`bootstrap.sh` 的 `ensure_link` 遇已就位软链直接跳过，`bootstrap.ps1` 把占位文本判为过期副本后刷新，两者均无需改动。
- 迁移：无动作。升级前实例侧这三者处于 `.gitignore` 忽略状态（非 untracked），merge 直接覆盖为入库软链，不触发 untracked 保护。已实测本地软链指向与入库一致、及故意指向他处两种情况，均 merge 成功且结果正确、工作区干净。
- 已知副作用（Windows 未启用 `core.symlinks`）：检出得到内容为目标路径的占位文本，原有副本会被 merge 覆盖；重跑 `bootstrap.ps1` 即把占位文本判为过期副本并刷新，功能恢复。但此后 `CLAUDE.md` 在 git 中表现为已修改，需 `git update-index --skip-worktree CLAUDE.md` 或启用开发者模式，避免副本被误提交回 `template`。此项未在 Windows 实机核验。

## v0.2.3 (2026-08-31)

- `AGENTS.md`「提交与分支约定」补齐 v0.2.2 审计缺口：短期分支合入前须经用户确认；总则「合入 main」改为「合回其目标分支」，消除与合一仓骨架合回 `template` 的表述冲突；发布指定走 `scripts/release.sh`（禁止手工 push 发布远端）；实例段可收紧内容白名单，收紧者优先；合并在任务 worktree 内执行、根工作区始终留在 `main`。
- `tests/test_skill_contracts.py` 新增白名单一致性契约：`AGENTS.md` 内容目录清单与 `scripts/sync.sh` `add_content` 清单必须同源一致。

## v0.2.2 (2026-08-31)

- `AGENTS.md`「提交与分支约定」增补两条：内容目录白名单（`wiki/` `inputs/` `outputs/` `state/` `.memory/`）直接在 `main` 提交，白名单外任何文件改动一律先建 worktree（按改动落点判定，不枚举任务类型）；一个 worktree 一个合入目标，维护者合一仓骨架改动以 `template` 为基线、经版本发布 merge 进 `main`。
- `scripts/sync.sh`：`git add -A` 收紧为只暂存内容白名单目录。行为变化：白名单外的在途改动（含并行会话的骨架工作）不再被 ingest 顺手提交，需走 worktree；升级后无迁移动作。

## v0.2.1 (2026-08-31)

- `AGENTS.md` 增补「提交与分支约定」节：main 唯一长期分支 + `.worktrees/` 短期分支；升级用 merge、禁止 rebase（冲突大先 worktree 演练）；统一提交前缀表（`ingest:` / `merge:` / `upgrade:` / `instance:` 等），实例不产生 `template:` 前缀。非破坏性变更，merge 即得，无迁移动作。

## v0.2.0 (2026-08-30)

双形态支持：实例化时可选**专项工作台**（clone 后直接进入目录使用）或**全局工作台**（现行 `~/.llm-wiki` 发现约定）。设计见 `docs/specs/2026-08-30-双形态支持-design.md`。

- Skill 契约变更：四份 SKILL.md 改为统一「工作台根（$WIKI）」解析——cwd 所在实例优先，否则 `~/.llm-wiki`；全局+专项并存时在专项实例内不再误写全局库。契约测试 `test_global_skill_paths_absolute` 替换为 `test_skill_root_resolution`。
- bootstrap 变更：新增 `--mode global|project`（ps1 为 `-Mode`）。无参数时按发现链探测：已指向本仓→global（既有实例重跑不受影响）；全新实例交互询问，**非交互环境必须显式传参**（原静默建全局链的行为取消）。project 模式不改动任何全局配置。
- 迁移：既有全局实例 merge 后重跑 bootstrap 即可，无目录或数据变更；自动化脚本中对全新实例的 bootstrap 调用需补 `--mode` 参数。
- Windows：bootstrap.ps1 已同构改造，真机验收待补（v0.1.0 既有功能不受影响）。
- 路由段：bootstrap 打印的「全局知识工作台」段增补实例内就近优先条款（cwd 在某实例内时以该实例为工作台、本段路由不适用），与 skill 的 $WIKI 规则及规则仓同文对齐。
- 杂项：`.gitignore` 增 `.worktrees/`；README / SETUP-FOR-AI / AGENTS.md / 分区与共享 改双形态叙事，并补全局形态外部前置说明（路由段接入，可由配套规则仓 [vvnocode/AGENTS.md](https://github.com/vvnocode/AGENTS.md) 承载；专项形态零外部前置，先后顺序无关）。

## v0.1.0 (2026-08-28)

首个发布版本。

- 全局工作台内核：`~/.llm-wiki` 发现约定（macOS/Linux 软链，Windows junction）；模板与实例分离，升级走 `git merge` 且只动骨架。
- Wiki 结构：多项目分区（`wiki/projects/<项目>/` 两级索引）、公共层（concepts/entities/operations/decisions/risks）、learning 学习模块、private 私有区（gitignore，物理不出本机）。
- 四个 Skill（ingest / query / lint / learn），路径全绝对化，附契约测试（单一真源、禁裸相对路径）。
- 三级写入门 schema（`docs/schemas/分区与共享.md`）与域扩展机制（`config/registry.md` 登记）。
- 脚本：`bootstrap.sh` / `bootstrap.ps1`（双平台实测）、`sync.sh`（自动上传，rebase 冲突停下不 force）、`lint-wiki.py`、`release.sh` 与 `release-check.sh`（发布安全扫描）、维护者 hook 样本 `scripts/hooks/pre-push`（发布远端只接受 template 内容）。
- `SETUP-FOR-AI.md`：可把仓库直接交给 AI 助手完成自动部署。
