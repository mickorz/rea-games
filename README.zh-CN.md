<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/erkamyaman/rea-games/main/docs/brand/logo-dark.svg">
    <img src="https://raw.githubusercontent.com/erkamyaman/rea-games/main/docs/brand/logo-light.svg" width="400" alt="rea-games">
  </picture>
</p>

<p align="center"><sub>来自土耳其 🇹🇷，作者 <a href="https://github.com/erkamyaman">erKam Yaman</a> · <a href="https://github.com/sponsors/erkamyaman">❤️ Sponsor me</a> · <a href="#sponsors">Sponsors</a> · <a href="LICENSE">MIT</a><br>赞助方 <a href="https://coderabbit.link/er-kam"><img src="https://raw.githubusercontent.com/erkamyaman/rea-games/main/docs/assets/brands/coderabbit.png" width="22" height="22" align="absmiddle" alt=""> <b>CodeRabbit</b></a></sub></p>

<p align="center">同系列作品：<a href="https://github.com/erkamyaman/rust-anything"><b>rust-anything</b></a>，把你的应用用 Rust 重写，并证明行为与原来一致。</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/erkamyaman/rea-games/main/docs/assets/2048.gif" alt="原版 2048 与复刻版并排对比，相同操作，每一帧棋盘完全一致" width="820">
  <br><sub>原版 2048（左）与复刻版（右）：相同操作、相同随机数，每一步棋盘都完全一致。</sub>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/erkamyaman/rea-games/main/docs/assets/dino.gif" alt="Chrome 小恐龙原版与复刻版并排对比，相同输入，每一帧状态完全一致" width="820">
  <br><sub>Chrome 小恐龙：1,800 步、23 个障碍、一只翼龙，然后撞死。障碍位置、恐龙高度、撞死时机与得分，每一步都对得上。</sub>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/erkamyaman/rea-games/main/docs/assets/canvas-bird.gif" alt="原版 Canvas Bird 与复刻版并排对比，每一帧的每一次绘制调用都完全一致" width="760">
  <br><sub>Canvas Bird：原版状态是私有的，改为比较绘制调用：全部 1,140 步一致。</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-555" alt="MIT license">
  <img src="https://img.shields.io/badge/games-6-2563EB" alt="6 games">
  <img src="https://img.shields.io/badge/recorded%20inputs-667%2C561-E2862A" alt="667,561 recorded inputs">
  <img src="https://img.shields.io/badge/runs%20in-Claude%20Code%20·%20Codex-6E40C9" alt="Runs in Claude Code and Codex">
</p>

同属一个家族：[rea](https://github.com/morluto/rea) 拆解软件，[rea-video](https://github.com/JuneYaooo/rea-video)
对视频做同样的事，[craft-anything](https://github.com/storytold/craft-anything) 复刻应用，
[rust-anything](https://github.com/erkamyaman/rust-anything) 证明 Rust 重写行为一致。
**rea-games 对游戏做这件事。**

## 玩复刻版

浏览器直接玩，无需安装：**[erkamyaman.github.io/rea-games](https://erkamyaman.github.io/rea-games/)**

每款游戏都由行为规格（`GAME.md`）写成，自带美术，并通过录制验证。

| 游戏 | 原版 | 试玩 | 验证 |
|---|---|---|---|
| 2048 | [gabrielecirulli/2048](https://github.com/gabrielecirulli/2048)，MIT | [试玩](https://erkamyaman.github.io/rea-games/play/2048.html) | 19 个用例、24,044 条输入：web、Godot 与 Rust（Bevy）移植 |
| Dino | Chrome 离线小恐龙（[副本](https://github.com/wayou/t-rex-runner)，BSD-3） | [试玩](https://erkamyaman.github.io/rea-games/play/dino.html) | 29 个用例、63,000 帧：web、Godot 与 Rust（Bevy）移植 |
| Canvas Bird | [giotiskl/Canvas-Bird](https://github.com/giotiskl/Canvas-Bird)，MIT | [试玩](https://erkamyaman.github.io/rea-games/play/canvas-bird.html) | 30 个用例、68,409 帧：web、Godot 与 Rust（Bevy）移植 |
| Blocks（俄罗斯方块） | [jakesgordon/javascript-tetris](https://github.com/jakesgordon/javascript-tetris)，MIT | [试玩](https://erkamyaman.github.io/rea-games/play/blocks.html) | 36 个用例、104,208 帧：web、Godot 与 Rust（Bevy）移植 |
| Bricks（打砖块） | [jakesgordon/javascript-breakout](https://github.com/jakesgordon/javascript-breakout)，MIT | [试玩](https://erkamyaman.github.io/rea-games/play/bricks.html) | 37 个用例、209,600 步：web 移植 |
| Paddles（双拍打球） | [jakesgordon/javascript-pong](https://github.com/jakesgordon/javascript-pong)，MIT | [试玩](https://erkamyaman.github.io/rea-games/play/paddles.html) | 19 个用例、198,300 步：web 移植 |
| Mines（扫雷） | [Joeynoh/HTML5-Minesweeper](https://github.com/Joeynoh/HTML5-Minesweeper)，MIT | [试玩](https://erkamyaman.github.io/rea-games/play/mines.html) | 14 个用例、628 条输入：web 移植 |

## 工作原理

```
original game ──(fake clock, seeded random numbers)──> cases/*.json   inputs + every random number + state after each step
                                                                          │
GAME.md  (what the recording shows)  ──> your port, in any engine  ──> rea-games verify  ──> identical, or the first difference
```

1. **录制。** 原版不作修改直接运行。它的时钟和 `Math.random` 从外部被替换，因此一次运行可以重复。它抽到的每个随机数都被保存下来（"磁带"），连同输入和每一步之后的游戏状态。
2. **规格。** `GAME.md` 写明规则、一帧内的操作顺序、各种常量、怪癖（包括原版的 bug）以及没有建模的部分。
3. **移植。** 任何从 stdin 读取消费用例、输出 `{trace, tapeUsed}` 的程序都是移植：JavaScript、Rust、Godot 无头运行、C#。
4. **验证。** 每一条录制状态都必须完全一致，移植必须恰好使用录制下来的随机数。第一个差异会被打印出来，并给出路径。

```
$ node bin/rea-games.mjs verify all
2048 / web          => 19/19 cases identical, 24044 inputs
2048 / bevy         => 19/19 cases identical, 24044 inputs
2048 / godot        => 19/19 cases identical, 24044 inputs
canvas-bird / web   => 30/30 cases identical, 68409 inputs
canvas-bird / godot => 30/30 cases identical, 68409 inputs
canvas-bird / bevy  => 30/30 cases identical, 68409 inputs
dino / web          => 29/29 cases identical, 63000 inputs
dino / godot        => 29/29 cases identical, 63000 inputs
dino / bevy         => 29/29 cases identical, 63000 inputs
blocks / web        => 36/36 cases identical, 104208 inputs
blocks / godot      => 36/36 cases identical, 104208 inputs
blocks / bevy       => 36/36 cases identical, 104208 inputs
bricks / web        => 37/37 cases identical, 209600 inputs
paddles / web       => 19/19 cases identical, 198300 inputs
mines / web         => 14/14 cases identical, 628 inputs
```

无法失败的验证什么也证明不了，所以每个移植都被故意弄坏过（改一个常量、一个碰撞偏移、一个时机闸门、一个生成间隔系数）：`verify` 每次都会失败，例如把 Canvas Bird 的 30 fps 闸门改掉后 30 个用例只剩 5 个通过，把 2048 的生成概率从 0.9 改成 0.8 后 19 个只剩 3 个。

## 配合 Agent 使用

```
claude plugin marketplace add erkamyaman/rea-games
claude plugin install rea-games@rea-games
```

同一个插件也列在 `.agents/plugins/marketplace.json` 里，供使用该市场格式的 Agent 使用（例如 Codex：`codex plugin marketplace add erkamyaman/rea-games`，然后 `codex plugin add rea-games@rea-games`）。

然后：*"rea this game: <开源游戏链接>, 在 Godot 里复刻。"* 技能（`skills/rea-games/SKILL.md`）会跑完上面的循环：录制、写规格、构建移植、验证，并报告没能覆盖的部分。

或者手动：

```
node bin/rea-games.mjs list
node bin/rea-games.mjs new my-game        # scaffold games/my-game
node bin/rea-games.mjs record my-game     # run the original, write the cases
node bin/rea-games.mjs verify my-game --port web
node bin/rea-games.mjs pack all           # gzip the cases for git
```

需要 Node 22。浏览器游戏还需要带 Chromium 的 Playwright（`npm install --no-save playwright && npx playwright install chromium`）；如果 Playwright 装在仓库之外，把 `PLAYWRIGHT_PATH` 指向它的 playwright 目录（在录制命令前 `export PLAYWRIGHT_PATH=/usr/local/lib/node_modules/playwright`）。Rust 移植需要 `cargo`，Godot 移植需要 Godot 4.4 可执行文件（`REA_GODOT=/path/to/godot`）。

## 引擎

| 目标 | 状态 |
|---|---|
| Web（canvas，单 HTML 文件，适配移动端） | 全部游戏（2048、Dino、Canvas Bird、Blocks、Bricks、Paddles、Mines），已验证 |
| Rust / Bevy | 2048、Dino、Canvas Bird 和 Blocks 有 Bevy 工程（`dino-core` 逻辑经 `dino-runner` 验证；Bevy 窗口本身在 Xvfb 下编译并运行了 25 秒，未实际游玩） |
| Godot 4.4（GDScript） | 2048、Dino、Canvas Bird 和 Blocks，已验证：无头运行器通过全部 19 个用例。可玩场景（`ports/godot/main.tscn`）在无头冒烟测试中加载并接受输入；外观尚未检查 |
| Unity（C#） | 未开始 |
| Capacitor（把 web 构建包装成 iOS/Android 应用） | 未开始；Capacitor 包装 web 构建，因此可在 web 移植的基础上构建 |

只有当 `verify` 通过它的运行器跑完，移植才算已验证。未验证的移植都会如实标注。

## 法律说明（简版）

从录制中重建行为属于净室工作。原版只在许可证允许的地方被包含，未作修改，并附其许可证（`NOTICE`）。复刻版不使用原版的美术、声音、名称或代码。如果你想添加游戏，先检查它的许可证，不要使用商标名。

## 暂时不做的事

- 它匹配的是**行为**，不是外观：复刻版画自己的美术。
- 游戏必须可运行，且在时钟和随机数被控制之后是确定性的。网络游戏、以及状态无法从外部观察的游戏，还需要更多工作。
- 覆盖范围以用例命中为准。每份 `GAME.md` 都列出了缺口（Dino：很少撞上飞行障碍；Canvas Bird：很少撞上下面的管子）。

详情：[`docs/STATUS.md`](docs/STATUS.md) · [`DECISIONS.md`](DECISIONS.md) · [`docs/pitfalls.md`](docs/pitfalls.md) · [`NOTICE`](NOTICE)

## 赞助者

<p align="center">
  <a href="https://github.com/erkamyaman/rea-games">rea-games</a> 是免费开源的。如果它对你的工作有帮助，请考虑赞助。<br>
  你的支持让新游戏和引擎移植不断到来。
</p>

<p align="center"><sub>你的安全第一：赞助者只会得到一个 Logo 和一个链接，仅此而已。没有付费推荐，也没有第三方 AI API 转售商的配置指南，所以这里的内容不会把你的代码、密钥或数据引向你不选择的地方。</sub></p>

<p align="center">
  <a href="https://coderabbit.link/er-kam">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/erkamyaman/rea-games/main/docs/assets/sponsors/company-dark.svg">
      <img src="https://raw.githubusercontent.com/erkamyaman/rea-games/main/docs/assets/sponsors/company-light.svg" width="800" alt="Company sponsor: CodeRabbit">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://github.com/sponsors/erkamyaman">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/erkamyaman/rea-games/main/docs/assets/sponsors/sponsors-dark.svg">
      <img src="https://raw.githubusercontent.com/erkamyaman/rea-games/main/docs/assets/sponsors/sponsors-light.svg" width="800" alt="Sponsors: Santosh Yadav, Hakan Soytürk, Ali Yilmaz, Ashley Hunter, Fatih Uzuntaş, bugrcvi">
    </picture>
  </a>
</p>

<p align="center"><a href="https://github.com/sponsors/erkamyaman"><img src="https://img.shields.io/badge/Become_a_sponsor-%E2%9D%A4-db61a2?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Become a sponsor"></a>
<a href="https://buymeacoffee.com/erkamyaman"><img src="https://img.shields.io/badge/Buy_me_a_coffee-%E2%98%95-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy me a coffee"></a></p>

MIT 许可。来自土耳其 🇹🇷，作者 [erKam Yaman](https://github.com/erkamyaman)。
