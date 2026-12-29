# Custom HeliBoard symbols screen, with the same key count as the letters

## Context
Your letter rows are 10, 9 and 7 keys. HeliBoard's default `?123` screen is 10, 10 and 7, so keys move when you switch. You want one symbol per letter key, plus the globe instead of `,` there.

## The layout
This keeps HeliBoard's default positions. The only change is that the middle row loses `/`, which moves to a long-press on `\`.

| Letters | Symbols |
|---|---|
| q w e r t y u i o p | `%` `\` `\|` `=` `[` `]` `<` `>` `{` `}` |
| a s d f g h j k l | `@` `#` `$` `_` `&` `-` `+` `(` `)` |
| z x c v b n m | `*` `"` `'` `:` `;` `!` `?` |

### Long-press popups, including the obscure ones

In layout order, left to right, top row first. Keys with no popup show a dash.

| Letter | Key | Long-press |
|---|---|---|
| q | `%` | `‰` `‱` |
| w | `\` | `/` |
| e | `\|` | `∨` `⊽` `⊻` `⊙` `¦` |
| r | `=` | `≠` `≈` `≡` `↔` `⇔` `√` `∞` |
| t | `[` | `↑` `⇑` |
| y | `]` | `↓` `⇓` |
| u | `<` | `≤` `←` `⇐` `«` `‹` |
| i | `>` | `≥` `→` `⇒` `»` `›` |
| o | `{` | - |
| p | `}` | - |
| a | `@` | `©` `®` `™` |
| s | `#` | `№` `º` `°` |
| d | `$` | your currencies, in the order of your number row |
| f | `_` | `⍽` (types a non-breaking space; written `⍽\|` + U+00A0) |
| g | `&` | `∧` `⊼` `⁊` `§` `¶` |
| h | `-` | `–` `—` `‒` `·` `•` `⁻` |
| j | `+` | `±` `×` `÷` `⁺` |
| k | `(` | `⁽` `<` `{` `[` |
| l | `)` | `⁾` `>` `}` `]` |
| z | `*` | `†` `‡` `★` `※` `⁂` |
| x | `"` | `„` `“` `”` `«` `»` |
| c | `'` | `‚` `‘` `’` `‹` `›` |
| v | `:` | `…` `⁝` |
| b | `;` | `⁏` |
| n | `!` | `¡` `‽` `⸮` `¬` |
| m | `?` | `¿` `‽` `⸮` |

Within a popup the characters keep the order shown, five per row, bottom row first, using the same column flags as your letters.

## Second symbols screen (`=\<`): math, logic, sets and decoration

| Letter | Key | Long-press |
|---|---|---|
| q | `~` | `≃` `≅` |
| w | `` ` `` | `´` `¨` `ˇ` `˘` |
| e | `^` | `¹` `²` `³` `ⁿ` |
| r | `°` | `′` `″` `℃` `℉` |
| t | `π` | `Π` `τ` `µ` `Ω` |
| y | `√` | `∛` `∜` |
| u | `∞` | `∝` |
| i | `×` | `⋅` `∗` |
| o | `÷` | `∕` `⁄` |
| p | `∆` | `∇` `∂` `∫` `∑` `∏` |
| a | `∀` | - |
| s | `∃` | `∄` |
| d | `∴` | `∵` `∎` |
| f | `∈` | `∉` `∋` |
| g | `⊂` | `⊃` `⊆` `⊇` `⊄` |
| h | `∪` | - |
| j | `∩` | - |
| k | `∅` | - |
| l | `⊢` | `⊨` `⊤` `⊥` |
| z | `•` | `◦` `‣` `▪` |
| x | `♥` | `♡` `♠` `♣` `♦` |
| c | `♪` | `♫` `♩` `♬` `♭` `♮` `♯` |
| v | `✓` | `✔` |
| b | `✗` | `✘` |
| n | `☐` | `☑` `☒` |
| m | `␣` (thin space) | narrow NBSP, zero-width space, zero-width joiner, soft hyphen |

The invisible characters get visible labels, like the NBSP. Some of the rarer signs may show as empty boxes if your phone's font lacks them.

## Files
1. `S:\Repositories\Keyboards\Heliboard Symbols`: the layout above, in the same JSON format as `Heliboard`, three rows only.
2. `S:\Repositories\Keyboards\Heliboard Functional Symbols`: a copy of HeliBoard's `app/src/main/assets/layouts/functional/functional_keys.json` with the bottom-row comma entry replaced by `{ "label": "language_switch", "labelFlags": 1073741824 }`.
3. `S:\Repositories\Keyboards\Heliboard More Symbols`: the second screen, same format.
4. `README.md`: what the three files are and where each is loaded.

No commit or push.

## On the phone
Load file 1 as the custom **Symbols** layout, file 3 as **More symbols**, and file 2 as the custom functional layout for **Symbols** (I haven't checked the menu names).

## Verification
- All three files parse as JSON; files 1 and 3 have rows of 10, 9 and 7.
- On the phone: switching `abc` ↔ `?123` moves no keys, the globe switches language, and letters still show `,`. I haven't tested how HeliBoard spaces a custom 9-key row, or whether it adds the number row there as before.
