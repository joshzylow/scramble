# Scramble

Single-file game (`index.html`), mobile-first. Joshua's design (30 Dec 2026): two screens — a crossword screen and a Scrabble screen. For each word finished in the crossword, you get those letters as tiles for Scrabble, up to a max of 7 tiles; on overflow you must choose which letters to keep and discard. Goal: maximise your score within 10 word plays.

## Design as built
- Two tabs (Crossword / Scrabble); rack of blue tiles always visible on top with score + plays-left header.
- Crossword: 10 midi puzzles, 9×9, 17 Across + 17 Down each. Tap cell (tap again flips direction), on-screen + physical keyboard, current clue bar, full clue list, Check-word button marks wrong letters red. A word filled fully and correctly locks green and awards its letters as tiles, once per word. Prev/Next moves between puzzles freely; progress/awards persist per puzzle within a run.
- Rack max 7: overflow opens a modal — tap tiles to discard down to exactly 7, then confirm. Simultaneous awards queue through the modal one at a time.
- Scrabble: exact NYT Crossplay premium layout (corners 3L, 3W on edges, centre ★ with no multiplier) and Crossplay tile values (B4, G4, H3, K6, L2, U2, V6, W5). Tap rack tile → tap square; tap placed tile to recall; Recall/Shuffle buttons. No drag-and-drop, no blanks.
- Validation: first word through centre, one row/column, connected, all main + cross words checked against an embedded ENABLE wordlist (152,405 words, lengths 2–12). Premiums apply once to newly placed tiles, letter before word; cross-word premiums count in both words.
- Sweep bonus: using all 7 rack tiles in one play = +40 (Crossplay's rule, not Scrabble's 50).
- 10 Scrabble plays total; after the 10th, final score screen with play-by-play breakdown, best score in localStorage, Play again.

## Multiplayer (added 30 Dec 2026, Joshua's request)
- Mode select on load: **Solo** (original 10-play game, unchanged) or **Multiplayer pass-and-play (2P)** — fully playable on one device now; online rooms await Firebase hookup (below).
- Structure: **shared crossword** (one puzzle, Prev/Next locked in MP) and **shared Scrabble board** (Crossplay-style: premiums contested, plays block/open lines), **separate racks**, 10 Scrabble plays each, higher score wins, tie = draw.
- **60-second turns**, visible countdown + timer bar (red under 10s), auto-ends at 0. Clock pauses during overflow/handoff modals. In a turn: solve any number of crossword words (tiles to your rack), make **at most one** Scrabble play, then End turn (or let clock run). Skip turn button also provided.
- **Stuck reveal:** "skip" = ending a turn (Skip button or timeout) **without solving a crossword word that turn**. Two consecutive skips (one by each player, nothing solved in between) auto-reveals one unsolved word: filled in amber, locked, **no tiles awarded** (hint only — crossing letters help both players continue). Reveal picks the word with most crossing value into other unsolved words; crossing words completed by the reveal also lock with no tiles. Any solve or Scrabble play resets the skip counter. Notice banner explains the reveal.
- Pass-and-play handoff screen between turns hides racks ("Pass the device — Player N, you're up", tap to start clock). If one player finishes their 10 plays first, the other takes consecutive turns without handoff.
- End screen: winner/draw, both scores, per-player play history, Play again → mode select.

## Firebase hookup (TODO — Joshua to provide project, like Battle Balls)
- Code is transport-abstracted: game logic only talks to `MP.transport` (`send(action)` / `onState(cb)`). `LocalTransport` = pass-and-play (current). `FirebaseTransport` is a stub that throws until configured; `FIREBASE_CONFIG=null` placeholder near it in index.html. No credentials invented.
- To hook up: (1) create Firebase project + Realtime Database (asia-southeast1), rules `{ "rules": { "scrambleRooms": { ".read": true, ".write": true } } }`; (2) paste web config into `FIREBASE_CONFIG`; (3) load Firebase compat SDK (app+database) like Battle Balls; (4) implement FirebaseTransport: host creates `scrambleRooms/{5-letter code}`, guest joins by code, host-authoritative — host writes `serializeMp()` state on turn/endTurn actions, guest renders from `onState` and sends intents (typeLetter/boardTap/play/skip/end) for host to apply. State shape = `serializeMp()` return: `{mode,cur,turn,consecSkips,board,players[{name,score,playsLeft,rack,history}],pzFill,pzAwarded[],pzRevealed[],over}`.
- Online-specific work still needed then: lobby UI (create/join code), per-device player identity (which seat is "me", hide opponent rack), turn timer authority (host clock), disconnect handling. Not built yet — do not claim online works.

## Provenance
- Crosswords are **generated, not scraped**. Joshua asked to scrape 10 midi crosswords from crosswithfriends.com, but its public API blanks grids and clues/solutions only come over a socket.io game connection that was unreachable from the build sandbox. The 10 puzzles were solver-generated from a ~2,000-word clued bank; clues are straightforward definitions, and a few answers are crosswordese. Do not claim they came from Cross With Friends.
- ENABLE wordlist may accept/reject words differently from Crossplay's dictionary.

## Vetting
- Headless Chromium 430×932: crossword/overflow/scrabble screenshots in `vet/` (local), simulated word award (CAB → tiles), overflow modal, scored play (CLAMS through centre = 14). No JS errors in simulated runs.
- Multiplayer vetted headless 430×932 via dev hashes `#mp` / `#mp-reveal` / `#solo`: mode select (`vet/mp-mode-select.png`), handoff screen (`vet/mp-handoff.png`), timer counting down (58s shown), both-skip → reveal (`vet/mp-reveal.png`: 12 Across BEARS revealed amber + notice, turn back to Player 1), solo screen unchanged. JS syntax-checked with node.
- Not real-phone tested; full 10-play end-to-end run and end screen not simulated (solo or MP); MP end/winner screen code-reviewed only; online/Firebase transport is a stub, untested by design.
