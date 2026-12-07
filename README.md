# Chess Opening Trainer

![React](https://img.shields.io/badge/React%2019-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Stockfish WASM](https://img.shields.io/badge/Stockfish%2018-WASM-4B4B4B?style=flat-square)

English · [한국어](README.ko.md)

A personal web app for studying theory moves and variations, structured as White/Black → Systems·Openings·Attacks / Defenses·Systems·Counters → opening → move tree.
I got hooked on chess lately, so I built this.

**[Live demo](https://do-gongil.github.io/chess-opening-trainer/)**: try it right away with nothing to install. The demo ships without the engine files, so only engine analysis is turned off.

## Demo

**Openings mode**: play 1.d4 and the five openings that continue from it appear as mini-board cards, with Black's possible moves listed below.

![Openings mode](docs/screenshots/opening.png)

**Browse mode**: read each opening's move tree and comments, moving with the ← → ↑ ↓ keys.

![Browse mode](docs/screenshots/explore.png)

## How it works

The four values of `Mode` in `src/App.tsx` (`explore` · `browse` · `edit` · `drill`) share the same move-tree model. On screen they are called Openings · Browse · Edit · Drill.

```mermaid
flowchart LR
    SEED["data/seed.ts<br/>seed openings (seed-white · seed-black)"] -->|"when nothing is saved"| LOAD
    LS[("localStorage<br/>chess-study.library")] --> LOAD["model/store.tsx<br/>loadLibrary · useLibrary"]
    LOAD --> LIB["Library → Opening → MoveNode tree<br/>model/tree.ts"]
    LIB --> EX["explore<br/>Explorer + OpeningPreview"]
    LIB --> BR["browse<br/>MoveTree · CommentPanel · useKeyNav"]
    LIB --> ED["edit<br/>addMove · promoteToMain · deleteSubtree"]
    LIB --> DR["drill<br/>Drill"]
    EX -->|"card click"| BR
    ED -->|"setLib"| SAVE["useEffect → save to localStorage"]
    SAVE --> LS
    ED <-->|"exportLibrary / importLibrary"| JSON["JSON file"]
    BR -->|"FEN"| UE["engine/useEngine.ts"]
    ED -->|"FEN"| UE
    UE -->|"checkbox ON"| SF["engine/stockfish.ts<br/>Worker: public/engine/stockfish-18-lite-single.js"]
    SF -->|"evaluation"| EP["EnginePanel"]
    I18N["i18n/<br/>localStorage chess-study.lang"] -.-> BR
```

## Folder structure

```
chess-opening-trainer/
├── index.html, vite.config.ts      Vite entry · config
├── package.json, package-lock.json
├── tsconfig*.json (3), .oxlintrc.json
├── public/favicon.svg
├── docs/screenshots/               README screenshots (2)
├── .github/workflows/ci.yml        CI
└── src/
    ├── main.tsx, index.css         mount · styles
    ├── App.tsx                     mode switching · layout
    ├── components/
    │   ├── Board.tsx               react-chessboard wrapper
    │   ├── Explorer.tsx            Openings mode: find openings by move order
    │   ├── OpeningPreview.tsx      mini-board card
    │   ├── OpeningList.tsx         side list · import/export
    │   ├── MoveTree.tsx            move tree
    │   ├── CommentPanel.tsx        comments · editing · related openings
    │   ├── Drill.tsx               Drill mode
    │   └── EnginePanel.tsx         engine evaluation display
    ├── model/
    │   ├── types.ts                Library · Opening · MoveNode
    │   ├── tree.ts (+ tree.test.ts)  pure tree functions
    │   ├── store.tsx               localStorage persistence · context
    │   └── categories.ts
    ├── data/                       seed openings · English translations (5 files)
    ├── engine/
    │   ├── stockfish.ts            Worker wrapper
    │   └── useEngine.ts            FEN change → evaluation hook
    ├── hooks/useKeyNav.ts          ← → ↑ ↓ navigation
    └── i18n/                       Korean·English UI strings · seed translation (+ seedText.test.ts)
```

## Install and run

Requires Node.js 22.12 or later (a Vite 8 · Vitest 5 requirement).

```bash
git clone https://github.com/do-gongil/chess-opening-trainer.git
cd chess-opening-trainer
npm install
npm run dev      # http://localhost:5173
```

```bash
npm test         # vitest (pure model functions + seed legality)
npm run lint     # oxlint
npm run build    # dist/ static build output
```

## Engine setup (optional)

Engine analysis uses Stockfish 18 lite (single-threaded WASM).
It is a GPLv3 binary and is not included in this repository, so take the two files out of the [`stockfish`](https://www.npmjs.com/package/stockfish)
package on npm and put them in `public/engine/` (from the repository root, bash / Git Bash):

```bash
npm pack stockfish@18.0.8
tar -xzf stockfish-18.0.8.tgz package/bin/stockfish-18-lite-single.js package/bin/stockfish-18-lite-single.wasm
mkdir -p public/engine
mv package/bin/stockfish-18-lite-single.* public/engine/
rm -r package stockfish-18.0.8.tgz
```

`public/engine/` is listed in `.gitignore`, so it is never committed.
The app works fine without the two files. Only the engine checkbox is disabled.

## Modes

- **Openings**: pick White or Black and play moves on the board (e.g. 1.d4); the openings of that color that continue from that move order appear as mini-board cards that replay the rest of the main line on a loop. Clicking a card opens that position in Browse mode. Below the cards, the moves that can be played next for the side to move are listed as 'Possible White moves' / 'Possible Black moves'.
- **Browse**: opening list → click the move tree / move with the ← → ↑ ↓ keys. Playing a theory move on the board follows it.
- **Edit**: playing a move on the board adds it to the tree. Enter comments, promote to main line, delete a subtree, add/delete openings. Export/import (JSON), reset to seed.
- **Drill**: the opponent's moves are played automatically from a random variation, and you guess the theory move on your turn. A first miss shows the from-square as a hint; a second miss shows the answer and moves on.
- **Engine**: a checkbox turns on Stockfish 18 lite (single-threaded WASM, `public/engine/`) analysis. Evaluation is always from White's point of view.
- **Language**: the selector at the right of the header switches between 한국어 and English. The choice is saved in `localStorage['chess-study.lang']` and initially follows the browser language (ko, anything else is en). UI strings are in `src/i18n/messages.ts`, and translations of the seed openings' names, descriptions and comments are in `src/data/seed-i18n-en.ts`. Only fields whose saved seed text has not been edited by hand are shown translated; hand-edited values and openings you created are shown as saved.

## Data

- Storage: `localStorage['chess-study.library']`. Loads `src/data/seed.ts` on first run.
- Structure: `Library { version: 1, openings: Opening[] }`, `Opening { id, color, category, name, description, root, nodes }`, `MoveNode { id, parent, san, fen, comment, children }`. `children[0]` is the main line.
- Adding seeds: put SAN lines into `lines` in `seed.ts` as space-separated strings. The first line is the main line, and the rest branch off at the common prefix. Illegal moves are caught by `npm test`.
- Translating seed text: keyed by the seed's Korean `name`, add the name, description and comments (keyed by move path) together in `seed-i18n-en.ts`. Anything missing is caught by `npm test`.

## Related opening links

The panel for an opening's starting position (root) shows **Black defenses and gambits against it** / **White systems, openings and gambits against it** chips. They come from the seed's `related` array (opening names) and show in both directions even if listed on only one side. In Edit mode they can be edited directly as a comma-separated list. The seed set groups the 50 lessons of the chess.com "Learn the Openings" course by family and adds derived openings (White 27, Black 25). Opening name spellings and reference move orders were checked against the Namuwiki article "Opening (chess)" (「오프닝(체스)」). The Tennison Gambit and the ICBM Gambit (the Tennison's trap line) follow the Namuwiki article "Réti Opening" (「레티 오프닝」). Smith-Morra Gambit Responses (Black) follows the formation classification in the Namuwiki article "Smith-Morra Gambit" (「스미스-모라 갬빗」) and the chess.com opening page. The King's Gambit derivatives (the Bishop's, Kieseritzky, Allgaier, Muzio, Lolli, Quaade, Rosentreter and Bertin Gambits, and the Schallopp, Cunningham and Becker Defense lines of the King's Gambit) follow the classification in the Namuwiki articles "King's Knight's Gambit" (「킹즈 나이트 갬빗」) and "King's Gambit Accepted" (「킹즈 갬빗 수락」), and the move orders and names in the English Wikipedia King's Gambit article and the Lichess chess-openings data.

## Stack

`React 19` `TypeScript` `Vite` `Vitest` `chess.js` `react-chessboard` `oxlint`

## License

MIT — see `LICENSE`. The Stockfish in `public/engine/` is a separate GPLv3 work and is not included in this repository.
