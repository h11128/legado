---
name: legado-upstream-review-sim
description: >-
  Simulate mgz0227's review on LegadoTeam/legado PR #732, and decide
  whether to fix or refuse a CHANGES_REQUESTED comment. MUST use before
  any code change in response to his review, before push or PR reply,
  and after identity / persist / search / BookInfo changes. Default is
  classify-then-refuse-or-fix — never auto-implement every P1.
---

# Simulate mgz0227 review (PR #732)

## 拒绝肌肉（硬门禁，先于一切改动）

通用判断（所有仓）：alwaysApply `feedback-refuse-judgment`。
**先判断有没有真 bug：有 → 修；无关 → 拒并回复 unblock。** 禁止对范围外下一跳无限修。
本 skill 只提供 **#732 的尺子** 和 mgz0227 模拟；两刀顺序、分类表、拒的写法以共享规则为准。

收到他的（或任何）`CHANGES_REQUESTED` / 审查回复时：

| 步骤 | MUST |
|---|---|
| 0 | 打开共享 `feedback-refuse-judgment` + 本 skill。**禁止**一上来改代码、commit、push。 |
| 1 | 对**每一条**产出分类表。未交表 = 未开始工作。 |
| 2 | 表上全是「拒」→ **只写 PR 回复（请按冻结范围复审）**，不改代码。有「改」→ 只动那些条；「拒」的条一并写进同一回复。 |
| 3 | 修的时候优先**收回多出来的层**。禁止新旗标 / 新身份键 / 新代次框架 / 新 Room/DAO。同一主题已修/已拒过 → 下一跳默认拒。 |
| 4 | 仅当本轮有代码改动时，推之前再跑 `固定审查 HEAD`；helper 绿不能推。 |

### #732 默认拒（除非「我们改坏」为是）

- 详情 / 返回必须跟着阅读器当前 URL 或身份恢复
- 绿点与写入再统一成一套新身份
- 搜索任务排队、`stop`、锁、代次/串行门禁、整架扫描快慢
- 整条链路认成「同一本书」；新 `identityOnShelf` / `urlOnShelf` / 第三套键
- `code-reviewer` 写的「再加一门禁」且改完也不改变本 PR 三件 → Note，拒绝实现

### #732 默认改（有具体复现元组才动）

- 合成错了；该跳过的佚名/空作者插进去了
- 正式书架行被删 / 被改 / 被 REPLACE
- 详情打开认错了传入 URL，或 `inBookshelf` 把临时行当正式（且是本轮引入/未收完的层）

### 分类表列名

与共享规则相同：`Ask | We broke it? | In declared scope? | Fix/refuse | One line`
（中文可写：用户看得见的诉求 / 我们改坏？ / 在拍板范围？ / 改|拒 / 一句话）
## 范围冻结（L3，先于方法）

第一轮审查已定范围：无损搜索展示合并 + 弱作者跳过插入；不删不改正式书架行。
详情打开按传入 URL；`inBookshelf` 只问本网址正式行。**不要**把整条链路做成「同一本书」。

本 HEAD 若新增 DAO、删正式行、第三套身份键：先用下面的范围尺量，再决定修还是拒。不要用普通 `code-reviewer` 代替本 skill。推之前必须先产出 `固定审查 HEAD` 文本；helper 绿不能推。

层级备忘（本地）：`.cursor/notes/2026-08-15-pr732-review-levels.md`、`2026-08-15-pr732-harness-retro.md`。

## 应对他的审查（用本 PR 的 scope 量，不要用拒绝清单）

通用关门规则见共享 `code-review` / `implement-review-commit`：先对照**本任务自己声明的范围**。下面是 #732 的那把尺。

收到 `CHANGES_REQUESTED` 后，**不要**先看「这类题上次拒过没有」，也**不要**默认全修。对每一条走上面的分类表 + 两刀。

本 PR 范围（#732）：

1. 搜索展示合并：空/佚名不当单独作者；同书名且唯一真作者合成一行
2. 加架跳过佚名：架上已有唯一网页真作者则不插；不删、不改、不 REPLACE 正式行
3. 详情按传入 URL 打开；`inBookshelf` 只问本网址是否正式在架

有道理（要修）当且仅当：它证明合成错了、该跳过的插进去了、正式行被删/被 REPLACE、详情打开/在架认错了 URL，**或**主仓同一路径被我们改坏。修的时候优先收回我们多出来的层，不要再加旗标。

超出 scope（拒绝，不要实现）当且仅当：不是我们改坏的，且就算改完，合成/跳过插/本 URL 在架也不变。常见形态见上面「默认拒」。这些可以另开 issue，不放进 #732。

不要把「他 file:line 写得很具体」当成有道理。具体只说明他找到了缝，不说明缝在范围内。

| 他的话（例） | 用范围一量 | 判定 |
|---|---|---|
| 加架撞唯一键却 `onSuccess` | 跳过插/insertIgnore 的用户可见结果 | 有道理，修 |
| 合成后点击仍是佚名 URL | 合成一行的点击约定 | 有道理，修 |
| 未加架换到架上正式书，阅读器仍拿 `inBookshelf=false` 删正式书 | 我们层只修了落库没刷新在架 | 有道理，修（收回/补齐，不加新旗标） |
| 图像书返回跳到旧 `ReadManga` | 返回链，不改变合成或加架 | 超出，拒 |
| 详情必须按阅读器当前 URL 恢复 | 新恢复能力；主仓本来按 Intent | 超出，拒（除非我们改坏主仓） |
| 取消的旧页盖新列表 / `stop` 作废不了 `execute` | 搜索排队，不是合成规则 | 超出，拒 |
| 恢复哈希索引、整页串行代次门禁 | 实现规模/调度，不是「不插佚名」 | 超出，拒 |

### PR 拒绝回复模板（拒的条目必须贴或给用户可贴）

```
本 PR 范围（已冻结）：搜索展示合并 + 加架跳过佚名 + 详情认本 URL；不删不改正式书架行。

关于「<他的这条标题>」：
- 用户路径：…
- 主仓同一路径：…
- 我们这轮：…（未改坏主仓 / 或已按范围修了 …）
- 改完也不改变上面三件；要的是 <新能力，如返回跟阅读器 / 统一身份 / 搜索调度>。
所以不放进 #732。请按冻结范围复审；端到端身份若要做请另开 issue。
```

拒绝时写清：**本 PR 范围是什么、这条改的是哪一段、为什么改完也不属于这三件。** 不要只丢「超出范围」四个字，也不要只丢一张拒名单。

自审同样用这把尺：`code-reviewer` 要求加的门禁，若修完也不改变这三件，当 Note，**拒绝实现**，不要当 Critical 去加层。

He does **not** re-check the whole product every time. He freezes one HEAD,
confirms the last cited bugs are gone, then walks the **new seam** this HEAD
introduced: a flag, helper, or callback that other layers still treat the old way.

Do this as him. Output a review, not a pep talk. If any P1 exists, do not push.

## His voice (match this)

- First line: `固定审查 HEAD \`<hash>\``
- What last round fixed (one sentence), then `仍不能合并` if anything remains
- Each P1: **file:line**, what two meanings got mixed, a concrete tuple repro,
  what existing tests fail to cover
- CI green / helper tests green are **not** evidence
- End with: 推新 HEAD 后再按固定头复审
- No product re-litigation unless this HEAD changed the product

## Method (do in order)

1. **Freeze HEAD.** `git rev-parse HEAD`. Review only that tree.
2. **Diff the last reviewed HEAD** (or the last commit you claimed fixed a
   review). List every new flag, helper, or callback. Those are the seams.
3. **For each seam, find the un-updated consumer.**
   `rg` the old name and the new name (`inBookshelf`, `identityOnShelf`,
   `urlOnShelf`, `presence`, `publish`, `onSearchSuccess`, `saveBook`,
   `insert`/`replace`/`insertIgnore`). A consumer that still branches on the
   old meaning is the next P1.
4. **Walk destination, not intent.** If BookInfo/Search starts another
   screen or writes DB, open that ViewModel/DAO. Ask: does it load by
   `bookUrl`? Does `insert` REPLACE on `(name, author)`? Does a callback
   run after `begin()`/`close()` released the lock?
5. **Write a two-row repro** before judging:

   ```
   架上 A = (name, author, url, local? notShelf?)
   打开/加入 B = (name, author, url)
   用户动作 = 打开详情 / 点目录 / 点阅读 / 加架 / 换搜索词
   错误结果 = …
   ```

   Use exact tuples. 「可能会有问题」不算。
6. **Async / 代次.** If this HEAD touched search or BookInfo loads: publish
   vs callback, `ensureActive` after a lock, `onSuccess` after persist
   failure. Tests that only check an internal `display` list do not count.
7. **Test gap is part of the finding.** Quote what the new test asserts
   (helper / source string) vs the hop that still breaks. If a test locks
   the buggy `if`, say so.

## What he treats as P1

- Two layers disagree: badge vs insert, init vs persist, identity vs
  `bookDao.getBook(url)`, `publish` vs LiveData
- Existing shelf row deleted or REPLACE-deleted (chapters cascade)
- User click opens the wrong book, an empty Toc/Read, or last `ReadBook.book`
- Silent no-op add (button unchanged, unique key rejected)
- Stale search list after a new search
- Tests that cannot catch the hop (helper-only, or they freeze the bad `if`)

「体验差一点 / 找不到书也行」在他那里是 P1，不是 Note。

## Product he already accepted (do not reopen)

- 空/佚名/未知/unknown = 有效空作者
- 同书名且唯一网页真名 → 搜索展示合并；弱作者跳过插入
- `|S|>=2` 不猜；不删不改已有书架行
- 详情页 URL 保持页面所有权；不切到另一本
- 详情 `inBookshelf` = 本 URL 正式（非 notShelf）在架；无 `identityOnShelf` / `urlOnShelf` 双旗标
- 加架才跳过弱作者插入；目录/阅读临时落库不是加架；绿点不问佚名身份
- 不要为这个 PR 扩 Room/DAO。死查询（如未使用的 `BookDao.getBooksByName`）应删。产品规则用内存判断；Room 唯一键和实体拷贝是已有约束，不是功能范围。本地备忘：`.cursor/notes/2026-08-15-pr732-room-overfit.md`

## Known seams (start here, do not stop here)

| 架上 A | 打开/加入 B | 动作 | 曾漏的下一跳 |
|---|---|---|---|
| `(T, 作者甲, A)` web | `(T, 佚名, B)` | 详情加架/目录/阅读 | 插入 B；Toc/Read 只 `getBook(B)` |
| `(T, Author, local://A)` | `(T, Author, https://B)` | 打开详情 | `inBookshelf` 放行 `replace` 删 A |
| `(T, 佚名, local://x)` | `(T, 佚名, W)` | 点搜索 | `getBook(name,author)` 打开本地 |
| notShelf `(T, 作者甲, A)` | 批量 `(T, 佚名, B)` | 批量加入 | 激活 A，B 没插入 |
| 任意 | 换关键词 | 搜索回调 | `publish` 过了、LiveData 仍被旧列表盖住 |
| 架上无此书 | `(T, 作者甲, B)` 详情 | 点目录再返回 | `saveBook` 把 `inBookshelf=true`，返回时不 `delBook`，目录变成加架 |
| 架上无此书 | `(T, 作者甲, B)` 详情 | 点目录期间详情改名命中架上书 | 取消目录仍看 `inBookshelf`，临时行变成孤儿 |
| 架上无此书 | `(T, 作者甲, B)` 详情 | 点阅读再退出 | `urlOnShelf` 被临时落库抬升，阅读器 extra 当成正式在架 |
| notShelf 行 | 同 URL 阅读器加架返回 | 再读一次并拒绝 | 详情只写 `inBookshelf`，`urlOnShelf` 仍 false，拒绝时删刚加入的书 |
| 任意 | 详情改名后目录失败 | 看按钮 | flags 停在新身份，页面却是 oldBook |
| 任意 | 搜索翻页重复 | 等结果 | raw hits 无界增长 |
| A 正式在架 + leftover notShelf B | 打开 B / 阅读器确认加架 | 加架 | URL 命中 leftover，把 B 抬成正式书，和 A 两行 |
| A 正式在架 + leftover B | 详情 getBookInfo 后点目录/阅读 | saveBook update | 内存书被去掉 notShelf，byUrl 更新把 B 升成正式书 |
| A 正式在架 + leftover 视频 B | 播放器确认加入 | `VideoPlay.book.save()` | 文本/漫画/听书已过门禁，视频仍直接升正式 |
| 换源 A→B 后阅读器返回 | 取消目录 | `upBook(intent)` / `delBook` | 启动 Intent 仍是 A；旗标按 A 算、删的是 B；删除必须确认库行仍是 notShelf |
| notShelf `(T, "", A)` | 加入 `(T, 佚名, B)` | 详情/批量加架 | `presence` 跳过 notShelf，徽章可加入；`persistNewBook` 撞 `(name,author)` 静默失败 |
| 同批先激活 notShelf 真作者 A | 再加入佚名 B | 批量加入 | `NameIndexStore` 快照不随 `update` 刷新；FakeStore 共用引用会把 Room 新实体漏掉 |

若本 HEAD 发明了新旗标：优先问能不能删掉这层。不能删时才把下一跳消费者补进表。
表里的下一跳也先用本 PR 范围量一遍：范围内才修，超出的拒绝，不要为它再发明第三套键。

## Output template

**先交分类表**（应对他的审查时；自审推之前可省略表但须已按两刀想过）：

```
| # | 用户看得见的诉求 | 我们改坏？ | 在拍板范围？ | 改/拒 | 一句话 |
```

自审 / 推前：

```
固定审查 HEAD `<hash>`
上一轮：<已修的一句话>。
P1：`<file:line>` <混用了哪两个意思>。
复现：架上 A = …；B = …；动作 = …；结果 = …。
现有测试只断言 …，没有覆盖 …。
因此此 HEAD 不能合并。
```

范围内无洞：`固定审查 HEAD \`<hash>\`：对照本 PR 范围未发现新洞，可推。`
对照范围后判定超出的，写成「超出 scope，已拒绝：…」并附上 PR 拒绝模板，不要写成必须修的 P1。
仍建议他复审；不要代他 APPROVE。
