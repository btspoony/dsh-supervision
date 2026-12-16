![preview](https://raw.githubusercontent.com/btspoony/dsh-supervision/main/docs/preview.zh.svg)

# dsh-supervision

[English](README.md) | [中文](README.zh-CN.md)

[![npm](https://img.shields.io/npm/dt/dsh-supervision)](https://www.npmjs.com/package/dsh-supervision)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](package.json)
![node](https://img.shields.io/badge/node-%3E%3D22-339933.svg)
![DSH](https://img.shields.io/badge/DSH-0.3.0--rc.3-4B32C3.svg)

**把运行中的 DSH 会话桥接到任意终端 supervisor 上——状态可见，指令可发。** 插件就装在你已经在运行的那个 `dsh web` 进程里：[**OSC 7501**](https://www.superlogical.com/rex/docs/build/program-status) 记录写到终端上，操作者输入回到同一个会话。herdr-core（`hc`）是受支持的一种 supervisor，也是参考实现；只要能从 PTY 读到 OSC 7501、又能往那个 PTY 的 stdin 写行，任何 supervisor 都可以。

## 你能得到什么

- **每个会话一条状态记录。**被桥接的会话是**根记录**，同一进程里其他存活会话作为带 `id=` 的**子记录**随它上报；状态取 `idle` / `working` / `done` / `blocked` / `error`，每次变化整条替换，不会留下增量补丁。
- **操作者输入被送回会话。**中途 steer 一轮、取消本轮、`/status`、`/new`、`/attach`，以及 `/approve` / `/reject` 应答挂起的工具审批——都在终端里完成。
- **审批不再只活在另一个界面里。**挂起的提问变成根记录上的 `blocked · kind=permission`，在终端里结掉；GUI 一目了然——侧边栏条目带环、输入区被盖住——唯一的「Unlock」按钮负责把会话拿回来。

## 能搭配哪些 supervisor

| Supervisor | 连接方式 | 需要什么 |
|---|---|---|
| herdr-core（`hc`） | 进程内 tty，走它自己的 `HC_TERMINAL_ID`（宿主导出 `DSH_SUP_TERMINAL_ID` 时也可用）**并且**走控制套接口，让 `dsh-sup` 跑在它的 PTY 里；两条通路同时可用 | 被监督的终端里有一个 `dsh web`，外加任意 PTY |
| 任何读 OSC 7501 的 supervisor | 控制套接口 + 把它自己的 PTY 交给 `dsh-sup` | 能读到该 PTY 的 OSC 输出，并能往该 PTY 的 stdin 写行 |
| 另一种想用进程内模式的 supervisor | 设置 `DSH_SUP_TERMINAL_ID` | 这个变量只被本包读取、从不写入；任何 supervisor 都可以设置它 |
| 只开 GUI 的 `dsh web` | 不需要任何东西 | 插件只暴露一个不干活的套接口，别的什么都没有 |

## 快速开始

### 安装

**插件页面**——在 DeepSeek Harness 里打开 Plugins 页面，点「Add plugin」，填 `dsh-supervision` 安装，然后按宿主提示重启。GUI 写入 `web` profile，与下面命令的目标是同一个。

**命令行**——脚本化安装用：

```sh
dsh plugin --profile web add dsh-supervision   # the plugin, into the web profile
npm i -g dsh-sup                               # the forwarder, for the supervisor's PTY
```

`dsh-sup` 是单独的包，因为它以独立程序的身份跑在 supervisor 的 PTY 里。要固定版本就加 `@<version>`。

### 给 supervisor 侧 agent 的提示词

下面这段给控制 supervisor 终端的 agent：装上匹配的转发器、读懂手册，并把学到的东西留给后续会话：

```text
先读出已装插件的版本：`dsh plugin --profile web list` 会打印 `dsh-supervision@<版本>`，若该行是 `link:` 就读那个路径 `package.json` 里的 `version`。若 `dsh` 命令不存在，或列表里没有 `dsh-supervision`（桌面版 DSH 没有 CLI），就问我是否安装转发器，我同意后跑 `npm i -g dsh-sup@latest`——装最新的，不再追问版本。否则跑 `dsh-sup --version`：命令不存在，或打印的不是那个逐字相同的字符串，就把结果说出来，经我同意后再装 `npm i -g dsh-sup@<插件版本>`。接着用 `dsh-sup --skill` 通读手册，以它为准：把转发器怎么用——版本耦合、安装与升级、以及手册里那些会话操作——记进你 supervisor 工作用的 skill、memory 或 AGENTS.md。现在不要新建或 attach 会话，这一步只是先弄懂怎么用。
```

### 连接会话

```sh
dsh-sup                                  # create a session in the dsh-sup process's directory
dsh-sup --cwd ~/work/project             # create it elsewhere (resolved here, then sent absolute)
dsh-sup attach session-abc123            # attach an existing session (or: dsh-sup session-abc123)
dsh-sup --pid 4711 new                   # pick the backend when several dsh web processes run
dsh-sup list                             # list every session on every live backend
```

`list` 对每个存活后端打印一张表，不建立任何桥接。它回答的是侧边栏分组所用的同一份账目——各工作区自己拥有的会话：持久化过的会话即使当前没有加载 agent 也会列出（`LIVE no`），而已归档的会话与不属于任何工作区的会话（子代理日志、已折叠的历史）都不列出。空白会话（从未有过 turn）同样不列：侧边栏只在它被选中时才显示，列出它等于给出一个打不开的 id——发一行输入它就会同时出现在两边。唯一的例外是已归档会话：正被桥接持有时仍会列出。`PID` 列标明该行来自哪个 `dsh web` 进程，多后端时也能对得上：

```text
SESSION            PID    CWD                LIVE  BRIDGED
session-4f2a…      4711   /Users/me/work     yes   -
```

后端通过 `$DSH_HOME/supervision` 发现（`DSH_HOME` 未设置时是 `~/.dsh/supervision`）。建立桥接恰好需要一个存活后端；有多个时拒绝信息会列出每个候选的 `pid` 与套接口，用 `--pid` 选定一个。`--cwd` 只对 `new` 和 `list` 生效；`list` 不带它时列出全部会话，CWD 列说明每个会话在哪个目录。

带 `--no-tui`，或 stdin/stdout 有一个不是终端时，桥接期间 stdin 仍走终端自己的行模式——插件从不进入 raw 模式——因此 `Ctrl+C`、`Ctrl+Z`、`Ctrl+\`、输入回显与行编辑都和没装插件时一样。`Ctrl+S`/`Ctrl+Q` 仍由终端驱动做流控：走 `/dev/tty` 时终端暂停会让桥接记录进入有序队列，不阻塞宿主，恢复后照常写出；没有控制终端而退回 stdout 时仍是同步写，暂停仍会卡住它。操作者的输入按行读取，回车后生效；行规程会按 `MAX_CANON` 限制单行长度（Linux 4 KB、macOS 1 KB），超长的粘贴到达 agent 时会被截断。在终端里 attach 时会打开全屏的[交互面](#交互面)；stdout 被重定向时仍只输出纯行（见[如何上报](#如何上报)）。

**空会话不会出现在 Web UI 列表。** 这里创建的会话已经挂到对应项目，但 DSH 侧边栏只列出发过第一条消息的会话；在那之前它只存在于 `dsh-sup list` 与桥接上，项目下没有条目。从终端发一行（或 attach 后 steer）它就会出现。

### 交互面

stdin 与 stdout 都是终端时，attach 打开全屏交互面而不是逐行追加：对话放在可滚动的 transcript 视口里，下面是多行编辑器，最下面一行状态栏显示会话 id、状态与 turn。turn 只在插件 `echo` 配置打开时显示：echo 关闭后 `welcome` 之后没有任何帧携带轮次，状态栏因此靠 OSC 记录维持状态（`programStatus` 打开时）、不再显示 turn，而不是把数字冻在那里。`programStatus` 关闭后 OSC 记录不再到达，状态就停在 attach 时上报的值——冻结但仍然显示；echo 关闭时略去的只是轮次。桥接转发过的内容都留在 transcript 中，向上滚动就能看全。attach 期间交互面占用终端的备用屏：不写终端回滚缓冲，历史就是 TUI 自己的视口；结束 attach 时最后一帧会打回正常屏幕。

| 按键 | 作用 |
|---|---|
| `Enter` | 把编辑器内容作为一行操作者输入发出 |
| `Shift+Enter` | 在编辑器中换行，前提是终端能上报该修饰键（modifyOtherKeys 或 Kitty 键盘协议）；否则它和 `Enter` 一样提交 |
| `Ctrl+C` | 清空已输入内容；编辑器为空时给出提示，1.5 秒内再按一次退出 attach |
| `Esc` | 有补全菜单打开时先关闭菜单；没有菜单时发送 `/cancel`，结束当前 turn 但不退出 attach |
| `Ctrl+D` | 退出 attach，先恢复终端 |
| `PageUp` / `PageDown` | transcript 上下翻一页 |
| `↑` / `↓` | 编辑器为空时上下滚一行 |
| `Home` / `End` | 跳到最早一行 / 回到最新（编辑器为空时） |

向上滚动后，最后一行会显示 `↓ N new`，统计期间新到的条目；滚回底部就恢复跟随。界面的绘制使用 [`@earendil-works/pi-tui`](https://github.com/earendil-works/pi)。

交互面带配色，输入与输出一眼可分：操作者的输入是带 `❯` gutter 的着色块，助手正文按 Markdown 渲染（标题、列表、行内代码、带边框的代码块），工具调用是着色的状态行（`⏳` 等待、`✔` 成功、`✘` 失败）加一行暗色详情，系统与 echo 行为暗色，状态栏是反色整行、状态带颜色，编辑器用强调色描边。设置了 `NO_COLOR`、stdout 不是终端、或 `TERM=dumb` 时布局不变但不输出颜色，抓取下来的输出依然干净。配色只改变这些行的外观，不改变上表的按键，也不改变重定向 stdout 收到的字节。

`--no-tui` 在终端上也保留只追加的行模式表面；stdout 被重定向时永远走行模式，所以 `dsh-sup … | tee log` 写出的文件依然干净。

**未验证的平台。** Windows 终端（ConPTY）与 tmux 尚未验证：全屏交互面还没有在那里跑过。真去跑时先查三件事——每条退出路径（`Ctrl+D`、`/q`、后端断开）都能恢复备用屏；终端会上报交互面认识的键盘协议（modifyOtherKeys 或 Kitty 协议，决定 `Shift+Enter` 的行为）；pane 里有桥接能打开的 `/dev/tty`，没有的话只有套接口面挂载，原因写到 stderr。

**补全。** attach 建立后插件会发来一条 `catalog` 帧，携带该会话的 skills 与已注册的宿主命令；编辑器据此生成菜单：输入 `/` 列出全部条目，输入 `/skill:` 收敛为该会话的 skills（形如 `/skill:<name>`，直接打裸名字也能模糊匹配），按 Tab 把选中项补进编辑器，按回车则接受并立刻发送。菜单先列 skills，再列桥接能够执行的宿主命令，最后是 forwarder 自己的退出命令。本地动词优先：宿主命令若与 `/cancel`、`/status`、`/new`、`/attach`、`/approve`、`/reject`、`/answer`、裸 `/skill`、`/y`、`/n` 或退出命令同名，就不会出现在菜单里；输入该名字执行的是本地含义。唯一的例外是裸 `/skill`：它保留给 skill 菜单，输入会得到 `unknown command /skill`。像 `/compact` 这样的宿主命令会在进程内对当前会话执行，结果以一条 echo 回到终端——命令自己的结果文本，或它没有文本时的 `/<name>: ok`。多行结果会保留换行：命令写了几行，终端就按原样显示几行。它不会给模型发消息；会话日志仍会记录 `command/run` 和 `command/done`，web 视图可以看到。catalog 帧只作为界面输入——不会写到 stdout 或 `/dev/tty`，行模式直接忽略它。装了 `fd` 时，`@file` 补全以会话目录为基准。`/skill:<name>` 会被改写为 `/<name>`（并带上名字之后的词）作为一条用户消息 steer 出去，由宿主注入渲染好的 skill 正文，行为与 web 输入框一致。未知或不允许用户调用的名字会得到 `skill not found: <name>`。已知限制：桥接不传附件；命令生命周期（`command/run`/`command/done`）不会镜像到终端，echo 行就是全部报告。

**退出。** `/q`、`/quit`、`/exit`、`/bye`——单独一行、全小写、后面不带参数——在两种界面（TUI 与 `--no-tui`）都能退出 attach：转发器发出 `bye`、恢复终端并以 0 退出，且它们不会被转发给会话，不会留下挂起的模型请求。转发器还会把它们追加到 `/`
菜单末尾并标注 `leave dsh-sup (local)`，因此退出方式不依赖宿主 catalog 提供了
什么。TUI 里 `Ctrl+D` 仍然直接退出，`Esc` 先关闭已打开的补全菜单、没有菜单时才取消当前 turn，`Ctrl+C` 清空编辑器；编辑器为空时显示 `Ctrl+C again to exit`，1.5 秒内再按一次即退出，按其他任何键会重置这个窗口。`/q now`、`/quiet` 属于普通输入；行尾空格会被忽略，
所以从菜单里接受该条目再回车同样能退出。

### 应答审批

挂起的提问带六位十六进制 id；先问会话现在处于什么状态，再按 id 应答：

```text
/status
session=session-4f2a… state=blocked turn=3 asks=3f9ac1

/approve 3f9ac1
[ask 3f9ac1] bash → allowed-once (source=supervisor)
```

`/y` 与 `/n` 应答唯一挂起的提问；挂起不止一个时它们会拒绝，并要求你指名。有提问挂起期间，`/new` 与 `/attach` 会被拒绝；提问方撤回时，提问以 `cancelled` 结掉。

### 应答 agent 提问

`ask_user_question` 的提问也会到达监督方：卡片带着编号选项进入 transcript，根记录变成 `blocked:kind=question`，`msg=question: … [ask <id> /answer <id> N]`。按提问 id 逐题作答：

```text
/answer 3f9ac1 db=2 why=because
[ask 3f9ac1] question -> answered (source=supervisor)
```

每个问题一个 token：`q1=2` 选第 2 项，`q1=1,3` 选两项，`q1=-` 跳过，其他值作为自由文本——首个 token 之后的词会并入该值，所以 `q1=two words` 是一个自定义答案。只有一个问题时可以省略问题 id，整行剩余内容都是该值（`/answer 3f9ac1 我的 想法`）。全屏交互面里不需要手打这行：打开的提问用键盘在面板里选（见下），自由文本走 `Other` 行——形如选项号（`2`、`1,3`、`-`）或带 `token=` 的文本会被拒绝并给出提示，不会发出去。手打的 `/answer` 语法仍然有效，但只在这些地方：wire 直发、herdr-core HUD（`hc send <terminal> "/answer <id> 2"`），以及 line 模式（`--no-tui` 或 stdout 非 TTY）——它是那里唯一的路径；全屏交互面本身是键盘驱动的（见下）。提问方撤回或桥接断开时，所有问题按跳过结掉并关闭卡片。

全屏交互面里，提问打开时编辑器会被答题面板替换：一次一题，`↑`/`↓`（或 `j`/`k`）移动，`Enter` 选中，`1`–`9` 直接按序号选，`Space` 勾选多选题的选项并在 `Done` 行按 `Enter` 提交。`Other (type your own)` 把编辑器还给你输入自由文本，`Skip` 以 `-` 跳过该题，`Esc` 跳过整个提问。答完最后一题时，socket 上恰好发出一条 `/answer <ask> <qid>=<value> ...` ——这条 wire 语法在面板之外（line 模式、wire 直发、herdr-core HUD）仍然有效。

### 把会话拿回来

只要会话处于桥接状态，GUI 会在侧边栏和输入区两处标明。侧边栏里该会话的条目带上贴合自身圆角的 3px 蓝色描边和浅蓝色半透明填充（rgba(127, 174, 255, 0.30)），右缘是一枚更宽、贯穿行高、内含鲸尾动画的蓝色胶囊，不会被误当成可以随手输入的会话。点进去后整个输入区（编辑器和工具栏）会被蓝边、浅蓝半透明（rgba(127, 174, 255, 0.30)）的面板盖住：编辑器被置为 `inert`，鼠标点不进去、已经聚焦的光标也打不了字。框顶边沿上方挂着一枚蓝色文案 tab，引用发货的英文文案——"This chat is supervised from elsewhere — the input box is locked"（「此会话已被接管，输入框已锁定」，经宿主语言服务提供中英双语）；左下角融着一枚带白色鲸尾的「已接管」徽标；唯一的「Unlock（解锁）」按钮发起回收，只有确认释放成功才会撤掉遮罩，被拒绝的解锁会保留遮罩。宿主输入区没有 `[data-composer-card]` 包裹时，只有编辑器会被置为 `inert`；工具栏保持可用，以免冻结整个页面容器。桥接被丢弃，监督方收到清除记录，`dsh-sup` 转发器以 `0` 退出。

### 给 agent 的技能

插件自带 `use-dsh-supervision` 技能：被监督会话里的 agent 因此知道需要同版本的 `dsh-sup` 转发器，会用 `dsh-sup --version` 核对，并在用户同意后才提出安装。`dsh-sup --skill` 会打印转发器的完整手册。

## 如何上报

一个 `dsh web` 进程拥有一棵会话树，插件挂在其中，开控制套接口；当进程本身跑在被监督的终端里时，再叠加一条进程内 tty 通路。

```text
dsh web (the process you already run)
└── dsh-supervision plugin
      ├── control socket   $DSH_HOME/supervision/<pid>-<8hex>.sock   (0600)
      │     └── dsh-sup in the supervisor's PTY ── OSC 7501 + echo + mirror lines ──▶ supervisor (reads OSC 7501)
      └── in-process tty   (added when DSH_SUP_TERMINAL_ID or HC_TERMINAL_ID is set)
            └── OSC 7501 records and mirror lines written to this process's own /dev/tty
```

**挂载规则。**插件总是先把套接口发现面打开——监听器、`0600` 套接口，以及指向它的 `<pid>-<8hex>.json` 注册表条目——这样转发器才有东西可连。效果层（会话监听、OSC 上报、echo 行、stdin 处理）按桥接打开，"有一条桥接"和"有转发器已连接"是同一件事。因此一个只开 GUI 的 `dsh web` 只暴露一个不干活的套接口，别的什么都没有。当 `DSH_SUP_TERMINAL_ID` 非空（或 herdr-core 的 `HC_TERMINAL_ID` 非空）时，进程所在的终端也是一条通路：同样的记录写到自己的 `/dev/tty`，套接口仍然为别处的 `dsh-sup` 开着。这条通路在启动时不绑定任何会话——启动 `dsh web` 不是接管，在这个终端里显式输入 `/new` 或 `/attach <id>` 才算接管。一个会话在两条通路上仍只有一条桥接，第二个认领者会收到 `busy`。如果终端打不开——既没有 `/dev/tty`、stdout 也不是 TTY，或者 stdin 不是终端——插件把原因写到 stderr，并保留套接口这条路。

**对话输出。**桥接也会把对话本身转发出来。一条 `mirror` 帧携带一个条目——操作者的一句话、一条助手回复（适配器上报了 token 用量时才多一行 `⟦↑in ↓out⟧`）、或一次工具调用——转发器按人看的形态呈现它：行模式下是只追加的行（无颜色、无 markdown、无 spinner、不切备用屏，写出的行从不重写），全屏 attach 下则画进 transcript 视口。attach 会先把该会话持久化日志中最近 200 个条目当作普通 `mirror` 帧回放，被截断（`history: showing last 200 items`）或日志读不到时用一行 `echo` 说明。OSC 7501 记录照旧写到 `/dev/tty`，真正的 supervisor 读的仍是这个机器面；行模式输出写到 stdout，且只在 stdout 是 TTY 时写，所以 `dsh-sup … | tee log` 写出的文件依然干净，而全屏交互面只在 stdin 与 stdout 都是终端时才有。`echo` 行只去一个去处：行模式下操作者有 TTY 时是 stdout，全屏 attach 下是 transcript 视口，否则是 `/dev/tty`。mirror 块按终端自身宽度折行，每帧现读；stdout 被重定向时报不出宽度，此时进程内 mirror 退回协议默认的 100 列，即使 `/dev/tty` 是真实面也一样。

```text
❯ 把 mirror 实现出来
· 每个 step 只有一条 assistant/message，没有增量可流。
mirror 打印的是写好的整块，一次一行。
⟦↑1,234 ↓340 R900⟧
⏳ bash: 列出 protocol 包
✔ bash: 列出 protocol 包 ⟦12ms⟧
  └─ packages/protocol/src
```

## 写给实现者与 agent

这一半是写给实现者与编码 agent 的参考材料；只想使用的人可以跳到[链接](#链接)。

### 仓库地图

| 路径 | 内容 |
|---|---|
| `src/` | 插件本体，以及注入 GUI 的浏览器监督装饰（`src/client/`） |
| `packages/protocol` | OSC 7501 编码器与 NDJSON 帧 |
| `packages/cli` | `dsh-sup` 转发器 |
| `lib/` | 构建产物 |
| `docs/` | 图与图注 |
| `.agents/adr`、`.agents/knowledge` | 架构决策记录与架构/踩坑笔记 |
| `.changes/` | 发布片段 |
| `locale/` | 插件页面文案 |

### 监督协议

监督方需要的全部事实，都在这套线上：

**套接口与注册表。**每个 `dsh web` 进程一个 Unix 套接口，权限 `0600`，位于 `$DSH_HOME/supervision/<pid>-<8hex>.sock`，旁边是原子写入、同样 `0600` 的 `<pid>-<8hex>.json` 条目 `{proto, pid, socket, startedAt, dshVersion}`。一个会话只有一条桥接：第二个连接来认领时会被以 `error` 码 `busy` 拒绝并关闭。帧是 NDJSON，`PROTO` 为 `4`，单帧最大 64 KiB。

| 方向 | 帧 |
|---|---|
| 转发器 → 插件 | `hello`（`attach` 某会话、`new {cwd}`，或不带目标）、`line {text}`（按 stdin 的 `\r`、`\n` 或 `\r\n` 切行）、`list {cwd?}`、`bye` |
| 插件 → 转发器 | `welcome`、`osc {data}`、`echo {text}`、`mirror {item}`（`item.k` 为 `user`、`assistant` 或 `tool`）、`sessions {items}`、`catalog {skills, commands}`（菜单，由交互面认领）、`ask {id, questions}`（挂起的 agent 提问卡片；卡片退场时为 `ask {id, closed}`）、`error {code, message}`、`bye {reason}` |

`error.code` 取 `busy`、`unknown-session`、`create-failed`、`locked`、`protocol`、`internal` 之一。

**OSC 7501 输出。**每条记录写到 `/dev/tty`（stdout 是 TTY 时退而用它），supervisor 读的是那里。每次上报都整条替换旧记录，所以每个字段都要重述：

```text
ESC ] 7501 ; state=<idle|working|done|blocked|error>[ :id=<child id>][ :kind=<permission|question|auth>][ :app=<word>][ :title=<base64>][ :msg=<base64>] ST
```

清除是根记录用 `state=clear`、单条子记录用 `state=clear:id=<id>`。`kind` 只在 `blocked` 上合法。上限：整条序列小于 4096 字节，title 192 字节，`msg` 2048 字节，id 128 字节且按 `/` 分段、每段至多 32 字节（最多 8 段）。根词优先级为 `blocked` > `working` > `done` / `error` / `idle`。只要后代 subagent（`origin = subagent` 且谱系能追到被桥接会话）处于 `running`，或该会话拥有的后台 job 处于 `running` 或 `stopping`，根记录也保持 `working`——不只是它自己那轮还活着时——此时 `msg` 携带数量（`2 subagents · 1 job`）。当这类活动的身份（某个 family 的状态、label 或成员）5 分钟没有变化时，根记录回退到轮次得到的词，`msg` 变成 `activity stale: …`，并写一行同样的 echo；回退在该活动的身份改变时解除，而不是只要有事件到达就解除。这个回退是防子任务或 job 卡死的，所以运行超过 5 分钟且状态没有变化的 job 会被报成 `done`，直到它的身份发生变化。挂起的审批把根记录写成 `state=blocked:kind=permission`，`msg=<tool> <reason> [ask <id>]`；挂起的 agent 提问则是 `state=blocked:kind=question`，`msg=question: <question> [ask <id> /answer <id> N]`，两者同时挂起时审批优先。

**路由**，只在宿主挂载了 webserver 时提供：

| 路由 | 应答 |
|---|---|
| `GET /dsh-supervision/state` | `{"proto":1,"sessions":{"<session id>":{"bridged":true,"terminal":"…","pid":<n>,"since":<ms>,"asks":["<ask id>"]}}}`；其他方法 `405` |
| `POST /dsh-supervision/reclaim` | `content-type: application/json`，请求体 `{"session":"<id>"}` 且小于 4 KiB → `200 {"reclaimed":true}`；没有桥接持有该会话时 `409 {"reclaimed":false}`；其他 content type `415`，请求体不合法 `400` |

**监督方读到的 echo 行**，每条在其事实发生时写入：状态变化时 `[turn <n>] <state>`，`[ask <id>] <tool> parked (<session>)`，`[ask <id>] <tool> → <outcome> (source=supervisor|attached)`，`[ask <id>] question -> answered|skipped (source=supervisor|attached)`，上面那条 `/status` 应答，`refused: <n> ask(s) parked`，`new failed: …`，`attach failed: …`，host 命令的结果（命令自己的文本、`/<name>: ok` 或 `command failed: …`；超过帧上限的答案会被截断并以 ` … (truncated)` 结尾），`unknown command /<verb>`。一次性诊断也走同一个出口：`history unavailable: …`、`history: showing last <n> items`、`new superseded: …`、`no approval pending`、`<n> asks pending; name one`、`no ask <id>`、`skill not found: <name>`、`skill service unavailable`、`skill failed: …`、`activity unavailable: …` 与 `activity recovered`。`ask` 帧承载提问卡片本身，关闭帧让它退场；subagent/job 活动超出窗口时，那一行 `activity stale: …` 写在同一轮 publish 的 `[turn <n>] <state>` 行之前。

**`dsh-sup` 退出码：**`0` 正常 `bye`，`1` 后端丢失，`2` 用法错误或没有存活后端，`3` `busy`，`4` `locked`，`5` `create-failed`，`6` `protocol`（本进程拒发某帧，说明后端还活着）。

### 配置

六个键，全部由 `src/index.ts` 读取；形状不对会带着字段级问题被拒绝，不会半应用。

| 键 | 默认值 | 作用 |
|---|---|---|
| `enabled` | `true` | 是否挂载任何东西。`false` 是硬开关：没有套接口、没有路由、没有客户端装饰。 |
| `programStatus` | `true` | 是否发出 OSC 7501 上报。关掉后套接口只回答 `list`。 |
| `echo` | `true` | 是否把状态变化与审批决定镜像成 supervisor 读的 `echo` 行。关闭后 attach 交互面状态栏也不再显示 turn，因为轮次只在这类行上推进。 |
| `app` | `"dsh"` | 每条上报都要重述的程序名。 |
| `titleFrom` | `"cwd-basename"` | 根标题来源：`cwd-basename`、`session-title` 或 `none`。 |
| `socketDir` | `$DSH_HOME/supervision` | 注册表与套接口目录。 |

它读取的环境变量：

| 变量 | 读取方 | 作用 |
|---|---|---|
| `DSH_HOME` | 插件与 `dsh-sup` | 注册表目录的基路径，默认 `~/.dsh`。 |
| `DSH_SUP_TERMINAL_ID` | 插件 | 非空 ⇒ 额外叠加一条进程内 tty 通路；控制套接口与注册表照常打开。 |
| `DSH_SUP_TERMINAL_NAME` | 插件 | 状态路由上报的 supervisor 标签，默认 `dsh-sup`。 |
| `HC_TERMINAL_ID` | 插件 | herdr-core 兼容：同一条通路，仅在 `DSH_SUP_TERMINAL_ID` 未设置或为空时读取。 |
| `HC_TERMINAL_NAME` | 插件 | herdr-core 兼容：标签，仅在 `DSH_SUP_TERMINAL_NAME` 未设置或为空时读取。 |

两个 `DSH_SUP_*` 变量及其 `HC_*` 兼容变量都只被本包读取、从不写入。

### 不变量

改动不能破坏这些：

1. **一个会话一条桥接。**第二个认领者拿到 `busy` 并被断开；套接口与进程内 tty 可以同时分别桥接不同会话，但同一会话在两条通路上仍只有一条桥接。
2. **一条记录整体替换。**每次上报都要重述每个字段，清除也一样；没有增量更新。
3. **挂起的审批压过正在跑的一轮。**根词优先级 `blocked` > `working` > `done` / `error` / `idle`。
4. **卸载先结账。**桥接离开、回收、插件卸载或提问方撤回时，每个挂起的提问都以 `cancelled` 结掉——失败关闭，绝不留下悬挂。
5. **终端变量只读。**进程内通路与它的标签由环境选择，不由配置选择；本包从不写这些变量。
6. **上限是硬限制。**整条 OSC 7501 序列 < 4096 字节，title 192 字节，`msg` 2048 字节，id 128 字节（按 `/` 分段，每段 ≤32 字节，最多 8 段）；单帧 64 KiB。

## 链接

| 文档 | 内容 |
|---|---|
| [CHANGELOG.md](CHANGELOG.md) | 已发布的变更 |

## 许可证

以 **MIT** 许可证发布——以 [package.json](package.json) 里的 `license` 字段为准。
