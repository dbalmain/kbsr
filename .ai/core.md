# kbsr — Project Guide

Canonical guide for all AI agents working in this repo. If anything here
conflicts with the code, the code wins — update this file.

## Overview

**kbsr** (keybind spaced repetition) is a terminal UI for learning keyboard
shortcuts through spaced repetition. Built with Rust and ratatui; uses the FSRS
algorithm for scheduling.

User-facing documentation lives in `docs/` (usage, decks, configuration,
scheduling). It explains behavior in more depth but may lag the code — verify
defaults against `src/config.rs`.

## Build & Development

```bash
cargo build                    # Build debug
cargo build --release          # Build release
cargo run                      # Run the app
cargo test                     # Run all tests
cargo test <test_name>         # Run specific test
cargo clippy                   # Lint
cargo fmt                      # Format
```

## Module Structure

```
src/
├── main.rs           # Entry point, terminal init, kitty keyboard protocol, SIGINT handling
├── app.rs            # App state machine, main event loop, study session logic
├── ui.rs             # TUI rendering (deck selection, study, pause, summary screens)
├── keybind.rs        # Keybind parsing/formatting (Chord, Keybind types)
├── matcher.rs        # Input matching against expected keybind (InProgress/Complete/Failed)
├── deck.rs           # TSV deck loading, keyboard mode directive parsing
├── scheduler.rs      # FSRS wrapper, Rating::from_speed scoring
├── storage.rs        # SQLite persistence (cards, reviews, deck sync, settings, daily backups)
└── config.rs         # XDG paths, all configurable settings with defaults
```

## Paths

- **Decks**: `~/.config/kbsr/decks/*.tsv`
- **Database**: `~/.local/share/kbsr/kbsr.db` (daily backups alongside as
  `kbsr.db.backup.YYYY-MM-DD`)
- **Config** (optional): `~/.config/kbsr/config.toml`

## App State Machine

`AppState` in `app.rs` has four variants:

1. **DeckSelection** — choose a deck (j/k/arrows, Enter, q/Esc)
2. **Studying** — type keybinds, get green/red feedback
3. **Paused** — timer frozen; boxes the previous state
4. **Summary** — session stats

Within **Studying**, brief success/failure flashes are modeled as
`PendingTransition` (not separate states), and the answer reveal is the
condition `attempts >= max_attempts` (rendered as `showing_answer`).

Pause and quit are global configurable chords (defaults `Super+Ctrl+P` /
`Super+Ctrl+Q`). A hints toggle persists across sessions via the `settings`
table in SQLite.

## Key Interaction Flow

1. Show card description (clue).
2. User types the actual keybind (captured as raw key events, not text).
3. Multi-key sequences (e.g., `Ctrl+K Ctrl+C`): each correct chord appears
   green, space-separated; on a wrong chord the sequence flashes red and resets.
4. Timeout (`timeout_secs`, default 10 s) or pressing Escape sets attempts to
   `max_attempts` (default 3), revealing the answer.
5. After the answer is revealed, the user must type it correctly to proceed.
6. Cards not rated **Easy** are requeued for extra practice later in the session
   (unscored repeats).

## Keyboard Modes

Decks declare `# mode: raw` (default), `# mode: chars`, or `# mode: command`.
Raw mode uses `DISAMBIGUATE_ESCAPE_CODES | REPORT_ALL_KEYS_AS_ESCAPE_CODES`.
Chars and command modes additionally enable `REPORT_ALTERNATE_KEYS` so Shift+g
reports as 'G'. The keyboard mode is pushed/popped via the kitty protocol when
entering/leaving study sessions.

**Command mode**: for CLI commands (e.g., `ls -la`). Each character becomes its
own chord via `Keybind::parse_command()`, with an implicit Enter chord appended
so the user must press Enter to submit. Display uses
`Keybind::as_command_string()` (joins chars, hides the Enter); typed chords
render as raw characters, not chord names.

**Key matching**: `Chord::matches()` in `keybind.rs` handles all three modes:

- Modified keys (e.g., `Ctrl+S`): case-insensitive character comparison with
  exact modifier match in raw mode; case-sensitive in chars/command mode.
- Unmodified characters: exact match in chars/command mode; raw mode also
  accepts Shift+lowercase (e.g., `G` matches both 'G' and Shift+g).

## Scoring

A card is scored once per session, on its first completed answer
(`scored_card_ids`). `Rating::from_speed()` in `scheduler.rs` maps response time
and attempt count to a rating:

- **Again** — attempts reached `max_attempts` (includes timeout/Escape)
- **Hard** — 2 attempts, or slower than `hard_threshold_ms` (default 6000)
- **Easy** — 1 attempt, faster than `easy_threshold_ms` (default 3000)
- **Good** — everything else

Thresholds scale +20% per additional chord (`Rating::scale_threshold`).

## Scheduling

The `Scheduler` wraps the FSRS crate and applies an `interval_modifier` (default
0.12) to compress intervals for muscle memory practice. With defaults, "Easy" on
a new card ≈ 1 day, "Good" ≈ 6.6 hours, "Hard" ≈ 3.7 hours, "Again" ≈ 36
minutes. `max_interval_days` (default 30) caps growth; sub-day intervals are
supported via fractional days. See `docs/scheduling.md` for the user-level
explanation.

## Deck Sync

On startup, `Storage::sync_decks()` reconciles TSV files with SQLite: new cards
are inserted, removed cards are deleted (with their reviews), and a changed
description resets that card's progress. Decks with no remaining TSV file are
removed entirely.

## TSV Deck Format

```tsv
# mode: chars
Ctrl+S	Save file
g g	Go to top of file (vim)
Ctrl+K Ctrl+C	Comment selection (vscode)
Alt+Left	Go back
```

```tsv
# mode: command
ls -la	List files with details
git stash pop	Apply and drop latest stash
```

Multi-key sequences are space-separated chords; single characters like `g` are
valid chords. Lines starting with `#` are comments or directives. In command
mode the entire command string is parsed character by character (spaces are
characters, not chord separators).
