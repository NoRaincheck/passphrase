# Passphrase

A very simple passphrase generator. Two HTML files, no build step, no dependencies, no network
calls.

1296 words arranged on a four-level `6 × 6 × 6 × 6` taxonomy, plus a symbol-prefixed chess hash label —
and the same hash format as a standalone tool for **any string** you like. Runs offline, in the browser,
from `file://` or from a static host.

**Live demo** → <https://noraincheck.github.io/passphrase/>

## Features

- **1296 words** — the full taxonomy, no dictionary of obscure words.
- **Uniform sampling** — `crypto.getRandomValues` with rejection sampling, so no modulo bias.
- **Piece-square hash** — a symbol and chess label such as `!Ke1`, using one of 1,920 values.
- **Coloured phrase** — words and hash are tinted from a fixed palette, so adjacent words never share
  a colour.
- **Visible codes** — each word's taxonomy code is shown next to the phrase, for debugging and audit.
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

### The taxonomy

Every word carries a four-digit code, one digit per level of a taxonomy tree. Each digit is `1`–`6`,
so a code is a path from a root domain down to a leaf:

```
11 11 11   →  domain 1, group 11, subgroup 111, word 1
```

The six root domains, each with six groups of six words (216 per domain, 1296 total):

| Code | Domain | Groups |
| --- | --- | --- |
| `1xxx` | Animals | `11` mammals · `12` birds · `13` fish · `14` reptiles · `15` insects · `16` marine invertebrates |
| `2xxx` | Plants | `21` trees · `22` flowers · `23` grasses & rushes · `24` vines & water plants · `25` shrubs & herbs · `26` fungi & mosses |
| `3xxx` | Food | `31` fruit · `32` vegetables · `33` meat & charcuterie · `34` grains & bread · `35` drinks · `36` dishes |
| `4xxx` | Gear | `41` kitchen · `42` garden · `43` workshop · `44` camping · `45` sports · `46` water & diving |
| `5xxx` | Places | `51` coast & sea · `52` mountains · `53` desert · `54` woodland · `55` city · `56` rivers & waterworks |
| `6xxx` | Culture | `61` athletics · `62` games · `63` music · `64` art & craft · `65` clothing · `66` occupations |

The domain names are descriptive labels for this README — the wordlist stores codes and words, not
category names.

The point of the structure is memorability. `2334 sugarcane` and `5434 bracken` are easier to recall
and harder to confuse than two words from the same undifferentiated pool, and the visible codes let
you check a word against the tree.

### Symbol and piece-square hash

Both pages output a symbol followed by a chess piece and board square, with no separator:

```text
!Ke1
```

The symbol is one of `!@#^&*`. The piece letter is `K` (king), `Q` (queen), `N` (knight), `B`
(bishop), or `R` (rook). The square is one of `a1` through `h8`. Pawns and piece colours are omitted,
giving **6 × 5 × 64 = 1,920 possible labels** (about 10.91 bits).

The passphrase page hashes its separate random four-digit code into this label. The code is drawn
independently of the words. `hash.html` hashes any input string; each line in a pasted list is hashed
separately, and **copy** appends that line's label. Both pages use the same deterministic 32-bit
mixing function and label mapping.

For a generic string, the page displays a label such as `!Ke1`, and copy output is the original string
immediately followed by that label. Since there are only 1,920 labels, collisions are expected. On the
generic page, it can act as a short transcription aid. The passphrase page's label is based on its
separate random code, so it does not validate the words. Neither is a secure password hash or
cryptographic integrity check.

## Entropy

Each word is one of 1296, so **10.34 bits**. The symbol-piece-square hash has 1,920 possible values
(about 10.91 bits). The passphrase checker's separate random source has 1,296 possibilities, so its
hash can contribute at most **10.34 bits**.

| Words | Phrase | Maximum with passphrase hash |
| --- | --- | --- |
| 2 | 20.7 bits | 31.0 bits |
| 3 | 31.0 bits | 41.4 bits |
| 4 | 41.4 bits | **51.7 bits** |

The independent checker code can add up to 10.34 bits to the combined output, but the label does not
validate the phrase's words. A four-word phrase has about 41.4 bits from its words; do not use it as a
password for a real account. Use a password manager's long random string for that.

## Security notes

- **Randomness.** Words are sampled uniformly from 1296 entries and the checker's four digits are
  rolled independently from `crypto.getRandomValues`, with rejection sampling and no `Math.random`.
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

- wordlist is exactly 1296 entries, and all 1296 words are unique
- the hash uses one of the six symbols, then `K`, `Q`, `N`, `B`, or `R`, then a valid file and rank
- the 1,920 symbol-piece-square labels are unique

A failure shows `selftest FAIL` with the reasons. If you ever see it, do not trust the output — the
wordlist or the hash function has been edited incorrectly.

`hash.html` also checks on load that its symbol and piece sets are correct, that all 1,920 labels are
unique, and that sample input hashes use the required format.

## Repository layout

```text
index.html                            the passphrase generator
hash.html                              hashOf(string) for any string
ref/eff_short_wordlist_taxonomy.txt   canonical wordlist, "code<TAB>word" per line
```

The copies embedded in the HTML are the ones used at runtime.

## Deploying

Both files are fully static, so any static host works. For GitHub Pages, set **Settings → Pages →
Source** to **GitHub Actions** and add a workflow that uploads the repository root to the
`github-pages` environment.

## License

No license file yet. Add one before publishing, or treat the code as all rights reserved.
