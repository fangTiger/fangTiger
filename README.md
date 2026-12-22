<div align="center">
  <a href="https://www.captain-dock.xyz/">
    <picture>
      <source media="(prefers-color-scheme: light)" srcset="assets/dock-zh-light.webp">
      <source media="(prefers-color-scheme: dark)" srcset="assets/dock-zh-dark.webp">
      <img alt="我是 Captain：大胡子船长站在码头上，旁边停着装满作品的小货船" src="assets/dock-zh-light.webp" width="100%">
    </picture>
  </a>
</div>

<div align="center">

**中文** · [English](README.en.md)

独立开发者，做能打开、能玩、能验证的小产品。<br>
从界面、核心循环一直做到底下的链上结算。

[个人网站](https://www.captain-dock.xyz/) · [X @mycndota](https://x.com/mycndota) · [LinkedIn](https://www.linkedin.com/in/lao-shugen-0aa058349/)

`9 个产品` · `2026.06 — 11` · `5 个已上 Arc 主网`

</div>

---

## 最新 · Arc Night Match

<a href="https://arc-football.vercel.app">
  <img src="assets/shots/arc-night-match.webp" alt="Arc Night Match：3D 夜场球赛，每一次传球都是 Arc 主网上的真实 USDC 转账" width="100%">
</a>

**Arc 主网上的真实 USDC 转账，演成一场不会停的 3D 夜场足球赛。**

Arc 大约每半秒出一个块，几乎每个块里都有 USDC 在动。每 3 秒读一次公共 RPC：每轮最大的 3 笔转账变成传球、抢断和射门，其余每一笔点亮看台上的一个座位。地址末位奇偶分队，倒数 2–7 位取模 11 决定 4-3-3 站位。点开任意一次动作，能看到 6 位小数的金额、区块、From/To、以 USDC 支付的手续费，以及这笔转账**为什么**变成了这个动作。

> 个人实验，非 Arc 或 Circle 官方产品。只读公开链上数据，不连钱包、不签名、不交易、不投注。

[▶ 看实时比赛](https://arc-football.vercel.app) · [源码](https://github.com/fangTiger/arc-football)

---

## 已上 Arc 主网

<table>
<tr>
<td width="50%">
  <a href="https://mars-roadster.vercel.app"><img src="assets/shots/mars-roadster.webp" alt="Mars Roadster：推进器超跑冲出大气层，轨道高度 186 公里"></a>
  <br><b>Mars Roadster · 离地</b><br>
  三条赛道计时赛、多人道具赛，按住推进器从沙漠公路冲上太空轨道。跑进资格线可铸造不可转让的首圈纪念 NFT，手续费以 USDC 支付；<b>游戏本体无需钱包</b>。
  <br><sub><a href="https://mars-roadster.vercel.app">试玩</a> · <a href="https://github.com/fangTiger/roadster-liftoff">源码</a></sub>
</td>
<td width="50%">
  <a href="https://yarrow-six.vercel.app"><img src="assets/shots/yarrow.webp" alt="Yarrow 三易：易经与八字解读，支持在浏览器复算验证"></a>
  <br><b>Yarrow · 三易</b><br>
  易经、八字与起名解读，三个流派并列给出不同判断。每次解读支付 0.05 USDC，卦象由支付之后产生的 Arc 区块哈希推导——<b>任何人都能重算你的卦，Yarrow 自己也左右不了结果</b>。
  <br><sub><a href="https://yarrow-six.vercel.app">试玩</a> · <a href="https://github.com/fangTiger/yarrow">源码</a></sub>
</td>
</tr>
<tr>
<td width="50%">
  <a href="https://bounty-dungeon.vercel.app"><img src="assets/shots/bounty-dungeon.webp" alt="Bounty Dungeon：像素地牢悬赏，Arc 主网 USDC 结算"></a>
  <br><b>Bounty Dungeon</b><br>
  同一种子的像素 roguelike。玩家挂出 USDC 悬赏，24 小时内首位超分者由合约直接付款，无人超分则到期退回。成绩经服务器重放验证并签名，合约托管结算。<b>不连钱包也能以访客身份玩</b>。
  <br><sub><a href="https://bounty-dungeon.vercel.app">试玩</a> · <a href="https://github.com/fangTiger/bounty-dungeon">源码</a></sub>
</td>
<td width="50%">
  <a href="https://arc-signal-ledger.vercel.app"><img src="assets/shots/signal-ledger.webp" alt="SIGNAL/LEDGER：加密市场研究终端，预算、来源与收据全程可查"></a>
  <br><b>SIGNAL/LEDGER</b><br>
  加密市场研究终端。先给研究代理一笔固定 USDC 预算，再由它决定调用哪些付费数据源；每一次调用、每一笔预算变动、每一张收据都写进可审计的台账。<b>先看成本，再看结论</b>。
  <br><sub><a href="https://arc-signal-ledger.vercel.app">试玩</a> · <a href="https://github.com/fangTiger/arc-lepton">源码</a></sub>
</td>
</tr>
</table>

---

## 其他作品

| 产品 | 做什么 | 阶段 |
| --- | --- | --- |
| [Arc-tist Banner](https://fangtiger.github.io/arc-tist-banner/) | 社区身份 banner 工作室：Chapter 标识、天际线图层与 X 资料页预览，导出单文件可离线使用。 | 公开可用 |
| [HADRON](https://arc-hadron.vercel.app/) | 链上资产发行、订单簿与 USDC 结算实验：发出资产，看市场给它定价。 | Arc 测试网 |
| [Rialo Captain](https://captain-rialo.vercel.app/login) | 航班延误保障：从监测、触发、取证到自动理赔，把中断变成一条可解释的处置路径。 | 演示 |
| [ArcPredict](https://web-arcpredict.vercel.app/) | 加密价格与事件预测市场，含 AI Lens 概率参考、数据源插件与挑战窗口。 | Arc 测试网 |

<sub>更早的原型：<a href="https://github.com/fangTiger/Arc-Dungeon">Arc-Dungeon</a>（Bounty Dungeon 的测试网前身）、<a href="https://github.com/fangTiger/PredictArena">PredictArena</a>（智能体对决与链上结算）。</sub>

---

## 工具与模板

- **[web_demo](https://github.com/fangTiger/web_demo)** — 静态前端模板库，覆盖 Web3 产品、营销站、后台、电商与作品集。开发者可直接浏览，Agent 可从 [`catalog/templates.json`](https://github.com/fangTiger/web_demo/blob/main/catalog/templates.json) 筛选。
- **[ai-config-templates](https://github.com/fangTiger/ai-config-templates)** — AI 编码工作流脚手架：OpenSpec 规范驱动、Claude / Codex / Gemini 协作与可切换的开发模式。

---

<div align="center">
<sub>所有链接都是能直接打开的线上地址。每个产品在<a href="https://www.captain-dock.xyz/">个人网站</a>上都有一页，写明它做了什么、循环怎么闭合、哪些经过验证、边界在哪。</sub>
</div>
