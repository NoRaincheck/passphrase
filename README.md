# Passphrase

A very simple passphrase generator. Two HTML files, no build step, no dependencies, no network
calls.

Words come from an embedded frequency wordlist, plus a symbol-prefixed chess hash label —
and the same hash format as a standalone tool for **any string** you like. Runs offline, in the browser,
from `file://` or from a static host.

**Live demo** → <https://noraincheck.github.io/passphrase/>

## Features

- **Uniform sampling** — `crypto.getRandomValues` with rejection sampling, so no modulo bias.
- **Piece-square hash** — a symbol and chess label such as `!Ke1`, using one of 1,920 values.
- **Coloured phrase** — words and hash are tinted from a fixed palette, so adjacent words never share
  a colour.
- **Visible codes** — each word's list code is shown next to the phrase, for debugging and audit.
- **`hash.html`** — applies the same piece-square hash format to any string.
- **Zero footprint** — two static files, wordlist embedded, so there is no fetch.

## Usage

Open `index.html` in a browser. That's it.

```sh
open index.html          # macOS
xdg-open index.html      # Linux
```

Pick a word count (2–4) and press **generate**. **copy** puts the phrase on your clipboard. *title
case* and *sep* are display-only — they reshape the words already drawn and never touch the hash.

For a hash on a string that did not come from this tool, open `hash.html` instead:

```sh
open hash.html            # macOS
xdg-open hash.html        # Linux
```

## How it works

### Symbol and piece-square hash

Both pages output a symbol followed by a chess piece and board square, with no separator:

```text
!Ke1
```

The symbol is one of `!@#^&*`. The piece letter is `K` (king), `Q` (queen), `N` (knight), `B`
(bishop), or `R` (rook). The square is one of `a1` through `h8`. Pawns and piece colours are omitted,
giving **6 × 5 × 64 = 1,920 possible labels** (about 10.91 bits).

The passphrase page hashes a separate random four-die code into this label. The code is drawn
independently of the words (four rolls of 1–6, giving 1,296 possibilities). `hash.html` hashes any input string; each line in a pasted list is hashed
separately, and **copy** appends that line's label. Both pages use the same deterministic 32-bit
mixing function and label mapping.

For a generic string, the page displays a label such as `!Ke1`, and copy output is the original string
immediately followed by that label. Since there are only 1,920 labels, collisions are expected. On the
generic page, it can act as a short transcription aid. The passphrase page's label is based on its
separate random code, so it does not validate the words. Neither is a secure password hash or
cryptographic integrity check.

## Entropy

The embedded word list has 5,121 words, so each word contributes about **12.32 bits**. The
symbol-piece-square hash has 1,920 possible values (about 10.91 bits). The passphrase checker's
separate random source has 1,296 possibilities (four rolls of 1–6), so its hash can contribute at most
**10.34 bits**.

| Words | Phrase | Maximum with passphrase hash |
| --- | --- | --- |
| 2 | 24.6 bits | 35.0 bits |
| 3 | 37.0 bits | 47.3 bits |
| 4 | 49.3 bits | **59.6 bits** |

The independent checker code can add up to 10.34 bits to the combined output, but the label does not
validate the phrase's words. A four-word phrase has about 49.3 bits from its words; do not use it as a
password for a real account. Use a password manager's long random string for that.

## Security notes

- **Randomness.** Words are sampled uniformly from the 5,121-entry list and the checker's four die
  rolls are drawn independently from `crypto.getRandomValues`, with rejection sampling and no
  `Math.random`.
- **Nothing leaves the page.** The wordlist is embedded in the HTML, there is no analytics, and there
  are no outbound requests. Verify it by loading the file with networking disabled.
- **The hash is not a MAC.** It has only 1,920 possible outputs, so many inputs share a label. It is
  deterministic and public, and does not protect a phrase or string against tampering.
- **The phrase is the secret.** The words sit in plaintext on the page, in your clipboard, and in your
  shell history if you paste them anywhere. Keep it out of version control and out of logs.
- **Clipboard.** The copy button uses the async Clipboard API, which browsers restrict to secure
  contexts. Over plain `http://` it fails and the button falls back to telling you to press ⌘C / Ctrl+C.

## Self-test

The passphrase page checks itself on every load and prints the result in the footer:

- the hash uses one of the six symbols, then `K`, `Q`, `N`, `B`, or `R`, then a valid file and rank
- the 1,920 symbol-piece-square labels are unique
- the title-case formatter behaves as expected

A failure shows `selftest FAIL` with the reasons. If you ever see it, do not trust the output — the
wordlist or the hash function has been edited incorrectly.

`hash.html` also checks on load that its symbol and piece sets are correct, that all 1,920 labels are
unique, and that sample input hashes use the required format.

## Repository layout

```text
index.html                            the passphrase generator (wordlist embedded)
hash.html                             hashOf(string) for any string
ref/eff_short_wordlist_taxonomy.txt   reference taxonomy wordlist, "code<TAB>word" per line
```

The wordlist embedded in `index.html` is the one used at runtime. The `ref/` taxonomy list is kept as
reference material and is not loaded by the pages.

## Deploying

Both files are fully static, so any static host works. For GitHub Pages, set **Settings → Pages →
Source** to **GitHub Actions** and add a workflow that uploads the repository root to the
`github-pages` environment.

## License

No license file yet. Add one before publishing, or treat the code as all rights reserved.
