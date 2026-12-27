# Kaddare Sans private-use mapping

The Kaddare alphabet consists of 26 letters, each with uppercase and lowercase forms. Kaddare Sans maps those 52 alphabetic forms to Private Use Area (PUA) code points compatible with [Maryam Axmed's KaddareScript code chart and alphabet](https://github.com/MaryamAxmed/KaddareScript/tree/ad6381e438bbf52db8142294674725bc47bf9f52/docs). Thank you to Maryam Axmed for documenting this compatible mapping. The authoritative assignments for all four weights are in `pua-mapping.json`, which is in the source repository and is not included in the distribution packages; this document contains the assignments needed by package users.

Long vowels are written by repeating the corresponding vowel. Kaddare Sans additionally provides optional decorated long-vowel glyphs through the OpenType discretionary ligature feature (`dlig`): AA, EE, II, OO, and UU, their lowercase forms, and title-case Aa, Ee, Ii, Oo, and Uu. These glyphs are unencoded shaping outputs, not independent characters or PUA assignments. Enabling `dlig` changes visual presentation only; the underlying text remains repeated vowels. Applications without discretionary-ligature support display the ordinary repeated vowels.

## Compatible alphabetic PUA assignments

| Letter | Uppercase | Lowercase |
|---|---|---|
| B | U+E000 | U+E020 |
| T | U+E001 | U+E021 |
| J | U+E002 | U+E022 |
| X | U+E003 | U+E023 |
| KH | U+E004 | U+E024 |
| D | U+E005 | U+E025 |
| R | U+E006 | U+E026 |
| S | U+E007 | U+E027 |
| SH | U+E008 | U+E028 |
| DH | U+E009 | U+E029 |
| C | U+E00A | U+E02A |
| G | U+E00B | U+E02B |
| F | U+E00C | U+E02C |
| Q | U+E00D | U+E02D |
| K | U+E00E | U+E02E |
| L | U+E00F | U+E02F |
| M | U+E010 | U+E030 |
| N | U+E011 | U+E031 |
| W | U+E012 | U+E032 |
| H | U+E013 | U+E033 |
| Y | U+E014 | U+E034 |
| A | U+E015 | U+E035 |
| E | U+E016 | U+E036 |
| I | U+E017 | U+E037 |
| O | U+E018 | U+E038 |
| U | U+E019 | U+E039 |

PUA values are private agreements, not standardized character assignments. These 52 alphabetic mappings are the only PUA mappings provided by Kaddare Sans; decorated long vowels have no independent code points. Other fonts may give the same PUA values different meanings, so copy/paste, search, interchange, and fallback rendering depend on the receiving application and font.

## Migration of retired decorated-vowel PUA text

There are two distinct migration scenarios below. Identify the source encoding before converting text: the retired decorated-vowel assignments U+E03A-U+E043 are different from the earlier development assignments in the next section. Use only the table matching the confirmed source encoding.

Earlier Kaddare Sans builds assigned decorated long vowels to U+E03A-U+E043. The current font no longer maps these ten code points. When migrating text known to use that retired decorated-vowel convention, replace each retired code point with two compatible vowel PUA characters:

| Retired code point | Vowel sequence in current Kaddare PUA mapping |
|---|---|
| U+E03A (AA) | U+E015 U+E015 (A A) |
| U+E03B (EE) | U+E016 U+E016 (E E) |
| U+E03C (II) | U+E017 U+E017 (I I) |
| U+E03D (OO) | U+E018 U+E018 (O O) |
| U+E03E (UU) | U+E019 U+E019 (U U) |
| U+E03F (aa) | U+E035 U+E035 (a a) |
| U+E040 (ee) | U+E036 U+E036 (e e) |
| U+E041 (ii) | U+E037 U+E037 (i i) |
| U+E042 (oo) | U+E038 U+E038 (o o) |
| U+E043 (uu) | U+E039 U+E039 (u u) |

This conversion preserves the repeated-vowel text. Enable `dlig` separately if the application should show the decorated forms. Apply this conversion only to text known to use the retired assignments; PUA meanings are contextual and arbitrary PUA text must not be rewritten without confirming its source encoding.

## Migration from earlier development assignments

Earlier development builds also used assignments that conflict with the compatible 52-letter map. The following table applies only to text encoded with that earlier Kaddare Sans development mapping; do not apply it to already compatible text. Long-vowel targets are now sequences of the compatible vowel PUA characters shown above.

| Glyph | Old code point | New text (compatible PUA) | Glyph now at old code point |
|---|---|---|---|
| KH | U+E000 | U+E004 | B |
| SH | U+E001 | U+E008 | T |
| DH | U+E002 | U+E009 | J |
| AA | U+E010 | U+E015 U+E015 | M |
| EE | U+E011 | U+E016 U+E016 | N |
| II | U+E012 | U+E017 U+E017 | W |
| OO | U+E013 | U+E018 U+E018 | H |
| UU | U+E014 | U+E019 U+E019 | Y |
| kh | U+E020 | U+E024 | b |
| sh | U+E021 | U+E028 | t |
| dh | U+E022 | U+E029 | j |
| aa | U+E030 | U+E035 U+E035 | m |
| ee | U+E031 | U+E036 U+E036 | n |
| ii | U+E032 | U+E037 U+E037 | w |
| oo | U+E033 | U+E038 U+E038 | h |
| uu | U+E034 | U+E039 U+E039 | y |
