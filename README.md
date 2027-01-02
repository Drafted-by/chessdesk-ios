<div align="center">

<img src="ChessDesk/Resources/Assets.xcassets/AppIcon.appiconset/AppIcon.png" width="96" alt="ChessDesk icon">

# ChessDesk for iOS

**Learn chess openings and the habits that win games under 1000 Elo, on iPhone and iPad.**

The native app of [chessdesk.app](https://chessdesk.app), written in SwiftUI,
with Stockfish 19 running on the device.

[![CI](https://github.com/Drafted-by/chessdesk-ios/actions/workflows/ci.yml/badge.svg)](https://github.com/Drafted-by/chessdesk-ios/actions/workflows/ci.yml)
![Platform](https://img.shields.io/badge/iOS-17%2B-black)
![Swift](https://img.shields.io/badge/Swift-6-orange)
[![Licence](https://img.shields.io/badge/licence-GPL--3.0-blue)](LICENSE)

</div>

<p align="center">
  <img src="docs/screenshots/today.png" width="24%" alt="Today: Reach 1000 Elo put forward">
  <img src="docs/screenshots/path.png" width="24%" alt="The Reach 1000 Elo course page">
  <img src="docs/screenshots/stage.png" width="24%" alt="A position to solve: mate in two">
  <img src="docs/screenshots/trainer.png" width="24%" alt="The opening trainer, move by move">
</p>

> ChessDesk is on the [App Store](https://apps.apple.com/app/id6840222524). A build from this
> repository also runs in the simulator, on sample data, without an account.

## What it does

- **Reach 1000 Elo.** A course for players who know the rules: the tactics, checkmates and
  habits that decide games under 1000. Each stage is one worked example, then positions to
  solve yourself. The first stages are free, no account needed.
- **Stockfish on the device.** When you solve a position with a move that is not the
  course's, Stockfish 19 checks it and accepts it when it is as good (within 35 centipawns,
  or a mate on schedule). Nothing leaves the phone.
- **Opening courses.** A catalogue of repertoires; each course has its chapters and lines.
- **The opening trainer.** Learn a line move by move, with notes, arrows and narration when
  the course is voiced, then play it from memory with hints.
- **Guest first.** No account is needed to start. What a guest learns stays on the device
  and moves to their account when they sign in.
- **Accounts.** Create a player account in the app, with Sign in with Apple or an email and
  a password, and delete it there too.
- **Premium in the app.** An App Store subscription (StoreKit 2), yearly or monthly. The
  ChessDesk server verifies each purchase with Apple and opens Premium on the account; the
  app never unlocks anything on its own.
- **Your own games.** Link a Chess.com or Lichess username, bring your games in, replay them,
  and have Stockfish review them on the phone: accuracy for each side, every move named, the
  better move drawn where one was missed. Same arithmetic as the site.
- **Your mistakes.** The positions where your reviewed games went wrong come back to solve,
  spaced over time.
- **Tools that need no server.** An analysis board (both sides, side lines, PGN and FEN in and
  out, the opening named, Stockfish's best lines live with an evaluation bar), the best move
  of a pasted position, a coordinates trainer and an Elo calculator. Any game in Games opens
  on the analysis board at its current move.
- **Play a bot.** 41 human-like opponents from 400 to 2400, each with a face, a country and
  an opening it likes, or an opponent built at the exact rating you want, from the usual
  start or from any FEN or PGN. The moves are computed on the phone: Maia, a network trained
  on human games, plays at the bot's rating, and Stockfish held to a rating takes over where
  Maia cannot run. The roster and every engine setting come from the server
  (`GET /api/v1/play/bots`) and are kept on the device, so a game can be played without a
  connection. A game in progress survives leaving the app. With an account, a finished game
  is saved and opens in the review; a guest plays it out and is told what an account adds.
- **Puzzles.** A free set to solve without an account; with one, rated puzzles served at
  your level, and the Woodpecker Method: one set, solved faster each cycle.
- **Your day.** For a signed-in player, Today is the server's plan for the day: the Daily 5
  and its streak, the game to review, the lines due. Progress shows what changes as you
  train.
- **Your own repertoires.** Build your openings move by move on the board, with what
  players, masters and your own games play at each position; train them; check your games
  against them. The explorer walks the opening tree of your own games.
- **Your board.** Piece sets, board textures, square colours and move sounds, as on the site,
  in You › Board and sound. Every board in the app follows them.

### Where things are

Five tabs:

| Tab | What is there |
|---|---|
| **Today** | A guest's first screen, or the signed-in plan and what is due for review. The profile button at the top right opens **You**: the account, Premium, Progress, the settings, the board, about |
| **Learn** | My repertoires, the learning path, the opening courses |
| **Play** | The bots, with the game in progress on top |
| **Train** | Puzzles, Woodpecker, Daily 5, Your mistakes, Coordinates |
| **Games** | Your games, and the ways to the Explorer, the Analysis board and the tools (best move, Elo calculator) |

## How it is built

It is a native app, not a web view: the screens, the board and the trainer are written in
Swift. Everything a player owns (account, courses, progress, Premium) lives on the ChessDesk
backend, behind the app API (`/api/v1`), so the server decides what a player may see and
the app shows it.

| Part | What it is |
|---|---|
| `ChessDesk/` | The SwiftUI app: the five tabs and their screens, the trainers, the board |
| `Packages/ChessCore` | Chess rules in Swift, no dependency: legal moves, FEN, SAN, checked by perft |
| `Packages/StockfishEngine` | Stockfish 19 as a library: the official source unmodified (without `main.cpp`), an in-process UCI bridge and a Swift client |
| `Fixtures/api-v1` | Sample data: answers of the API as a guest sees them, and an invented signed-in player; used by Debug builds, previews and tests, left out of Release |
| `contracts/openapi-v1.json` | The contract of the app API; a test checks that the app's models decode it |

A few rules hold the code together:

- **Backend first.** A rule that decides what a player may do or see (paywall, limits,
  scheduling) is the server's. The app does not recompute it.
- **Screens depend on the `ChessDeskAPI` protocol**, never on URLSession, so every screen
  runs on sample data.
- **The API is additive.** The app ignores fields it does not know.
- **One design system.** Colours, type and spacing come from `UI/Tokens.swift` and
  `UI/Typography.swift`, which mirror the site: warm graphite, paper ink, one brass accent,
  Newsreader for titles and prose, Geist for the rest. A view never hardcodes them.
- **A tab appears when it works end to end.** No "coming soon" tabs.

## Run it

You need a Mac with Xcode and an iOS 17 or later simulator.

```bash
brew install xcodegen
scripts/fetch-nnue.sh          # once: the Stockfish network (98 MB, not committed)
xcodegen generate              # the project file is not committed
open ChessDesk.xcodeproj
```

Or from the terminal, on a simulator named "ChessDesk iPhone" or "ChessDesk iPad":

```bash
xcrun simctl create "ChessDesk iPhone" "iPhone 17"     # once
scripts/sim.sh iphone          # build, install and launch
```

A Debug build starts on **sample data**, so it works offline and without an account. The
backend can be changed in the app (Today › profile button › You, section Developer) or at
launch:

| Launch argument | Backend |
|---|---|
| none (Debug) | Sample data from `Fixtures/api-v1`, as a guest |
| `-CDBackend local` | `http://localhost:3000` |
| `-CDBackend production` | `https://chessdesk.app` (what a Release build uses) |

On sample data a guest is a guest everywhere. `-CDFixturePlayer YES` signs in the **sample
player** instead: one invented person whose home, games, repertoire, explorer, mistakes and
puzzles speak of the same 52 games (`FixturePlayer.swift`). `-CDFixturePremium YES` gives
them Premium, `-CDFixtureWelcome YES` shows the home before any game is in. A Release build
has neither the sample data nor any of these options.

Debug launch arguments also open a screen directly (the whole list is in `RootView.swift`):

```bash
# Sections
scripts/sim.sh iphone -CDRoute today          # also learn, play, train, games
scripts/sim.sh iphone -CDRoute you            # also account/signin, account/signup, account/delete, boardsettings

# Learn
scripts/sim.sh iphone -CDRoute path
scripts/sim.sh iphone -CDRoute stage/castle-early -CDExercise 4
scripts/sim.sh iphone -CDRoute premium -CDPremiumPreview YES
scripts/sim.sh iphone -CDRoute course/practical-caro-kann
scripts/sim.sh iphone -CDRoute trainer/practical-caro-kann -CDTrainerSteps 5
scripts/sim.sh iphone -CDRoute trainer/practical-caro-kann -CDTrainerMemory YES
scripts/sim.sh iphone -CDRoute repertoires                                        # a guest's view
scripts/sim.sh iphone -CDFixturePlayer YES -CDRoute repertoires/sample-italian    # the builder; also /train and /games
scripts/sim.sh iphone -CDFixturePlayer YES -CDRoute repertoires/sample-italian -CDBuilderPath e2e4,e7e5,g1f3

# Play
scripts/sim.sh iphone -CDRoute play                            # the bots
scripts/sim.sh iphone -CDRoute play/peru                       # a game against that bot (its id in the catalogue)
scripts/sim.sh iphone -CDRoute play/peru -CDPlaySide black     # the bot opens
scripts/sim.sh iphone -CDRoute play/custom -CDPlayRating 1500  # the opponent built at a rating
scripts/sim.sh iphone -CDRoute play/resume                     # the game in progress on the device
scripts/sim.sh iphone -CDRoute play/peru -CDPlayEngine stockfish   # without Maia: the fallback engine

# Train
scripts/sim.sh iphone -CDRoute puzzles                         # also puzzles/free, puzzles/rated
scripts/sim.sh iphone -CDRoute woodpecker
scripts/sim.sh iphone -CDRoute coordinates
scripts/sim.sh iphone -CDFixturePlayer YES -CDRoute daily      # also mistakes, drill/hanging

# Games
scripts/sim.sh iphone -CDRoute games/sample -CDReview YES
scripts/sim.sh iphone -CDFixturePlayer YES -CDRoute game/sample-game-1
scripts/sim.sh iphone -CDFixturePlayer YES -CDRoute explorer -CDExplorerPath e4,e5,Nf3
scripts/sim.sh iphone -CDRoute tools
scripts/sim.sh iphone -CDRoute analysis -CDAnalysisPGN "1. e4 c5 (1... e5) 2. Nf3" -CDAnalysisPly 3
scripts/sim.sh iphone -CDRoute bestmove
scripts/sim.sh iphone -CDRoute elo

# The signed-in home
scripts/sim.sh iphone -CDFixturePlayer YES                     # Today with the plan
scripts/sim.sh iphone -CDFixturePlayer YES -CDRoute progress
scripts/sim.sh iphone -CDFixturePlayer YES -CDRoute "deck/course:practical-caro-kann"   # the review of a deck; also deck/repertoire:sample-italian

# The iPad layouts, on a phone simulator: the whole app laid out for another size and shrunk to fit
scripts/sim.sh iphone -CDCanvas 1180x820
scripts/sim.sh iphone -CDCanvas 820x1180 -CDRoute analysis
```

`play/<bot id>` with a game already in progress starts a new one; `-CDPlayAutopilot engine`
(or `random`) plays the player's moves, to watch a whole game unattended.
`scripts/sync-play-bots.sh` captures production's catalogue into `Fixtures/api-v1/play-bots.json`,
which sample data and the tests read.

## Tests

```bash
swift test --package-path Packages/ChessCore         # chess rules, no simulator needed
swift test --package-path Packages/StockfishEngine   # the engine, on the Mac
xcodebuild test -project ChessDesk.xcodeproj -scheme ChessDesk \
  -destination 'platform=iOS Simulator,name=ChessDesk iPhone'
```

What they hold:

- **Chess rules**: perft node counts on six reference positions (castling, en passant,
  promotion, pins), FEN, SAN.
- **Server lines replay**: every move of the sample sessions is legal for ChessCore, and the
  app and the server agree on the position and on the notation.
- **Contract**: an example built from the required fields of each schema decodes into the
  app's models, and every route the app calls is in the contract.
- **Trainer**: the guided pass, a wrong move held and taken back, the memory pass and its
  grades, lessons, positions to solve, and when the engine is asked about another move.
- **Engine**: Stockfish finds a mate and judges material, on the Mac and inside the app in
  the simulator.
- **Narration**: the app computes the same clip key as the site for every note.

## Licence

The source code of ChessDesk for iOS is free software under the
**GNU General Public License, version 3** ([LICENSE](LICENSE)).

It embeds [Stockfish](https://stockfishchess.org) 19, also GPL-3.0. Its source is in
`Packages/StockfishEngine/Sources/CStockfish/stockfish`, with its `Copying.txt` and
`AUTHORS`. The engine is linked into the app and driven over UCI text through `bridge.cpp`.

The bots are moved by **Maia-3** (the 5M network of [CSSLab/maia3](https://github.com/CSSLab/maia3)).
Its weights are **not in this repository and not in the app**: the app downloads the ONNX
file at run time from the site's storage, at the URL the bot catalogue gives
(`engines.maia.modelUrl`), and keeps it on the device. The site's notes give their licence
as AGPL ("AGPL weights, not committed", `apps/web/public/engine/maia-model-meta.json`).
The code that runs the network here (`ChessDesk/Core/Play/Onnx`, `MaiaEncoding.swift`) is
ChessDesk's own, under this repository's GPL-3.0.

**Not covered by the GPL**, and not free to reuse:

- The ChessDesk name, logo and app icon.
- The bots' names, portraits and taglines (`Fixtures/api-v1/play-bots.json` and the images
  the site serves): © Drafted-by, all rights reserved.
- The course content in `Fixtures/api-v1` (lines, explanations, exercises): © Drafted-by,
  all rights reserved. It is here so the app builds and its tests run.
- The board texture, an asset of Drafted-by.
- The two board sounds (move, capture). They come from Lichess and are licensed to
  Drafted-by for ChessDesk only, so they are **not in this repository**. Without them the
  app builds and runs silently; official builds add them with `scripts/fetch-sounds.sh`.
- The ChessDesk backend, which is not part of this repository.

Third-party assets keep their own licences:

- Chess pieces: the CBurnett set by Colin M.L. Burnett, BSD licence. The other sets, as the
  site ships them: Kaneo and Kaneo Midnight by Kadagaden, and Kiwen Suwi by neverRare,
  CC BY 4.0 (Kiwen Suwi's clip path is removed so iOS draws it); Fantasy and Spatial by
  Maurizio Monge, MIT; Chessnut by Alexis Luengas, Apache 2.0.
- The Fabric board texture: ambientCG Fabric030, CC0. The Wood texture, like the linen one,
  is an asset of Drafted-by.
- Opening names: the Lichess chess-openings list, public domain (CC0).
- Typefaces: Newsreader (Production Type) and Geist (Vercel), SIL Open Font License 1.1;
  the licence texts are in `ChessDesk/Resources/Fonts`.

## Contributing

Bug reports and ideas are welcome in the [issues](https://github.com/Drafted-by/chessdesk-ios/issues).
For anything larger than a fix, open an issue first so we can agree on the direction.
