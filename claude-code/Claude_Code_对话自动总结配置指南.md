# Claude Code 对话自动总结配置指南

> **怎么用**：把这份文档整份交给 Claude Code，说「按这个装」。它会先问你想把总结存哪个文件夹，然后自动装好并验证。
>
> 装完之后，每次上下文压缩或退出会话时，都会自动生成一份对话摘要。
>
> **适用环境**：Windows / macOS / Linux 上的 Claude Code，Node.js ≥ 18。

---

## 0. 执行者须知

**你（Claude）正在读一份待执行的安装文档。请按顺序执行，不要跳步。**

三条硬性要求：

1. **第一步必须问用户目录，问完再动手。** 不要自己猜、不要用默认值直接装。用 `AskUserQuestion`；如果没有这个工具，就用文字提问，然后**停下等用户回答**。
2. **绝对不要整体覆盖 `settings.json`。** 那个文件里可能有用户的模型配置、环境变量、权限白名单，覆盖会造成严重损失。必须读出来 → 备份 → 合并 → 写回。
3. **装完必须实测一次，并把结果如实报告。** 没跑通就说没跑通，不要只说「已配置完成」。

---

## 1. 第一步：询问保存目录

用 `AskUserQuestion`，问题大意：

> 对话总结的 Markdown 文件想保存在哪个文件夹？

选项按平台给：

| 选项 | 说明 |
|---|---|
| `~/Claude_Dialogue_Summary`（推荐） | 放在用户主目录下，所有项目共用一个总结库 |
| `<当前项目>/.claude-summaries` | 每个项目单独一个库，跟随项目走 |
| 其他 | 用户自己填绝对路径 |

用户选完后，把路径规范化成**绝对路径**并展开 `~`。如果目录不存在，创建它。

拿到路径后，**把它记为 `OUTPUT_DIR`**，后面所有步骤都用到它。

### 必须确认的额外信息

顺便检查这两项，缺哪个问哪个：

- **`node` 是否可用**（脚本是 Node.js 写的）：执行 `node -v`，要求 **≥ 18**
- **`claude` 可执行文件在哪**：见第 2 步

---

## 2. 环境预检

依次执行，任何一项不满足就停下来告诉用户：

```bash
node -v                  # 需要 ≥ 18
where claude             # Windows；macOS/Linux 用 which claude
```

找 `claude` 时按这个顺序试，记住找到了哪个：

1. `~/.local/bin/claude.exe`（Windows 原生安装）
2. `~/.local/bin/claude`（macOS/Linux 原生安装）
3. `~/AppData/Roaming/npm/claude.cmd`（Windows npm 安装）
4. `/usr/local/bin/claude`、`/opt/homebrew/bin/claude`
5. 系统 `PATH` 里的 `claude`

**一个都找不到就先停下**：让用户先装好 Claude Code CLI，否则脚本无法调用模型。

---

## 3. 写文件

一共四个文件，都是新建或合并，不会覆盖用户已有内容（`settings.json` 除外，见下）。

### 3.1 `~/.claude/hooks/summarize.js`

把本文档**附录 A** 的代码原样写入。**不需要改任何内容** —— 目录配置走独立文件，脚本本身不含机器相关路径。

如果附录 A 的版本和用户已有的同名文件冲突（重复安装），先备份：
`summarize.js.bak-<时间戳>`。

### 3.2 `~/.claude/hooks/summary-config.json`

这是**唯一需要按用户情况写**的文件：

```json
{
  "outputDir": "<第 1 步拿到的绝对路径，反斜杠写成 \\\\>",
  "model": "haiku",
  "claudePath": "<可选：第 2 步找到的 claude 路径>",
  "deleteWithTranscript": true
}
```

Windows 示例（路径里的 `\` 在 JSON 里必须转义成 `\\`）：

```json
{
  "outputDir": "D:\\<你的目录>\\Claude_Dialogue_Summary",
  "model": "haiku"
}
```

macOS/Linux 示例：

```json
{
  "outputDir": "/Users/alice/Claude_Dialogue_Summary",
  "model": "haiku"
}
```

字段说明：

| 字段 | 必填 | 说明 |
|---|---|---|
| `outputDir` | 是 | 摘要输出目录，不存在会自动创建 |
| `model` | 否 | 默认 `haiku`。用小模型即可，单次成本可忽略 |
| `claudePath` | 否 | 默认自动探测。探测失败时手动指定 |
| `deleteWithTranscript` | 否 | 默认 `false`。开启后，删掉原始对话记录时对应的 `.md` 也一起清理，见第 5 节 |
| `scanLimit` | 否 | 默认 `3`。每次打开 Claude Code 时，后台最多补总结几个改名、合并或漏掉的记录，见第 6 节；设成 `0` 关闭补总结 |

> **为什么单独放配置文件**：这样别人拿到脚本不用改代码，只改一个 JSON；将来换目录也只改这里。

### 3.3 合并 `~/.claude/settings.json`

**这是最危险的一步。** 严格按下面的流程做，不要手工整体重写：

1. 先读现有 `settings.json`。如果不存在，当作 `{}`
2. 备份成 `settings.json.bak-before-summary`
3. 用下面这段 Node 脚本合并（它会自动去重，重复执行也安全）

把这段存成临时文件 `_install-hooks.js`，用 `node _install-hooks.js` 跑一次，**跑完删除临时文件**：

```javascript
const fs = require('fs');
const path = require('path');
const os = require('os');

const p = path.join(os.homedir(), '.claude', 'settings.json');
const s = fs.existsSync(p)
  ? JSON.parse(fs.readFileSync(p, 'utf8').replace(/^\uFEFF/, ''))
  : {};
if (fs.existsSync(p)) fs.copyFileSync(p, p + '.bak-before-summary');

// 上下文默认只留 30 天，会被自动删掉，摘要里的原始记录链接就废了
s.cleanupPeriodDays = Math.max(Number(s.cleanupPeriodDays) || 0, 3650);

const cmd = 'node "' + path.join(os.homedir(), '.claude', 'hooks', 'summarize.js') + '"';
s.hooks = s.hooks || {};
// SessionStart 负责开场整理：补总结改名/合并/漏掉的记录（第 6 节），按开关清理孤儿摘要（第 5 节）
for (const ev of ['PreCompact', 'SessionEnd', 'SessionStart']) {
  s.hooks[ev] = s.hooks[ev] || [];
  // 已经装过就不重复添加
  const has = s.hooks[ev].some(g =>
    (g.hooks || []).some(h => String(h.command || '').includes('summarize.js')));
  if (!has) s.hooks[ev].push({ hooks: [{ type: 'command', command: cmd, timeout: 10 }] });
}

fs.writeFileSync(p, JSON.stringify(s, null, 2) + '\n', 'utf8');
console.log('hooks merged:', Object.keys(s.hooks).join(', '));
```

合并后 `settings.json` 里会多出：

```json
{
  "cleanupPeriodDays": 3650,
  "hooks": {
    "PreCompact": [
      { "hooks": [{ "type": "command", "command": "node \"C:\\Users\\<你>\\.claude\\hooks\\summarize.js\"", "timeout": 10 }] }
    ],
    "SessionEnd": [
      { "hooks": [{ "type": "command", "command": "node \"C:\\Users\\<你>\\.claude\\hooks\\summarize.js\"", "timeout": 10 }] }
    ],
    "SessionStart": [
      { "hooks": [{ "type": "command", "command": "node \"C:\\Users\\<你>\\.claude\\hooks\\summarize.js\"", "timeout": 10 }] }
    ]
  }
}
```

**跑完必须复查**：读一遍写好的 `settings.json`，确认原有的 `env`、`permissions`、`model` 等字段都还在。少了任何一项，立刻用刚备份的 `settings.json.bak-before-summary` 恢复并报告问题。

> `timeout: 10` 是给**派发**用的，不是给总结用的。派发瞬间返回（<1 秒），真正的总结在后台子进程里跑。

### 3.4 `~/.claude/commands/summary.md`

写入下面内容，但**必须把 `<SUMMARIZE_JS>` 替换成第 2 步确认过的脚本绝对路径**（`~` 在 Windows 的 node 里不会被展开，写死路径最稳）：

- Windows：`C:\Users\<用户名>\.claude\hooks\summarize.js`
- macOS/Linux：`/Users/<用户名>/.claude/hooks/summarize.js`

```markdown
---
description: 立即对当前对话生成一份总结，写入配置的总结目录
---

运行下面的命令，为当前项目最近一次对话生成总结，然后把命令输出原样转述给用户（不要改写成你自己的话，也不要省略）：

```
node "<SUMMARIZE_JS>" --manual
```

如果输出是"没有新内容需要总结"，就告诉用户距上次总结后新增内容太少，继续聊一会儿再试。
如果输出里包含 `已写入：`，把路径那一行和总结正文一起展示出来。
```

> **注意**：`allowed-tools` 不是合法的 frontmatter 字段，加了会被忽略，不要写。

---

## 4. 验证

按顺序做，每步都要真跑，不要只是「检查了一下应该没问题」。

### 4.1 语法检查

```bash
node --check ~/.claude/hooks/summarize.js
```

### 4.2 实跑一次

在用户的项目目录下执行：

```bash
node ~/.claude/hooks/summarize.js --manual
```

预期三种结果：

| 输出 | 含义 | 处理 |
|---|---|---|
| `已写入：<路径>` | 成功 | 继续 4.3 |
| `没有新内容需要总结（…新增内容太少）` | 增量逻辑正常，本次没东西可写 | **也算成功**，说明链路通了 |
| `没找到对话记录：<路径>` | 当前目录不是 Claude Code 项目，或还没产生对话 | 让用户在本项目里聊几句再试 |

如果输出为空或者报错，看日志：

```bash
type %USERPROFILE%\.claude\hooks\summary-state\summarize.log
# macOS/Linux: cat ~/.claude/hooks/summary-state/summarize.log
```

**日志完全为空 = hook 或 stdin 解析失败**，最常见原因是 `settings.json` 格式错，或 Windows 管道带 UTF-8 BOM（附录 A 的代码已处理 BOM）。

### 4.3 检查产物

确认 `OUTPUT_DIR` 下出现了：

```
<开始日期>_<两级项目名>_<标题>_<8位ID>.md
INDEX.md
```

打开 md，逐项核对：

- [ ] 文件头「原始记录」的路径真实存在
- [ ] 「恢复命令」里的 `claude --resume <sid>` 能恢复对话
- [ ] 「涉及文件」里没有总结目录自身的文件
- [ ] 「概览」写了 2-4 句
- [ ] 每次总结段落含「做了什么」「结论」，标题和关键词齐全

### 4.4 验证增量

**再跑一次** `--manual`。这次应该输出「没有新内容需要总结」或「新增内容太少」—— 说明不会把同一段内容重复总结。

### 4.5 验证自动触发

让用户**退出 Claude Code**（`/exit` 或连按两次 `Ctrl+C`），等 30 秒，然后看日志末尾是否有：

```
收到 SessionEnd（退出时）session=...
已写入 <路径>
```

有就说明自动触发装好了。

---

## 5. 可选：删除原始记录时，连带清理摘要

### 5.1 先问用户要不要开

装完主功能后，问一次：

> 你删掉某个对话的原始记录后，对应的 `.md` 摘要要怎么处理？
>
> - **一起删掉**：保持一一对应，删了对话就不留摘要
> - **保留**：摘要当独立档案存着，即使原始记录没了

用户选「一起删掉」，就在 `summary-config.json` 里写 `"deleteWithTranscript": true`；选「保留」就不写这个字段（默认 `false`）。

**没有明确答复时不要开启**，装好总结功能即可。

### 5.2 它怎么工作

Claude Code 的 `SessionStart` 钩子会在**每次打开 Claude Code 时**触发。脚本收到后起一个后台进程，把 `~/.claude/projects/` 下所有 `.jsonl` 和 `~/.claude/hooks/summary-state/` 里登记的摘要对一遍：

| 检查 | 处理 |
|---|---|
| 原始 `.jsonl` 还在 | 不动 |
| 原始 `.jsonl` 改了名或挪了位置 | 认回来（按文件里第一条消息的 uuid），摘要跟着走，不删 |
| 原始 `.jsonl` 没了，但内容被合并进了一个**还没总结**的文件 | 先留着，等那个文件复用了这份摘要再删 |
| 原始 `.jsonl` 没了，内容也没有被别的待总结文件收进去，且摘要归属可确认 | 删 `.md`、删 state、从 `INDEX.md` 去掉那一行 |
| 原始 `.jsonl` 没了，但归属确认不了 | 跳过，不删 |
| 一条 `.jsonl` 都扫不到 | 整体放弃，防止环境不对时清空整个目录 |

**为什么挂在 `SessionStart` 而不是定时任务**：Claude Code 没有常驻进程，装个定时任务反而多一份要维护的东西。挂在开场，你下次用它的时候顺手就清了，不需要额外机制。

**没有等待期。** 删了就是删了 —— 这是你明确选择的语义。如果你担心误删，别开这个开关，用下面的预览命令。

### 5.3 它不会删什么

三道限制，都在代码里：

1. **只删 state 里登记过的文件**。state 里的路径必须落在 `OUTPUT_DIR` 里、必须是 `.md`。所以你在总结目录里放的其他笔记（比如这份指南本身）不会被碰。
2. **摘要正文必须含 `- 对话 ID：<完整UUID>`**。这是文件头里写死的，改不了名就对不上，对不上就不删。
3. **扫描失败即放弃**。`~/.claude/projects` 读不到、或一条 jsonl 都没有，直接返回不清理。

还有一类情况：**没有 state 文件的老摘要**（比如早年手动整理的）。脚本不按文件名猜，只会在输出里提示一句「另有 N 个文件没有登记状态，未处理」。

### 5.4 手动执行

```bash
# 预览：列出会删哪些、会补总结哪些，不改任何东西
node ~/.claude/hooks/summarize.js --sweep

# 真执行：清理孤儿，并且不限数量地补总结全部待补文件（会调用模型，可能要一些时间）
node ~/.claude/hooks/summarize.js --sweep --yes
```

预览和执行走同一套判断，预览看到什么，`--yes` 就做什么。

### 5.5 验证

先造一条孤儿再验，别拿真实对话做实验：

1. 记下一个已总结对话的 `session_id`（摘要文件头里的「对话 ID」）
2. 把 `~/.claude/projects/<项目目录>/<session_id>.jsonl` **移到别的地方**（不要直接删）
3. 运行 `--sweep`，应该看到 `将删除：<文件名>`
4. 运行 `--sweep --yes`，确认 `.md` 和 `INDEX.md` 那行都没了
5. **把 jsonl 移回原位**，再跑一次 `--sweep`，应该看到「没有孤儿总结」

第 5 步很重要：它证明脚本认的是「原始记录在不在」，不是「删过一次就永久记账」。

### 5.6 关掉它

把 `summary-config.json` 里的 `deleteWithTranscript` 改成 `false`，或者直接删掉这个字段。已经删掉的摘要不会恢复，但之后不会再清。

`SessionStart` 钩子留着也无害 —— 开关为 `false` 时开场整理只做补总结（第 6 节），不删任何摘要，只会提示「原始记录已删除，总结保留」。

---

## 6. 改名、合并和漏掉的记录：开场补总结

钩子只在压缩前和退出时总结**正在进行**的对话。下面几类记录没有钩子会管：

- 你手动给 `.jsonl` 改了名（比如 `fork6.jsonl`），或挪到了别的项目目录
- 用工具把几份 `.jsonl` 合并成一份（生成新文件，或追加到母文件后面）
- 装这个功能之前就有的、或者因为别的原因从没触发过钩子的对话
- 已总结过、但之后又长了内容、却没再触发钩子的文件

每次打开 Claude Code，`SessionStart` 派发的后台进程会顺带把它们补上，**每次最多 `scanLimit` 个**（默认 3）。最近 10 分钟内还在写的文件先跳过——那多半是正在进行的对话，由它自己的钩子负责。

### 6.1 怎么认记录

摘要按**文件**登记，不靠文件名：

| 情况 | 怎么认 | 结果 |
|---|---|---|
| 原生会话 `<UUID>.jsonl` | 文件名就是会话 ID | 和以前一样 |
| 改名 / 移动 | 原路径不见了，新文件开头第一条消息的 uuid 和登记的一致 | 摘要跟过去，不重新总结；文件头里的原始记录路径会更新 |
| 合并 / 复制出的新文件 | 不是任何已登记的文件 | 新登记一份，ID 是随机生成的 UUID，文件头注明「改名/合并的记录」 |

文件名不是 UUID 时（比如 `fork7+8+9.jsonl`），**直接用文件名当标题**。优先级：文件名 > `/rename` 起的名字 > 模型起的标题。

### 6.2 合并文件怎么复用已有摘要

每份摘要的状态里记着两条消息的 uuid：开头那条（`anchor`）和总结到的最后一条（`lastUuid`）。总结一份文件时，脚本找出文件里所有「开头和结尾都对得上某份已有摘要」的片段：

- 对得上的片段：直接把那份摘要的各段复制过来，段标题后加「·来自「原标题」」，**不调用模型**
- 对不上的部分（真正的新内容）：才交给模型，内容太长会切块逐段总结（最多 6 块，再多只总结开头和结尾）

所以把 fork7、fork8、fork9 合成一份时，已经总结过的部分零成本复用，只有没总结过的部分花钱。

### 6.3 和删除清理怎么配合

合并后你删掉了原始的几份 `.jsonl`：

1. 下次打开时，如果合并文件还没总结，原来的摘要**先保留**（第 5.2 节表格第 3 行）
2. 合并文件总结完、复用了它们之后，同一次开场的第二轮检查就会把原来的摘要删掉

最终只剩合并文件一份摘要，内容不丢。

### 6.4 手动执行

```bash
node ~/.claude/hooks/summarize.js --sweep         # 预览：待补哪些、为什么（还没有总结 / 有新增内容 / 改名后的原对话）
node ~/.claude/hooks/summarize.js --sweep --yes   # 一次补完全部
```

首次装好时，历史上漏掉的对话可能有十几二十个。不着急就让它每次开场补 3 个；想一次补完就跑 `--yes`，大约每个文件 20~90 秒。

---

## 7. 收尾并报告

清理临时文件（`_install-hooks.js` 等），然后按这个格式向用户汇报：

```
✅ 对话自动总结已装好

- 保存目录：<OUTPUT_DIR>
- 触发时机：上下文压缩前 / 会话退出时 / 手动 /summary / 打开时补总结改名、合并、漏掉的记录（每次最多 3 个）
- 连带清理：<已开启（删对话时同步删摘要） / 未开启>
- 配置文件：~/.claude/hooks/summary-config.json
- 日志：~/.claude/hooks/summary-state/summarize.log
- settings.json 备份：~/.claude/settings.json.bak-before-summary

实测结果：<已写入 xxx.md / 无新内容（增量正常）>

⚠️ 需要重启 Claude Code 一次，让 cleanupPeriodDays 和新钩子生效
   （否则对话记录默认 30 天会被自动清理，摘要里的原始记录链接会失效）
```

如果 `/summary` 命令重启后仍不出现，提示用户再重启一次 —— 斜杠命令在启动时加载。

---

## 附录 A：完整脚本 `summarize.js`

```javascript
// 对话自动总结：PreCompact / SessionEnd / SessionStart hook 触发，后台调用 claude -p 生成凝练总结
//
// 总结按「对话文件」登记，而不是按文件名里的会话 ID：
// - 原生会话（UUID.jsonl）、改过名的、用合并工具拼出来的 jsonl，都会被总结
// - 改名/移动：靠文件里第一条消息的 uuid（anchor）认出是同一份记录，总结跟着走
// - 合并：新文件里包含的、已经总结过的片段直接复用原总结，只对没总结过的部分调模型
// - 删除：文件没了、内容也没被别的文件收进去，对应总结才删
const fs = require('fs');
const path = require('path');
const os = require('os');
const crypto = require('crypto');
const { spawn, spawnSync } = require('child_process');

// 机器相关的设置放在同目录的 summary-config.json，代码本身不用改
const CONFIG_FILE = path.join(__dirname, 'summary-config.json');
let CONFIG = {};
try { CONFIG = JSON.parse(fs.readFileSync(CONFIG_FILE, 'utf8').replace(/^﻿/, '')); } catch {}
const SUMMARY_DIR = CONFIG.outputDir || '';
const STATE_DIR = path.join(os.homedir(), '.claude', 'hooks', 'summary-state');
const LOG_FILE = path.join(STATE_DIR, 'summarize.log');
const PROJECTS_ROOT = path.join(os.homedir(), '.claude', 'projects');
const MODEL = CONFIG.model || 'haiku';
// 原始记录没了（手动删文件，或在会话列表里删对话）时，是否连带删掉对应总结
// 默认关闭：cleanupPeriodDays 到期时系统也会删原始记录，那种情况下不该跟着删总结
const DELETE_WITH_TRANSCRIPT = CONFIG.deleteWithTranscript === true;
// 每次打开 Claude Code 时，后台最多补总结几个文件（改名、合并出来的、漏掉的）
const SCAN_LIMIT = Number.isFinite(CONFIG.scanLimit) ? CONFIG.scanLimit : 3;
const QUIET_MS = 10 * 60 * 1000;  // 最近 10 分钟还在写的文件先不补，可能是正在进行的对话
const MAX_CHARS = 60000;   // 一次发给模型的对话文本上限
const MAX_CHUNKS = 6;      // 补总结时一段内容最多切几块，超出保留开头和结尾
const MIN_CHARS = 80;      // 新增内容太少就不总结
const GUARD = 'CC_SUMMARY_CHILD';
const UUID = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;
// 总结用的 claude -p 以 STATE_DIR 为工作目录，它的项目目录不算用户对话
const SELF_PROJECT = STATE_DIR.replace(/[^A-Za-z0-9]/g, '-');

function log(msg) {
  try {
    fs.mkdirSync(STATE_DIR, { recursive: true });
    fs.appendFileSync(LOG_FILE, `[${new Date().toISOString()}] ${msg}\n`, 'utf8');
  } catch {}
}

function readStdin() {
  try { return fs.readFileSync(0, 'utf8').replace(/^﻿/, ''); } catch { return ''; }
}

const samePath = (a, b) => !!a && !!b && path.resolve(a).toLowerCase() === path.resolve(b).toLowerCase();
const stemOf = f => path.basename(f).replace(/\.jsonl$/i, '');
// 不是 UUID 的文件名是用户自己起的（比如 fork7+8+9），直接当标题
const nameTitle = f => (UUID.test(stemOf(f)) ? '' : stemOf(f));
const exists = f => { try { return !!f && fs.existsSync(f); } catch { return false; } };

function main() {
  if (process.env[GUARD]) return;               // 总结用的子进程自己也会触发 hook，直接跳过
  const args = process.argv.slice(2);
  // 配置缺失时不给明确提示的话，hook 会静默失败，很难排查
  if (!SUMMARY_DIR) {
    log(`配置缺失：${CONFIG_FILE} 里没有 outputDir`);
    if (args[0] === '--manual') console.log(`没有配置保存目录：请在 ${CONFIG_FILE} 里填写 outputDir（绝对路径）`);
    return;
  }
  if (args[0] === '--worker') return worker(JSON.parse(Buffer.from(args[1], 'base64').toString('utf8')));
  if (args[0] === '--manual') return manual(args[1] || process.cwd());
  if (args[0] === '--sweep') {
    // 不带 --yes 只预览；带 --yes 才真执行（不限数量地补总结）
    const yes = args.includes('--yes');
    console.log(reconcile({ preview: !yes, limit: Infinity }));
    return;
  }
  if (args[0] === '--sweep-run') {
    try { log(`开场整理：${reconcile({ preview: false, limit: SCAN_LIMIT }).replace(/\n/g, ' | ')}`); }
    catch (e) { log(`开场整理失败：${e && e.stack || e}`); }
    return;
  }

  let input = {};
  try { input = JSON.parse(readStdin() || '{}'); } catch (e) { log(`stdin 解析失败: ${e}`); return; }
  const ev = input.hook_event_name;

  // 开场在后台整理一遍：跟随改名、补总结合并文件、清理孤儿总结。不拖慢启动
  if (ev === 'SessionStart') {
    const sweep = spawn(process.execPath, [__filename, '--sweep-run'],
      { detached: true, stdio: 'ignore', windowsHide: true });
    sweep.unref();
  }

  if (!input.transcript_path) { log(`hook 缺少 transcript_path: ${JSON.stringify(input).slice(0, 200)}`); return; }
  const REASONS = { prompt_input_exit: '退出时', logout: '登出时', clear: '/clear 时', other: '会话结束时' };
  const trigger = ev === 'PreCompact' ? (input.trigger === 'manual' ? '手动压缩前' : '自动压缩前')
    : ev === 'SessionStart' ? '开始时'
    : (REASONS[input.reason] || '退出时');
  const job = { sessionId: input.session_id, transcript: input.transcript_path, cwd: input.cwd, trigger };
  log(`收到 ${ev}（${trigger}）session=${input.session_id}，转后台处理`);
  // 后台运行，不阻塞压缩和退出
  const child = spawn(process.execPath, [__filename, '--worker', Buffer.from(JSON.stringify(job)).toString('base64')],
    { detached: true, stdio: 'ignore', windowsHide: true });
  child.unref();
}

// /summary 命令：找当前项目最近修改的 jsonl，同步总结并打印结果
function manual(cwd) {
  const dir = path.join(PROJECTS_ROOT, cwd.replace(/[^A-Za-z0-9]/g, '-'));
  let files = [];
  try { files = fs.readdirSync(dir).filter(f => f.endsWith('.jsonl')); } catch {}
  if (!files.length) { console.log(`没找到对话记录：${dir}`); return; }
  files.sort((a, b) => fs.statSync(path.join(dir, b)).mtimeMs - fs.statSync(path.join(dir, a)).mtimeMs);
  const job = { transcript: path.join(dir, files[0]), cwd, trigger: '手动总结' };
  const out = worker(job);
  console.log(out || '没有新内容需要总结（距上次总结后新增内容太少）。');
}

// 同一个文件可能同时触发多次（压缩 + 退出 + 开场补总结），按文件路径加锁排队
function worker(job) {
  fs.mkdirSync(STATE_DIR, { recursive: true });
  const h = crypto.createHash('sha1').update(path.resolve(job.transcript || '').toLowerCase()).digest('hex').slice(0, 16);
  const lock = path.join(STATE_DIR, `file-${h}.lock`);
  const label = job.sessionId || stemOf(job.transcript || '');
  if (!acquireLock(lock, 120)) { log(`锁超时，跳过 ${label}`); return null; }
  try {
    return summarize(job);
  } catch (e) {
    log(`失败 ${label}: ${e && e.stack || e}`);
    return null;
  } finally {
    try { fs.unlinkSync(lock); } catch {}
  }
}

function acquireLock(lock, tries) {
  for (let i = 0; i < tries; i++) {
    try { fs.writeFileSync(lock, String(process.pid), { flag: 'wx' }); return true; }
    catch {
      try { if (Date.now() - fs.statSync(lock).mtimeMs > 30 * 60 * 1000) fs.unlinkSync(lock); } catch {}
      if (i < tries - 1) Atomics.wait(new Int32Array(new SharedArrayBuffer(4)), 0, 0, 1000);
    }
  }
  return false;
}

// ---- 状态 ----
// summary-state/<key>.json：key 对原生会话就是会话 ID，对改名/合并文件是随机 UUID
// 字段：transcript 对话文件路径、anchor 第一条消息 uuid、lastUuid 已总结到的最后一条、
//       lines 已总结行数、size 总结时的文件大小、checkedSize 检查过但内容太少时的大小、file 总结 md、title
function loadStates() {
  let names = [];
  try { names = fs.readdirSync(STATE_DIR).filter(f => f.endsWith('.json')); } catch {}
  const out = [];
  for (const n of names) {
    const key = n.slice(0, -5);
    if (!UUID.test(key)) continue;
    try { out.push({ ...JSON.parse(fs.readFileSync(path.join(STATE_DIR, n), 'utf8')), key }); } catch {}
  }
  return out;
}

function saveState(s) {
  const { key, ...rest } = s;
  fs.writeFileSync(path.join(STATE_DIR, `${key}.json`), JSON.stringify(rest, null, 2), 'utf8');
}

function removeState(key) {
  try { fs.unlinkSync(path.join(STATE_DIR, `${key}.json`)); } catch {}
  try { fs.unlinkSync(path.join(STATE_DIR, `${key}.lock`)); } catch {}
}

// ---- 读对话文件 ----
function readLines(file) {
  const raw = fs.readFileSync(file, 'utf8');
  const lines = raw.split('\n');
  if (!raw.endsWith('\n')) lines.pop();         // 最后一行可能还没写完
  return lines;
}

// 整个文件过一遍：每行的 uuid / sessionId，以及标题、起始时间等文件级信息
function scanFile(file) {
  const lines = readLines(file);
  const uuids = new Array(lines.length).fill(null);
  const sids = new Array(lines.length).fill(null);
  const idx = new Map();
  const info = { aiTitle: '', customTitle: '', firstUser: '', firstTs: '', cwd: '' };
  lines.forEach((line, i) => {
    let o; try { o = JSON.parse(line); } catch { return; }
    if (!o || typeof o !== 'object') return;
    if (typeof o.uuid === 'string') { uuids[i] = o.uuid; if (!idx.has(o.uuid)) idx.set(o.uuid, i); }
    if (typeof o.sessionId === 'string') sids[i] = o.sessionId;
    if (o.type === 'ai-title' && o.aiTitle) info.aiTitle = o.aiTitle;
    // /rename 起的名字：取最后一次，优先级高于模型标题
    if (o.type === 'custom-title' && typeof o.customTitle === 'string') info.customTitle = o.customTitle.trim();
    if ((o.type === 'user' || o.type === 'assistant') && !o.isSidechain && !o.isMeta && o.message) {
      if (!info.firstTs && o.timestamp) info.firstTs = o.timestamp;
      if (!info.cwd && o.cwd) info.cwd = o.cwd;
      if (o.type === 'user' && !info.firstUser) info.firstUser = extractText(o.message.content);
    }
  });
  return { lines, uuids, sids, idx, info, anchor: uuids.find(Boolean) || '' };
}

function lastUuidBefore(uuids, end) {
  for (let i = Math.min(end, uuids.length) - 1; i >= 0; i--) if (uuids[i]) return uuids[i];
  return '';
}

// 只取 [from, to) 行里用户和助手的文字，以及碰过的文件
function extractRange(lines, from, to) {
  const r = { messages: [], files: [] };
  for (let i = from; i < to; i++) {
    let o; try { o = JSON.parse(lines[i]); } catch { continue; }
    if (!o || (o.type !== 'user' && o.type !== 'assistant')) continue;
    if (o.isSidechain || o.isMeta || !o.message) continue;
    if (o.message.tool_use_result === undefined && Array.isArray(o.message.content)) {
      for (const b of o.message.content) {
        if (!b || b.type !== 'tool_use' || !b.input) continue;
        const p = b.input.file_path || b.input.path || b.input.notebook_path;
        if (p && typeof p === 'string') r.files.push(p);
      }
    }
    const text = extractText(o.message.content);
    if (text) r.messages.push(`【${o.type === 'user' ? '用户' : '助手'}】${text}`);
  }
  return r;
}

function extractText(content) {
  let s = typeof content === 'string' ? content
    : Array.isArray(content) ? content.filter(b => b && b.type === 'text').map(b => b.text).join('\n') : '';
  s = s.replace(/<(system-reminder|local-command-caveat|local-command-stdout|command-name|command-message|command-args)>[\s\S]*?<\/\1>/g, '');
  return s.trim();
}

// 长内容切块：每块不超过 MAX_CHARS；单条消息太长先截断
function chunkMessages(msgs) {
  const chunks = [];
  let cur = [], len = 0;
  for (const m0 of msgs) {
    const m = m0.length > MAX_CHARS ? m0.slice(0, MAX_CHARS / 2) + '\n……\n' + m0.slice(-MAX_CHARS / 4) : m0;
    if (len + m.length > MAX_CHARS && cur.length) { chunks.push(cur.join('\n\n')); cur = []; len = 0; }
    cur.push(m); len += m.length + 2;
  }
  if (cur.length) chunks.push(cur.join('\n\n'));
  return chunks;
}

// 单次调用：超长时保留开头和结尾（钩子触发的日常总结用这个，保持一次一段）
function truncateBody(body) {
  return body.length > MAX_CHARS
    ? body.slice(0, MAX_CHARS / 2) + '\n\n……（中间省略）……\n\n' + body.slice(-MAX_CHARS / 2)
    : body;
}

// 在 [from, N) 里找出已经被别的总结覆盖过的片段（合并进来的对话），其余是要调模型的空白段
function planSegments(states, selfKey, sc, from) {
  const N = sc.lines.length;
  const cands = [];
  for (const s of states) {
    if (s.key === selfKey || !s.anchor || !s.lastUuid || !exists(s.file)) continue;
    const a = sc.idx.get(s.anchor), b = sc.idx.get(s.lastUuid);
    if (a === undefined || b === undefined || a < from || b < a) continue;
    cands.push({ s, a, b });
  }
  // 起点靠前的优先，同起点取覆盖最长的（比如 fork7+8+9 整个被更大的合并文件收进去）
  cands.sort((x, y) => x.a - y.a || (y.b - y.a) - (x.b - x.a));
  const segs = [];
  let pos = from;
  for (const c of cands) {
    if (c.a < pos) continue;
    if (c.a > pos) segs.push({ type: 'gap', from: pos, to: c.a });
    segs.push({ type: 'reuse', state: c.s, from: c.a, to: c.b + 1 });
    pos = c.b + 1;
  }
  if (pos < N) segs.push({ type: 'gap', from: pos, to: N });
  return segs;
}

function summarize(job) {
  // 会话可能一条消息都没发就退出，jsonl 根本没生成，这种情况直接跳过
  if (!exists(job.transcript)) {
    log(`对话文件不存在，跳过 ${job.sessionId || stemOf(job.transcript || '')}`);
    return null;
  }
  const transcript = path.resolve(job.transcript);
  const states = loadStates();
  const sc = scanFile(transcript);
  const N = sc.lines.length;
  const size = fs.statSync(transcript).size;

  // 找这个文件的总结：先按路径；找不到再看是不是改了名（原文件已不在、开头 uuid 相同）
  let self = states.find(s => samePath(s.transcript, transcript));
  if (!self && sc.anchor) {
    const moved = states.filter(s => s.anchor === sc.anchor && !exists(s.transcript)
      && (!s.lastUuid || sc.idx.has(s.lastUuid)));
    if (moved.length === 1) {
      self = moved[0];
      log(`跟随改名/移动 ${path.basename(self.transcript || '')} -> ${path.basename(transcript)}`);
    }
  }
  if (!self) {
    const stem = stemOf(transcript);
    const key = UUID.test(stem) && !states.some(s => s.key.toLowerCase() === stem.toLowerCase())
      ? stem : crypto.randomUUID();
    self = { key };
  }
  const moved = !samePath(self.transcript, transcript);
  self.transcript = transcript;
  self.anchor = sc.anchor;
  const label = `${stemOf(transcript).slice(0, 20)}(${self.key.slice(0, 8)})`;

  // 已总结到哪：优先按 lastUuid 定位（合并/改名后行号会变），老状态退回按行数
  let from = 0, keepOwn = true;
  if (self.lastUuid) {
    const i = sc.idx.get(self.lastUuid);
    if (i === undefined) { from = 0; keepOwn = false; log(`内容对不上上次的位置，整份重新总结 ${label}`); }
    else from = i + 1;
  } else if (self.lines) {
    if (self.lines <= N) from = self.lines; else { from = 0; keepOwn = false; }
  }

  const oldFile = exists(self.file) ? self.file : null;
  const parsed = oldFile && keepOwn ? parseMd(fs.readFileSync(oldFile, 'utf8')) : { sections: [] };
  let overview = blockBody(parsed.sections, '概览');
  let files = blockBody(parsed.sections, '涉及文件').split('\n').map(s => s.replace(/^-\s*/, '').trim()).filter(Boolean);
  const sections = parsed.sections.filter(s => s.title !== '概览' && s.title !== '涉及文件');

  const segs = planSegments(states, self.key, sc, from);
  const gapTexts = segs.filter(g => g.type === 'gap').map(g => ({ g, ex: extractRange(sc.lines, g.from, g.to) }));
  const gapChars = gapTexts.reduce((n, x) => n + x.ex.messages.join('\n\n').length, 0);
  const hasReuse = segs.some(g => g.type === 'reuse');
  const fixedTitle = nameTitle(transcript) || sc.info.customTitle;

  if (!hasReuse && gapChars < MIN_CHARS) {
    // 内容不够总结：记下检查过的大小，避免每次开场都重读；改名/挪位置的话顺手把总结的名字和文件头改了
    self.checkedSize = size;
    if (oldFile && (moved || (fixedTitle && fixedTitle !== self.title))) {
      const r = rewriteHeader(self, sc, job, fixedTitle || self.title);
      saveState(self);
      return r;
    }
    if (oldFile || !self.file) saveState(self);
    log(`新增内容太少，跳过 ${label}`);
    return null;
  }

  const when = fmtTime(new Date());
  let title = self.title || '';
  let modelCalled = false;
  const reusedOverviews = [];
  for (const seg of segs) {
    if (seg.type === 'reuse') {
      const src = parseMd(fs.readFileSync(seg.state.file, 'utf8'));
      const srcTitle = seg.state.title || stemOf(seg.state.file);
      for (const s of src.sections) {
        if (s.title === '概览' || s.title === '涉及文件') continue;
        sections.push({ title: s.title.includes('·来自「') ? s.title : `${s.title}·来自「${srcTitle}」`, body: s.body });
      }
      files.push(...blockBody(src.sections, '涉及文件').split('\n').map(s => s.replace(/^-\s*/, '').trim()).filter(Boolean));
      const ov = blockBody(src.sections, '概览');
      if (ov) reusedOverviews.push(`（${srcTitle}）${ov}`);
      if (!title) title = srcTitle;
      log(`复用已有总结「${srcTitle}」 -> ${label}`);
      continue;
    }
    const { ex } = gapTexts.find(x => x.g === seg);
    files.push(...ex.files);
    const text = ex.messages.join('\n\n');
    if (text.length < MIN_CHARS) continue;
    // 钩子触发的日常总结一次一段；开场补总结（改名/合并文件）内容可能很长，切块逐段总结
    let chunks = job.chunked ? chunkMessages(ex.messages) : [truncateBody(text)];
    if (chunks.length > MAX_CHUNKS) {
      log(`内容太长（${chunks.length} 块），只总结开头和结尾各 ${MAX_CHUNKS / 2} 块 ${label}`);
      chunks = [...chunks.slice(0, MAX_CHUNKS / 2), ...chunks.slice(-MAX_CHUNKS / 2)];
    }
    for (let k = 0; k < chunks.length; k++) {
      // 前面复用了别的总结，就把它们的概览一起交给模型重写成整体概览
      const ovIn = [overview, ...reusedOverviews.splice(0)].filter(Boolean).join('\n');
      const out = callClaude(chunks[k], ovIn, fixedTitle || title);
      if (!out) return null;                     // 失败不落盘，下次再试
      modelCalled = true;
      if (!fixedTitle && out.title && out.title !== '无') title = out.title;
      overview = out.overview || ovIn;
      const lines = [`**做了什么**：${out.did}`, `**结论**：${out.concl}`];
      if (out.decision && out.decision !== '无') lines.push(`**决策**：${out.decision}`);
      if (out.keywords) lines.push(`**关键词**：${out.keywords}`);
      const part = chunks.length > 1 ? ` ${k + 1}/${chunks.length}` : '';
      sections.push({ title: `${when}（${job.trigger || '补充总结'}${part}）`, body: `\n${lines.join('\n')}\n` });
    }
  }
  if (reusedOverviews.length) overview = [overview, ...reusedOverviews].filter(Boolean).join('\n\n');

  // 标题优先级：用户起的文件名 > /rename 的名字 > 模型标题 > Claude Code 自动标题
  const titleNow = fixedTitle || title || sc.info.aiTitle || '未命名对话';
  const proj = sc.info.cwd || job.cwd;
  let file = oldFile || path.join(SUMMARY_DIR, buildFileName(sc.info, self.key, titleNow, proj));
  if (oldFile) {
    const wanted = path.join(path.dirname(oldFile), buildFileName(sc.info, self.key, titleNow, proj));
    // 目标名已被别的文件占用时保持原名，不覆盖
    if (!samePath(wanted, oldFile) && !exists(wanted)) {
      try { fs.renameSync(oldFile, wanted); file = wanted; log(`改名 ${path.basename(oldFile)} -> ${path.basename(wanted)}`); }
      catch (e) { log(`改名失败: ${e.message}`); }
    }
  }

  // 涉及文件：去重，去掉总结目录自身的文件
  const inSummaryDir = p => path.resolve(p).startsWith(path.resolve(SUMMARY_DIR));
  files = [...new Set(files)].filter(p => !inSummaryDir(p)).slice(0, 60);
  writeSummary(file, buildHeader(sc.info, transcript, self.key, titleNow, job.cwd), overview, files, sections);

  Object.assign(self, { lines: N, lastUuid: lastUuidBefore(sc.uuids, N), size, checkedSize: size, file, title: titleNow });
  saveState(self);
  updateIndex({ key: self.key, title: titleNow, cwd: proj, date: when.slice(0, 10), overview, fileName: path.basename(file) });
  log(`已写入 ${file}${modelCalled ? '' : '（全部复用已有总结）'}`);
  const last = sections[sections.length - 1];
  return `已写入：${file}\n\n## ${last.title}\n${last.body.trim()}\n`;
}

// 不调模型，只重建文件头（标题、原始记录路径），必要时给 md 改名
function rewriteHeader(self, sc, job, title) {
  const oldFile = self.file;
  const proj = sc.info.cwd || job.cwd;
  let file = oldFile;
  const wanted = path.join(path.dirname(oldFile), buildFileName(sc.info, self.key, title, proj));
  if (!samePath(wanted, oldFile) && !exists(wanted)) {
    try { fs.renameSync(oldFile, wanted); file = wanted; log(`改名 ${path.basename(oldFile)} -> ${path.basename(wanted)}`); }
    catch (e) { log(`改名失败: ${e.message}`); }
  }
  const parsed = parseMd(fs.readFileSync(file, 'utf8'));
  const overview = blockBody(parsed.sections, '概览');
  const files = blockBody(parsed.sections, '涉及文件').split('\n').map(s => s.replace(/^-\s*/, '').trim()).filter(Boolean);
  const sections = parsed.sections.filter(s => s.title !== '概览' && s.title !== '涉及文件');
  writeSummary(file, buildHeader(sc.info, self.transcript, self.key, title, job.cwd), overview, files, sections);
  self.file = file; self.title = title;
  updateIndex({ key: self.key, title, cwd: proj, date: fmtTime(new Date()).slice(0, 10), overview, fileName: path.basename(file) });
  log(`更新文件头 ${path.basename(file)}`);
  return `已更新总结的名称/位置：${file}\n`;
}

// 把 md 拆成「标题下方的文件头」+ 各个 ## 段落，便于重排
function parseMd(content) {
  const idx = content.search(/^## /m);
  if (idx < 0) return { header: content.trimEnd(), sections: [] };
  const sections = content.slice(idx).split(/^## /m).slice(1).map(chunk => {
    const nl = chunk.indexOf('\n');
    return nl < 0 ? { title: chunk.trim(), body: '' }
                  : { title: chunk.slice(0, nl).trim(), body: chunk.slice(nl + 1) };
  });
  return { header: content.slice(0, idx).trimEnd(), sections };
}

function blockBody(sections, title) {
  const s = sections.find(x => x.title === title);
  return s ? s.body.trim() : '';
}

// 固定顺序重排：文件头 → 概览 → 涉及文件 → 各次总结
function writeSummary(file, header, overview, files, sections) {
  const parts = [header.trimEnd()];
  if (overview) parts.push(`## 概览\n\n${overview.trim()}`);
  if (files.length) parts.push(`## 涉及文件\n\n${files.map(f => `- ${f}`).join('\n')}`);
  for (const s of sections) parts.push(`## ${s.title}\n${s.body.trimEnd()}`);
  fs.mkdirSync(SUMMARY_DIR, { recursive: true });
  fs.writeFileSync(file, parts.join('\n\n') + '\n', 'utf8');
}

// 所有对话的索引，一行一个，便于整体浏览和交给其他 AI
function updateIndex(info) {
  const idx = path.join(SUMMARY_DIR, 'INDEX.md');
  const sid = `<!-- sid:${info.key.slice(0, 8)} -->`;
  const line = `- ${info.date} · **${info.title || '未命名对话'}** · ${projectTag(info.cwd)} · ` +
    `${(info.overview || '').replace(/\s+/g, ' ').slice(0, 90)} · [${info.fileName}](${encodeURI(info.fileName)}) ${sid}`;
  let content = '';
  try { content = fs.readFileSync(idx, 'utf8'); } catch {}
  const lines = content.split('\n').filter(l => !l.includes(sid));
  const items = lines.filter(l => l.startsWith('- '));
  const head = lines.filter(l => !l.startsWith('- '));
  items.push(line);
  const headText = head.join('\n').trim() || '# 对话总结索引';
  fs.writeFileSync(idx, `${headText}\n\n${items.join('\n')}\n`, 'utf8');
}

// 从 INDEX.md 里去掉某个对话那一行
function dropIndex(key) {
  const idx = path.join(SUMMARY_DIR, 'INDEX.md');
  let content = '';
  try { content = fs.readFileSync(idx, 'utf8'); } catch { return; }
  const sid = `<!-- sid:${key.slice(0, 8)} -->`;
  const kept = content.split('\n').filter(l => !l.includes(sid));
  if (kept.length === content.split('\n').length) return;
  fs.writeFileSync(idx, kept.join('\n'), 'utf8');
}

// 项目路径取两级：父目录 / 项目名，例如 cc / EverydayConversation
function projectTag(cwd) {
  const parts = String(cwd || '').split(/[\\/]/).filter(Boolean);
  return parts.slice(-2).join(' / ') || '未知项目';
}

// ---- 开场整理 ----
// 每次开 Claude Code 时后台跑一遍：
// 1. 补齐老状态缺的 anchor / lastUuid（一次性）
// 2. 原始记录不见了的总结：改了名 → 跟过去；内容被合并进别的还没总结的文件 → 先留着等复用；否则才删
// 3. 改名的、合并出来的、漏掉的、长大了的文件，补总结（每次最多 SCAN_LIMIT 个）
// fail closed —— 扫描失败、归属对不上，都当作「不确定」，宁可不删。

// 列出所有对话文件（项目目录下第一层的 jsonl）。根目录读不到就抛错，绝不当成「全都没了」
function listTranscripts() {
  if (!fs.lstatSync(PROJECTS_ROOT).isDirectory()) throw new Error(`${PROJECTS_ROOT} 不是目录`);
  const out = [];
  for (const d of fs.readdirSync(PROJECTS_ROOT)) {
    if (d === SELF_PROJECT) continue;
    const dir = path.join(PROJECTS_ROOT, d);
    let st;
    try { st = fs.lstatSync(dir); } catch { continue; }
    if (!st.isDirectory()) continue;
    let names = [];
    try { names = fs.readdirSync(dir); } catch { continue; }
    for (const f of names) {
      if (!f.toLowerCase().endsWith('.jsonl')) continue;
      const p = path.join(dir, f);
      try { const s = fs.lstatSync(p); if (s.isFile()) out.push({ path: p, size: s.size, mtimeMs: s.mtimeMs }); } catch {}
    }
  }
  return out;
}

// 只删登记在案、且正文写死了完整 ID 的 md。
// 这样总结目录里你手写的笔记（比如那份配置指南）永远不会被碰到
function isOwnedSummary(md, key) {
  if (!exists(md)) return false;
  if (path.dirname(path.resolve(md)) !== path.resolve(SUMMARY_DIR)) return false;
  if (path.extname(md) !== '.md') return false;
  try { return fs.readFileSync(md, 'utf8').includes(`- 对话 ID：${key}`); }
  catch { return false; }
}

function reconcile({ preview, limit }) {
  let list;
  try { list = listTranscripts(); }
  catch (e) { return `读不到原始记录目录，本次不整理：${e.message}`; }
  if (!list.length) return '一条原始记录都没找到，为避免误删，本次不整理';

  fs.mkdirSync(STATE_DIR, { recursive: true });
  const glock = path.join(STATE_DIR, 'reconcile.lock');
  if (!preview && !acquireLock(glock, 1)) return '另一个整理正在进行，本次跳过';
  try {
    const out = [];
    let states = loadStates();
    backfill(states, list, preview);

    // 第一轮：分类不见了的总结，删掉确定的孤儿
    let plan = classify(states, list);
    out.push(...applyOrphans(plan, preview));

    // 补总结
    const queue = plan.queue.slice(0, limit);
    if (plan.queue.length) {
      out.push(`待补总结 ${plan.queue.length} 个${plan.queue.length > queue.length ? `，本次处理 ${queue.length} 个` : ''}：`);
      for (const f of plan.queue) out.push(`  ${queue.includes(f) ? '·' : '…'} ${path.basename(path.dirname(f.path))}${path.sep}${path.basename(f.path)}（${f.why}）`);
    }
    if (preview) {
      out.push('', '以上是预览，什么都没改。加 --yes 才执行（不限数量地补总结，可能要一些时间）。');
      return out.join('\n') || '没有要处理的';
    }
    for (const f of queue) {
      const r = worker({ transcript: f.path, trigger: '补充总结', chunked: true });
      out.push(r ? `已总结：${path.basename(f.path)}` : `未写入：${path.basename(f.path)}（见日志）`);
    }

    // 第二轮：刚补完总结，之前「等复用」的孤儿现在可以删了
    if (queue.length) {
      states = loadStates();
      plan = classify(states, listTranscripts());
      out.push(...applyOrphans(plan, false));
    }
    return out.length ? out.join('\n') : '没有要处理的：原始记录都在，也都总结过了';
  } finally {
    if (!preview) try { fs.unlinkSync(glock); } catch {}
  }
}

// 老状态没有 anchor / lastUuid / size，补一次
function backfill(states, list, preview) {
  let rawCache = null;
  for (const s of states) {
    if (s.anchor && s.lastUuid && s.size !== undefined) continue;
    try {
      if (exists(s.transcript)) {
        const sc = scanFile(s.transcript);
        if (!s.anchor) s.anchor = sc.anchor;
        if (!s.lastUuid) s.lastUuid = lastUuidBefore(sc.uuids, Math.min(s.lines || sc.lines.length, sc.lines.length));
        if (s.size === undefined) {
          // 状态写入之后对话文件没再动过，就算已经总结完了
          const t = fs.statSync(s.transcript), m = fs.statSync(path.join(STATE_DIR, `${s.key}.json`));
          s.size = t.mtimeMs <= m.mtimeMs ? t.size : 0;
        }
      } else if (!s.anchor && UUID.test(s.key)) {
        // 原文件已经不在了：去别的文件里按会话 ID 找它的内容（比如被合并进了 fork 文件）
        if (!rawCache) rawCache = new Map();
        for (const f of list) {
          let raw = rawCache.get(f.path);
          if (raw === undefined) { try { raw = fs.readFileSync(f.path, 'utf8'); } catch { raw = ''; } rawCache.set(f.path, raw); }
          if (!raw.includes(`"sessionId":"${s.key}"`)) continue;
          const sc = scanFile(f.path);
          let first = '', last = '';
          sc.sids.forEach((sid, i) => { if (sid === s.key && sc.uuids[i]) { if (!first) first = sc.uuids[i]; last = sc.uuids[i]; } });
          if (first) { s.anchor = first; s.lastUuid = last; break; }
        }
        if (!s.anchor) continue;
      } else continue;
      if (!preview) saveState(s);
    } catch (e) { log(`补齐状态失败 ${s.key}: ${e.message}`); }
  }
}

function classify(states, list) {
  const now = Date.now();
  const claimed = new Map();                       // 路径 -> 状态
  for (const s of states) if (exists(s.transcript)) claimed.set(path.resolve(s.transcript).toLowerCase(), s);
  const keyOf = f => path.resolve(f.path).toLowerCase();
  const recent = f => now - f.mtimeMs < QUIET_MS;
  const anchorCache = new Map();
  const anchorOf = f => {
    if (!anchorCache.has(f.path)) {
      let a = '';
      try {
        const fd = fs.openSync(f.path, 'r'); const buf = Buffer.alloc(Math.min(f.size, 512 * 1024));
        fs.readSync(fd, buf, 0, buf.length, 0); fs.closeSync(fd);
        for (const line of buf.toString('utf8').split('\n')) {
          try { const o = JSON.parse(line); if (o && typeof o.uuid === 'string') { a = o.uuid; break; } } catch {}
        }
      } catch {}
      anchorCache.set(f.path, a);
    }
    return anchorCache.get(f.path);
  };
  const rawHas = (f, ids) => { try { const raw = fs.readFileSync(f.path, 'utf8'); return ids.every(id => raw.includes(`"uuid":"${id}"`)); } catch { return false; } };

  // 需要（重新）总结的文件
  const pending = [];
  for (const f of list) {
    const s = claimed.get(keyOf(f));
    if (!s) pending.push({ ...f, why: '还没有总结' });
    else if (f.size > Math.max(s.size || 0, s.checkedSize || 0)) pending.push({ ...f, why: '有新增内容' });
  }

  const orphans = [], waiting = [], adoptTargets = new Set();
  for (const s of states) {
    if (exists(s.transcript)) continue;
    const ids = [s.anchor, s.lastUuid].filter(Boolean);
    let target = null, inPending = false;
    if (ids.length === 2) {
      // 改名/移动：没被占用的文件，开头就是它，并且包含它总结到的最后一条
      const moved = list.filter(f => !claimed.has(keyOf(f)) && anchorOf(f) === s.anchor && rawHas(f, ids));
      if (moved.length === 1) target = moved[0];
      else inPending = [...pending, ...list.filter(recent)].some(f => rawHas(f, ids));
    }
    if (target) { adoptTargets.add(keyOf(target)); waiting.push({ s, why: `改名为 ${path.basename(target.path)}` }); }
    else if (inPending) waiting.push({ s, why: '内容在待总结的文件里，复用后再删' });
    else orphans.push(s);
  }

  const queue = pending.filter(f => !recent(f))
    .map(f => adoptTargets.has(keyOf(f)) ? { ...f, why: '改名后的原对话' } : f)
    .sort((a, b) => (adoptTargets.has(keyOf(b)) - adoptTargets.has(keyOf(a))) || b.mtimeMs - a.mtimeMs);
  return { orphans, waiting, queue };
}

function applyOrphans(plan, preview) {
  const out = [];
  for (const w of plan.waiting) out.push(`保留：${w.s.title || w.s.key.slice(0, 8)}（${w.why}）`);
  for (const s of plan.orphans) {
    // 没生成过 md 的状态（内容太少被跳过的）直接清掉
    if (!s.file) { if (!preview) removeState(s.key); continue; }
    if (!DELETE_WITH_TRANSCRIPT) { out.push(`原始记录已删除，总结保留（deleteWithTranscript 未开启）：${path.basename(s.file)}`); continue; }
    // 归属校验不过就不动它，宁可漏删也不误删
    if (!isOwnedSummary(s.file, s.key)) {
      if (!exists(s.file)) { if (!preview) removeState(s.key); continue; }
      out.push(`跳过（无法确认归属）：${s.title || s.key.slice(0, 8)}`);
      continue;
    }
    if (preview) { out.push(`将删除：${path.basename(s.file)}`); continue; }
    try {
      fs.unlinkSync(s.file);
      removeState(s.key);
      dropIndex(s.key);
      log(`清理孤儿总结 key=${s.key} ${path.basename(s.file)}`);
      out.push(`已删除：${path.basename(s.file)}`);
    } catch (e) {
      out.push(`删除失败：${path.basename(s.file)} ${e.message}`);
    }
  }
  return out;
}

// 日期_项目_标题_8位ID.md；项目取两级并去掉分隔斜杠，便于跨项目浏览时一眼看出归属
function buildFileName(info, key, title, cwd) {
  const d = info.firstTs ? new Date(info.firstTs) : new Date();
  const date = fmtTime(d).slice(0, 10);
  const proj = projectTag(cwd || info.cwd).replace(/\s*\/\s*/g, '-')
    .replace(/[\\:*?"<>|\r\n\t]/g, ' ').replace(/\s+/g, ' ').trim();
  const name = (title || info.aiTitle || (info.firstUser || '').slice(0, 20) || '未命名对话')
    .replace(/[\\/:*?"<>|\r\n\t]/g, ' ').replace(/\s+/g, ' ').trim().slice(0, 50);
  return `${date}_${proj}_${name}_${key.slice(0, 8)}.md`;
}

function buildHeader(info, transcript, key, title, jobCwd) {
  const cwd = info.cwd || jobCwd || '';
  const dir = path.dirname(transcript).replace(os.homedir(), '~');
  const native = stemOf(transcript).toLowerCase() === key.toLowerCase();
  return [
    `# ${title || info.aiTitle || '未命名对话'}`,
    '',
    `- 项目：${projectTag(cwd)}`,
    native ? `- 对话 ID：${key}` : `- 对话 ID：${key}（改名/合并的记录，此 ID 只用于总结识别）`,
    `- 原始记录：${dir}${path.sep}${path.basename(transcript)}`,
    `- 开始时间：${info.firstTs ? fmtTime(new Date(info.firstTs)) : '未知'}`,
    native ? `- 恢复命令：cd "${cwd}"; claude --resume ${key}`
           : `- 恢复方式：cd "${cwd}"; claude --resume，然后在列表里选这条记录`,
    '',
  ].join('\n');
}

function fmtTime(d) {
  const p = n => String(n).padStart(2, '0');
  return `${d.getFullYear()}-${p(d.getMonth() + 1)}-${p(d.getDate())} ${p(d.getHours())}:${p(d.getMinutes())}`;
}

const PROMPT = (body, overviewOld, scale, oldTitle) => `下面是一段用户与 AI 编程助手的对话记录。请用中文总结，严格按下面的格式输出，不要有额外文字。

篇幅按内容多少来定：${scale}。

【标题】用不超过 15 个字概括这个对话的主题，要能一眼看懂在做什么。${oldTitle
  ? `对话此前的标题是「${oldTitle}」。如果主题仍是同一件事，必须原样输出这个标题，不要改写；只有主题确实发生了明显转变时才换新的。`
  : '宁可是对话的主题，也不要照抄第一句话。'}
【做了什么】说清这段新增内容主要做了哪些事。
【结论】说清得出什么结论、产出什么文件或代码；没有明确结论就写"无"。
【决策】只写这段里做出的关键取舍及理由；没有就写"无"。
【关键词】5-8 个词，用顿号分隔，覆盖主题、技术名词、文件名，便于日后检索。
【概览】${overviewOld
  ? `下面是已有的整体概览，结合这段新增内容改写为覆盖整个对话的新概览，保持简练（一般 2-3 句，对话很长可到 4 句）。只输出概览正文：\n（旧概览）${overviewOld}`
  : '2-3 句话概括整个对话要解决什么问题、进展到哪。'}

对话记录：
${body}`;

// 按新增内容的多少决定篇幅，避免短对话写太长、长对话写不全
function lengthScale(chars) {
  if (chars < 1500) return '这段内容不多，每项 1 句即可，不要展开';
  if (chars < 8000) return '每项 1-2 句';
  if (chars < 30000) return '每项 2-3 句，可具体些';
  return '每项 3-5 句，这段内容很多，要把要点写全';
}

// 各平台、各安装方式的 claude 位置都试一遍；CONFIG.claudePath 可手动指定
function claudeExe() {
  if (CONFIG.claudePath && fs.existsSync(CONFIG.claudePath)) return CONFIG.claudePath;
  const candidates = [
    path.join(os.homedir(), '.local', 'bin', 'claude.exe'),
    path.join(os.homedir(), '.local', 'bin', 'claude'),
    path.join(os.homedir(), 'AppData', 'Roaming', 'npm', 'claude.cmd'),
    '/usr/local/bin/claude',
    '/opt/homebrew/bin/claude',
  ];
  return candidates.find(p => fs.existsSync(p))
    || (process.platform === 'win32' ? 'claude.cmd' : 'claude');
}

function callClaude(body, overviewOld, oldTitle) {
  const exe = claudeExe();
  const r = spawnSync(exe, ['-p', '--model', MODEL, '--no-session-persistence'], {
    input: PROMPT(body, overviewOld, lengthScale(body.length), oldTitle),
    encoding: 'utf8',
    cwd: STATE_DIR,                              // 中性目录，不加载项目的 CLAUDE.md
    env: { ...process.env, [GUARD]: '1' },
    timeout: 180000,
    windowsHide: true,
    shell: /\.(cmd|bat)$/i.test(exe),            // npm 装的 .cmd 包必须走 shell 才能启动
    maxBuffer: 10 * 1024 * 1024,
  });
  if (r.error || r.status !== 0) {
    log(`claude -p 失败 status=${r.status} err=${r.error} stderr=${(r.stderr || '').slice(0, 500)}`);
    return null;
  }
  const text = (r.stdout || '').trim();
  if (!text) return null;
  const grab = tag => {
    const m = text.match(new RegExp(`【${tag}】([\\s\\S]*?)(?=【(?:标题|做了什么|结论|决策|关键词|概览)】|$)`));
    return m ? m[1].trim() : '';
  };
  const did = grab('做了什么'), concl = grab('结论');
  if (!did && !concl) { log(`模型输出无法解析: ${text.slice(0, 300)}`); return null; }
  return {
    title: grab('标题'),
    did: did || '无',
    concl: concl || '无',
    decision: grab('决策'),
    keywords: grab('关键词'),
    overview: grab('概览'),
  };
}

main();
```

---

## 附录 B：工作原理

```
Claude Code 事件
   │
   ├── PreCompact（上下文即将压缩）──┐
   ├── SessionEnd（退出/登出/clear）─┤
   ├── /summary 手动命令 ────────────┤
   └── SessionStart（打开时）────────┤ 开场整理：补总结改名/合并/漏掉的记录，按开关清孤儿摘要
                                     ▼
                          hook 入口脚本（同步，<1s）
                                     │ 读 stdin 拿 session_id / transcript_path / cwd
                                     │ 立即 detached spawn 子进程，父进程退出
                                     ▼
                          后台 worker（异步，20~90s）
                                     │ 按文件路径加锁 → 找到这个文件的状态 → 从 lastUuid 之后读
                                     │ 已被别的摘要覆盖的片段直接复用，其余调 claude -p
                                     │ 写入 md / 改名 / 更新索引 / 存状态
                                     ▼
              ~/.claude/hooks/summary-state/<key>.json   文件路径 + anchor/lastUuid + 大小 + 文件名 + 标题
              <OUTPUT_DIR>/<日期>_<项目>_<标题>_<8位ID>.md
              <OUTPUT_DIR>/INDEX.md
```

**关键设计**：hook 入口只负责派发，绝不阻塞。压缩和退出都是用户在等的操作，hook 里跑 60 秒的模型调用会让终端卡住。

### 触发时机

| 事件 | 何时 | 段落标记 |
|---|---|---|
| `PreCompact` | 上下文自动/手动压缩前 | `自动压缩前` / `手动压缩前` |
| `SessionEnd` | 退出、登出、`/clear` | `退出时` / `登出时` / `/clear 时` |
| `SessionStart` | 打开 Claude Code | `补充总结`（只用于改名/合并/漏掉的记录，见第 6 节） |
| 手动命令 | 用户执行 `/summary` | `手动总结` |

**刻意不做的**：不在每次任务结束后总结。那样会写成流水账，文件迅速膨胀。

### 增量机制

状态文件记录已总结到的最后一条消息 uuid（`lastUuid`），每轮从它后面开始读。改名、合并后行号会变，uuid 不会，所以照样接得上。老版本的状态只有行号，第一次开场整理时会自动补上 uuid。同一段内容不会被总结两次。

### 标题稳定性

标题存在状态文件里，下一轮连同新增内容一起发给模型，并注明「主题没变就原样输出」。否则模型只看最新一段，会导致每轮都改名。

### 开场整理（补总结 + 孤儿清理）

`SessionStart` 派发一个独立后台进程（`--sweep-run`），依次：

1. 列出 `~/.claude/projects` 下所有项目目录第一层的 `.jsonl`
2. 老状态缺 `anchor` / `lastUuid` 的补上（原文件已删的，按会话 ID 去别的文件里找它的内容）
3. 原始记录不见了的摘要分三类：改名了 → 跟过去；内容在待总结文件里 → 先留着；都不是 → `DELETE_WITH_TRANSCRIPT` 为真时删
4. 补总结最多 `SCAN_LIMIT` 个文件（改名的优先，其余从新到旧）
5. 补过总结就再检查一轮，把刚被复用掉的旧摘要删掉

**为什么不用定时任务**：Claude Code 没有常驻进程。装个系统计划任务是另一套要维护、要排障的东西，而用户每次打开 Claude Code 本来就会触发 `SessionStart` —— 顺势扫一遍就够，不需要等待期，也不需要在后台一直挂着。

**为什么 `SessionStart` 放在 `transcript_path` 检查之前**：开场事件不一定带这个字段，先检查就会直接 return，整理永远轮不到执行。

---

## 附录 C：踩坑清单

安装或排查时对照这张表。

| # | 坑 | 症状 | 解法 |
|---|---|---|---|
| 1 | `cleanupPeriodDays` 默认 30 天 | 原始 jsonl 被删，摘要里的链接全废 | 设成 3650，**需重启生效** |
| 2 | Windows 管道带 UTF-8 BOM | **hook 静默失效，日志里一条记录都没有** | `readStdin()` 里 `.replace(/^\uFEFF/, '')`，解析失败必须写日志 |
| 3 | 传了 `--tools ''` | PowerShell 丢弃空参数，`claude -p` 傻等 stdin 直到 ETIMEDOUT | 不要传这个参数 |
| 4 | 标签剥离正则写宽 | 对话里的 HTML / JSX / 代码被整段删掉 | 只匹配已知注入标签，见 `extractText` |
| 5 | 会话没发消息就退出 | 日志刷满 `ENOENT` 堆栈 | 开头 `fs.existsSync` 检查后安静跳过 |
| 6 | 变量先用后定义 | `ReferenceError: Cannot access 'out' before initialization` | 先读旧文件 → 调模型 → 最后算文件名 |
| 7 | 压缩和退出同时触发 | 同一段被总结两次 | 按文件路径加锁（`file-<hash>.lock`）排队，30 分钟的陈旧锁自动清除 |
| 8 | 内容太少也写 | 堆出一串「本轮无变化」 | `MIN_CHARS = 80` |
| 9 | 涉及文件混入摘要自身 | 列表越滚越乱 | `path.resolve(p).startsWith(path.resolve(SUMMARY_DIR))` 过滤 |
| 10 | 子进程递归触发 hook | 无限套娃 | 环境变量 `CC_SUMMARY_CHILD` 拦住 |
| 11 | 整体覆盖 settings.json | 用户的模型配置、env、权限全丢 | 读 → 备份 → 合并 → 写回 → 复查 |
| 12 | `SessionStart` 里先检查 `transcript_path` | 开场事件没这个字段，清理永远轮不到执行 | 清理逻辑放在这个检查**之前** |
| 13 | 按文件名删摘要 | 把总结目录里手写的笔记一起删了 | 只删 state 登记过、正文含完整 UUID 的 `.md` |
| 14 | 原始记录目录读不到也照删 | 环境异常时清空整个总结目录 | 渐进读取失败就整体放弃，一条 jsonl 都扫不到也放弃 |
| 15 | 按文件名里的会话 ID 判断记录在不在 | 手动改了 `.jsonl` 的名字，摘要被当成孤儿删掉；`fork6.jsonl` 这类文件永远不被总结 | 按文件内容认：第一条消息 uuid + 已总结到的 uuid，见第 6 节 |
| 16 | 合并文件从头重新总结 | 几 MB 的合并文件只能截头尾，已有的好摘要白白丢掉 | 片段对得上已有摘要就直接复用，只总结新内容 |
| 17 | 删了被合并的原文件就立刻删它的摘要 | 合并文件还没总结，内容的摘要就没了 | 内容在待总结文件里时先保留，复用后再删 |

---

## 附录 D：跨平台差异

| 项 | Windows | macOS / Linux |
|---|---|---|
| `claude` 路径 | `~/.local/bin/claude.exe` 或 `~/AppData/Roaming/npm/claude.cmd` | `/usr/local/bin/claude`、`/opt/homebrew/bin/claude` |
| `.cmd` 包装 | 需要 `shell: true` | 不适用 |
| 路径分隔符 | JSON 里 `\` 要写成 `\\` | `/` 直接用 |
| 看日志 | `type %USERPROFILE%\.claude\hooks\summary-state\summarize.log` | `cat ~/.claude/hooks/summary-state/summarize.log` |
| 后台窗口 | `windowsHide: true` 避免闪黑框 | 忽略该参数 |

project 目录的转义规则两端一致：把 cwd 里所有非字母数字字符替换成 `-`。
例如 `D:\ai\agent\cc\EverydayConversation` → `D--ai-agent-cc-EverydayConversation`。
