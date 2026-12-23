<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/wordmark-dark.svg">
    <img src="assets/readme/wordmark.svg" alt="The Translators" width="480">
  </picture>
</p>

# A short interview that teaches AI how to talk to you.

Answer questions about how you think, and get a profile to paste into Claude or any other AI.

<br>

<a href="https://translators-game.vercel.app"><img src="assets/readme/see-the-game.svg" alt="See the game" height="64"></a>

<sub>v1.0.0 · Runs in your browser. Nothing to install.</sub>

<br>

<p>
  <img src="assets/readme/question.png" alt="A question on a green computer screen: Can you sit in the fog? Pixel plants grow behind it." width="720">
</p>

<br>

> [!NOTE]
> **The interview stops at question 20.** It never reaches your profile, whatever you answer. [There is a workaround](#03-known-problem)

<br>

| Go to | When you want to |
|:---|:---|
| **[01 Run it](#01-run-it)** | Run it on your computer |
| **[02 How it works](#02-how-it-works)** | See how answers become a profile |
| **[03 Known problem](#03-known-problem)** | Get past question 20 |
| **[04 Reference](#04-reference)** | Read the design and the license |

<img src="assets/readme/section-1.svg" alt="Section 1 of 4" width="100%" height="80">

## 01 Run it

You need [Node.js](https://nodejs.org/) and Git.

```bash
git clone https://github.com/JosephOIbrahim/translators-game.git
cd translators-game
npm install
npm run dev
```

Your browser opens at `http://localhost:3000`.

<img src="assets/readme/section-2.svg" alt="Section 2 of 4" width="100%" height="80">

## 02 How it works

```mermaid
flowchart TD
    accTitle: How an answer becomes a profile
    accDescr: You answer questions. A garden grows, the game scores your answers, and it writes a profile. You paste the profile into your AI.
    A["You answer<br/>questions"] --> B["Garden<br/>grows"]
    B --> C["Answers<br/>scored"]
    C --> D["Profile<br/>written"]
    D --> E["You paste it<br/>into your AI"]
    classDef default fill:#CFCFCF,stroke:#0A0A0A,stroke-width:1.5px,color:#0A0A0A
    classDef software fill:#FF7759,stroke:#0A0A0A,stroke-width:2.5px,color:#0A0A0A
    class B,C,D software
    linkStyle default stroke:#808080,stroke-width:2px
```

<sub>Orange is The Translators. Gray is you.</sub>

<br>

**The first eight questions are quick.** Deeper ones follow, about focus, time and energy.

**The same first eight answers give the same checksum,** every time.

**You can take it as** Markdown, JSON or USD, the scene format used in film.

If you answered the deep questions too, download the Markdown file. The copy button leaves those answers out.

**Your answers stay in your browser.** The game has no server of its own.

<img src="assets/readme/section-3.svg" alt="Section 3 of 4" width="100%" height="80">

## 03 Known problem

Question 20 repeats and won't move on. The code after it uses `require`, which browsers don't have.

<br>

**To see your profile anyway**

**1.** When question 20 repeats, open your browser's developer console. That's `F12` in most browsers.

**2.** Paste this line and press Enter:

```js
game.states.calibration.finishCalibration(game)
```

<br>

**Playing again?** It can stop right after the first eight questions. The same line works there.

<br>

**[Report a problem](https://github.com/JosephOIbrahim/translators-game/issues)**

<img src="assets/readme/section-4.svg" alt="Section 4 of 4" width="100%" height="80">

## 04 Reference

| Page | What it holds |
|:---|:---|
| **[Full guide](docs/guide.md)** | Commands, folders and the earlier three-layer game |
| **[Game spec](docs/GAME_SPEC.md)** | The original design, with three layers |
| **[Architecture](docs/ARCHITECTURE.md)** | How the code is laid out |
| **[Unreal bridge](ue-bridge/README.md)** | The same interview inside Unreal Engine |

<br>

### License

**MIT.** There is no license file in the repo yet.
