# Kaddare Sans 1.0

Kaddare Sans is a typeface for the Somali Kaddare script. It includes four static TrueType weights: Regular (400), Medium (500), Semibold (600), and Bold (700).

Copyright (c) 2026 Hassan R. Reserved Font Name: Kaddare Sans. The font files are licensed under the SIL Open Font License 1.1; see `OFL.txt` for the complete terms. The Reserved Font Name restriction applies to modified fonts as specified by that license. Project website: https://kaddare.com.

## Installation

- **Windows:** select the four `.ttf` files, right-click and choose Install, or Install for all users.
- **macOS:** open the files in Font Book and choose Install.
- **Linux:** copy the files to your user font directory (typically `~/.local/share/fonts`) and run `fc-cache -f`.

Restart applications if the family does not appear. Some applications list Medium and Semibold as separate families for compatibility with older font menus.

## Characters and typing

The Kaddare alphabet consists of 26 letters, each with an uppercase and lowercase form. Twenty-three letters can be typed using individual Latin letters, while DH, KH, and SH are formed using two-letter Latin sequences. Latin P, V, and Z are not mapped. The individual Latin mappings are A, B, C, D, E, F, G, H, I, J, K, L, M, N, O, Q, R, S, T, U, W, X, and Y, together with their lowercase equivalents. Space, decimal digits 0-9, common punctuation, brackets, quotes, dashes, arithmetic signs, and selected symbols are included. Numerals use tabular widths.

These Latin mappings display Kaddare glyphs but do not change the underlying text into a separate encoded Kaddare script. Long vowels are written by repeating the corresponding vowel. Text copied from an application retains its original characters. Fallback fonts display their usual glyphs when this font or a particular character is unavailable.

## Ligatures

Standard ligatures (`liga`) convert DH, SH, and KH and their lowercase or title-case forms into the corresponding single glyphs. Decorated long vowels are an optional Kaddare Sans visual extension implemented by the discretionary ligature feature (`dlig`): it converts repeated AA, EE, II, OO, and UU, their lowercase forms, and title-case Aa, Ee, Ii, Oo, and Uu into decorated glyphs. These output glyphs are not independently encoded characters. Enabling `dlig` changes visual presentation only; the underlying text remains repeated vowels. Applications without discretionary-ligature support continue to show ordinary repeated vowels. This decoration is not a claim about historical orthography.

Standard rendering (ordinary repeated vowels):

```css
font-family: "Kaddare Sans", sans-serif;
font-feature-settings: "liga" 1, "dlig" 0;
```

Optional decorated long vowels:

```css
font-family: "Kaddare Sans", sans-serif;
font-feature-settings: "liga" 1, "dlig" 1;
```

To keep a Latin input sequence as separate Kaddare glyphs, disable the relevant feature. The 52 alphabetic PUA characters select their corresponding letter glyphs directly; repeated vowel PUA characters are shaped by `dlig` when that feature is enabled.

An OpenType `kern` feature adjusts selected lowercase glyphs before lowercase `l`. It depends on application support and kerning being enabled; it does not change glyph designs or stored advances.

## Microsoft Word for Windows

To enable decorated long vowels in Microsoft Word:

1. Select the text formatted with Kaddare Sans.
2. Open the Font dialog (Ctrl+D).
3. Select the Advanced tab.
4. Under OpenType Features, set Ligatures to All.
5. Click OK.

This procedure was successfully tested using Microsoft Word for Windows. It enables the optional decorated long-vowel feature without changing the underlying text. Application versions and OpenType support may vary.

Si aad u hawlgeliso calaameynta shaqallada dhaadheer ee Microsoft Word:

1. Dooro qoraalka aad ku qortay farta Kaddare Sans.
2. Fur daaqadda Font (Ctrl+D).
3. Dooro qaybta Advanced.
4. Qaybta OpenType Features, Ligatures u beddel All.
5. Guji OK.

Tani waxay hawlgelisaa calaameynta shaqallada dhaadheer iyadoo aan la beddelin qoraalka laftiisa. Taageerada astaantani way ku kala duwanaan kartaa barnaamijyada iyo noocyadooda.

## PUA compatibility

[Maryam Axmed's KaddareScript repository and its code chart and alphabet](https://github.com/MaryamAxmed/KaddareScript/tree/ad6381e438bbf52db8142294674725bc47bf9f52/docs) provided the basis for the font's 52 compatible uppercase and lowercase Private Use Area letter assignments: two forms for each of the 26 Kaddare letters. Thank you to Maryam Axmed for documenting these assignments. Decorated long-vowel glyphs are unencoded `dlig` outputs, not additional PUA characters.

| Letter | Upper | Lower | Letter | Upper | Lower |
|---|---|---|---|---|---|
| B | E000 | E020 | T | E001 | E021 |
| J | E002 | E022 | X | E003 | E023 |
| KH | E004 | E024 | D | E005 | E025 |
| R | E006 | E026 | S | E007 | E027 |
| SH | E008 | E028 | DH | E009 | E029 |
| C | E00A | E02A | G | E00B | E02B |
| F | E00C | E02C | Q | E00D | E02D |
| K | E00E | E02E | L | E00F | E02F |
| M | E010 | E030 | N | E011 | E031 |
| W | E012 | E032 | H | E013 | E033 |
| Y | E014 | E034 | A | E015 | E035 |
| E | E016 | E036 | I | E017 | E037 |
| O | E018 | E038 | U | E019 | E039 |

All values in this table are Unicode code points prefixed with `U+`. These 52 alphabetic assignments are the only PUA mappings provided by Kaddare Sans. Earlier Kaddare Sans builds used U+E03A-U+E043 for decorated vowels; those assignments are retired and are not mapped by this release. To migrate text known to use that earlier convention, replace each retired code point with two compatible vowel PUA characters (for example, U+E03A becomes U+E015 U+E015, and U+E03F becomes U+E035 U+E035). See [PUA-MAPPING.md](PUA-MAPPING.md) for all ten conversions and earlier development migration details. Enable `dlig` separately if the converted repeated vowels should appear decorated.

PUA values are private agreements, not standardized character assignments. Other fonts may give the same code points different meanings, so copy/paste, search, interchange, and fallback rendering depend on the receiving application and font. Earlier Kaddare Sans development PUA assignments conflict with these values and require migration; do not assume old PUA text will retain its meaning.

## Application limitations

OpenType shaping and discretionary feature controls are not universally supported. A font rendering in Notepad does not establish support for configurable discretionary ligatures. Some apps synthesize missing weights, substitute fonts, cache installed versions, or expose only Regular/Bold style linking; explicitly select the installed weight where available. PUA input may require a character picker or another input method. This release has no TrueType hinting, so small-size rendering may vary between rasterizers. Test your target application, especially for PDF embedding and text extraction.

## Historical acknowledgment

Hussein Sheikh Ahmed Kaddare invented the original Kaddare writing system. During glyph design we used a Kaddare alphabet illustration from SkyKnowledge and Kaddare script illustrations obtained through Wikipedia as visual references. Kaddare Sans glyph outlines were independently constructed.

Research into the historical provenance and authorship of these reference illustrations is ongoing. No claim is made regarding their original authorship, publication date, or licensing status. For the separate PUA mapping acknowledgment, see PUA compatibility above.
