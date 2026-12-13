# CanaryScan

Detect, decode, and scrub invisible Unicode watermarks, canary traps, Bidi overrides, and mixed-script homoglyphs — 100% locally in your browser.

Working demo: https://peter-stewart.com/projects/CanaryScan.html

## Threat Model & Why It Matters

Organizations, internal leak-hunting tools, and adversaries frequently embed subtle text-level watermarks ("canary traps") into memos, emails, and documents so that copying and publishing the text reveals which recipient leaked it. Adversaries also abuse Unicode bidirectional (Bidi) overrides (**Trojan Source** attacks) and lookalike characters to spoof filenames, URLs, or code.

`CanaryScan.html` is a single, self-contained HTML/CSS/JS application (`window.CanaryEngine`) that inspects strings at the Unicode codepoint level—including astral planes via surrogate-pair-safe iteration—and sanitizes them strictly in memory with zero network uploads.

## Detection & Scrubbing Matrix

| Category | Unicode Ranges / Examples | Decoding / Inspection | Scrubbing Behavior |
| :--- | :--- | :--- | :--- |
| **Unicode Tags** | `U+E0000`–`U+E007F` | Decodes contiguous ASCII tag runs (`U+E0020`–`U+E007E`) into plaintext | Stripped completely |
| **Zero-Width & Format Joiners** | `U+200B` (ZWSP), `U+200C` (ZWNJ), `U+200D` (ZWJ), `U+FEFF` (BOM), `U+2060` (WJ), `U+00AD`, `U+034F`, `U+180E`, `U+3164`, `U+FFA0`, `U+2061`–`U+2064` | Detects binary clusters (`>= 2` zero-width chars) and attempts 8-bit ASCII decoding for 2-symbol runs; preserves `ZWJ` between emoji pairs | Stripped completely |
| **Bidi Controls** | `U+200E`–`U+200F`, `U+202A`–`U+202E` (`RLO`/`LRO`), `U+2066`–`U+2069`, `U+061C` | Flags Trojan Source directionality overrides with exact line/column | Stripped completely |
| **Variation Selectors** | `U+FE00`–`U+FE0F`, `U+E0100`–`U+E01EF` | Decodes 256-selector byte payloads (`>= 2` selectors) to UTF-8/ASCII when printable; exempts single `U+FE0E`/`U+FE0F` on emoji | Stripped completely |
| **Mixed-Script Homoglyphs** | ~75 Cyrillic, Greek, Armenian, Fullwidth (`U+FF01`–`U+FF5E`), and confusable punctuation (`U+037E`) mappings | Highlights affected words with `[lookalike->ascii]` mappings | Replaced with ASCII equivalents (toggleable) |
| **Exotic Whitespace & Punctuation** | `U+00A0` (NBSP), `U+2000`–`U+200A`, `U+2028`–`U+2029`, `U+202F`, `U+205F`, `U+3000`, smart quotes/dashes | Replaces non-standard spacing tokens & flags passive stylometry hints (double period spaces, mixed CRLF/LF) | Normalized to standard ASCII spaces/quotes/hyphens (toggleable) |
| **Unsafe Control Chars** | `U+0000`–`U+0008`, `U+000B`, `U+000C`, `U+000E`–`U+001F`, `U+007F`–`U+009F` | Flags non-printable control bytes with hex codes | Stripped completely |

### Smart Mixed-Script Homoglyph Heuristic

Replacing every Cyrillic or Greek character unconditionally would corrupt legitimate non-Latin text. `CanaryEngine` tokenizes words and only flags Cyrillic/Greek/Armenian confusables when:
1. A single word mixes ASCII Latin letters (`A–Z`, `a–z`) with non-Latin lookalikes (e.g., `cоnfidentiаl`), **or**
2. The overall document is predominantly Latin (`>= 70%` Latin letters) and a short standalone token (`<= 4` chars) consists solely of lookalikes.

Fullwidth ASCII (`U+FF01`–`U+FF5E`) and the Greek Question Mark (`U+037E`) are always flagged in any context.

## Usage

1. Open [CanaryScan.html](CanaryScan.html) directly in any modern browser (or serve statically—no build tools or dependencies required).
2. Paste text, drag-and-drop / upload a `.txt` / `.md` / `.eml` file, or click **load sample** to inspect a live canary trap example.
3. Click **Scrub & Copy Clean**, **Apply Scrub to Box**, or **Download .txt** to export sanitized text, or switch to **Details** for a full codepoint & line/column audit report.
