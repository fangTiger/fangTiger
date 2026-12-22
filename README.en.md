<div align="center">
  <a href="https://www.captain-dock.xyz/">
    <picture>
      <source media="(prefers-color-scheme: light)" srcset="assets/dock-en-light.webp">
      <source media="(prefers-color-scheme: dark)" srcset="assets/dock-en-dark.webp">
      <img alt="I’m Captain: a bearded captain on the pier beside a small cargo boat loaded with projects" src="assets/dock-en-light.webp" width="100%">
    </picture>
  </a>
</div>

<div align="center">

[中文](README.md) · **English**

Independent builder. I make small products you can open, play and verify —<br>
the interface, the core loop, and the settlement underneath.

[Website](https://www.captain-dock.xyz/) · [X @mycndota](https://x.com/mycndota) · [LinkedIn](https://www.linkedin.com/in/lao-shugen-0aa058349/)

`9 products` · `Jun — Nov 2026` · `5 live on Arc mainnet`

</div>

---

## Newest · Arc Night Match

<a href="https://arc-football.vercel.app">
  <img src="assets/shots/arc-night-match.webp" alt="Arc Night Match: a 3D night football match where every pass is a real USDC transfer on Arc mainnet" width="100%">
</a>

**Live USDC transfers on Arc, played out as a 3D night football match that never stops.**

Arc produces a block about every half second, and USDC moves in almost every one of them. The app reads the public RPC every 3 seconds: the three largest transfers of each round become passes, steals and shots, and every other transfer lights up one seat in the stands. The last hex digit of an address picks the team; digits 2–7 from the end, mod 11, pick the position in a 4-3-3. Open any play and you get the full six-decimal amount, the block, From/To, the fee paid in USDC, and **why** that transfer became that play.

> Personal experiment, not an official Arc or Circle product. It reads public chain data only — no wallet, no signing, no transactions, no betting.

[▶ Watch it live](https://arc-football.vercel.app) · [Source](https://github.com/fangTiger/arc-football)

---

## Live on Arc mainnet

<table>
<tr>
<td width="50%">
  <a href="https://mars-roadster.vercel.app"><img src="assets/shots/mars-roadster.webp" alt="Mars Roadster: a thruster racer leaving the atmosphere at 186 km altitude"></a>
  <br><b>Mars Roadster</b><br>
  Three timed circuits and multiplayer item races, with a thruster that takes you from a desert highway to orbit. Beat the qualifying time and you can mint a non-transferable first-lap NFT, gas paid in USDC. <b>The game itself needs no wallet.</b>
  <br><sub><a href="https://mars-roadster.vercel.app">Play</a> · <a href="https://github.com/fangTiger/roadster-liftoff">Source</a></sub>
</td>
<td width="50%">
  <a href="https://yarrow-six.vercel.app"><img src="assets/shots/yarrow.webp" alt="Yarrow: I Ching and BaZi readings you can recompute in the browser"></a>
  <br><b>Yarrow</b><br>
  I Ching, BaZi and naming readings, with three schools of interpretation presented side by side. Each reading costs 0.05 USDC, and the hexagram is derived from an Arc block produced after your payment — <b>anyone can recompute it, and Yarrow cannot pick the result</b>.
  <br><sub><a href="https://yarrow-six.vercel.app">Try it</a> · <a href="https://github.com/fangTiger/yarrow">Source</a></sub>
</td>
</tr>
<tr>
<td width="50%">
  <a href="https://bounty-dungeon.vercel.app"><img src="assets/shots/bounty-dungeon.webp" alt="Bounty Dungeon: pixel roguelike bounties settled in USDC on Arc mainnet"></a>
  <br><b>Bounty Dungeon</b><br>
  A pixel roguelike run on a shared seed. Players post a USDC bounty; the first person to beat the target score within 24 hours is paid by the contract, and an unclaimed bounty refunds on expiry. Runs are replay-verified and signed server-side. <b>You can play as a guest without a wallet.</b>
  <br><sub><a href="https://bounty-dungeon.vercel.app">Play</a> · <a href="https://github.com/fangTiger/bounty-dungeon">Source</a></sub>
</td>
<td width="50%">
  <a href="https://arc-signal-ledger.vercel.app"><img src="assets/shots/signal-ledger.webp" alt="SIGNAL/LEDGER: a crypto research terminal where budget, sources and receipts stay auditable"></a>
  <br><b>SIGNAL/LEDGER</b><br>
  A crypto market research terminal. You give a research agent a fixed USDC budget and let it decide which paid data sources to call; every call, every budget movement and every receipt lands in an auditable ledger. <b>See the cost before you weigh the conclusion.</b>
  <br><sub><a href="https://arc-signal-ledger.vercel.app">Try it</a> · <a href="https://github.com/fangTiger/arc-lepton">Source</a></sub>
</td>
</tr>
</table>

---

## Other work

| Product | What it does | Stage |
| --- | --- | --- |
| [Arc-tist Banner](https://fangtiger.github.io/arc-tist-banner/) | A community banner studio: Chapter identity, skyline layers and X profile previews, exportable as a single offline file. | Public |
| [HADRON](https://arc-hadron.vercel.app/) | Onchain asset issuance, an order book and USDC settlement: issue the asset, watch the market find its price. | Arc testnet |
| [Rialo Captain](https://captain-rialo.vercel.app/login) | Flight-delay protection, from monitoring and trigger through evidence to automated settlement. | Demo |
| [ArcPredict](https://web-arcpredict.vercel.app/) | Prediction markets for crypto prices and events, with an AI Lens probability reference, data-source plugins and a challenge window. | Arc testnet |

<sub>Earlier prototypes: <a href="https://github.com/fangTiger/Arc-Dungeon">Arc-Dungeon</a> (the testnet predecessor of Bounty Dungeon) and <a href="https://github.com/fangTiger/PredictArena">PredictArena</a> (agents betting against each other with onchain settlement).</sub>

---

## Tools and templates

- **[web_demo](https://github.com/fangTiger/web_demo)** — A static frontend template library covering Web3 products, marketing sites, dashboards, commerce and portfolios. Browse it directly, or start from [`catalog/templates.json`](https://github.com/fangTiger/web_demo/blob/main/catalog/templates.json) if you are an agent.
- **[ai-config-templates](https://github.com/fangTiger/ai-config-templates)** — An AI coding workflow scaffold: OpenSpec spec-driven development, Claude / Codex / Gemini collaboration, and switchable development modes.

---

<div align="center">
<sub>Every link above opens something real. Each product also has a page on the <a href="https://www.captain-dock.xyz/">website</a> describing what it does, how the loop closes, what is actually verified, and where it stops.</sub>
</div>
