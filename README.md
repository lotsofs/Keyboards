# Keyboards

- `Custom Keyboard Windows.klc`: Windows layout, edited and built with Microsoft Keyboard Layout Creator 1.4.
- `Heliboard`: custom JSON layout for [HeliBoard](https://github.com/Helium314/HeliBoard) on Android.

## HeliBoard: popup key order

### Default behaviour

HeliBoard does not show long-press popup keys in the order the layout file lists them. The first entry goes directly above the pressed key, and the following ones alternate right and left of it. There are at most 5 columns, filled from the bottom row up.

### Keeping the file's order

Add a flag to the popup list, where `N` is the number of characters in that list:

```json
"popup": {
  "relevant": [
    { "label":"ź" },
    { "label":"ž" },
    { "label":"ż" },
    { "label":"!fixedColumnOrder!3" }
  ]
}
```

The characters then read left to right. A list too wide for the screen wraps, starting on the **bottom** row.

HeliBoard silently drops the flag if `N` does not match the number of popup keys on that key. So:

- Update `N` when adding or removing a character.
- Do not list a character twice. Duplicates are merged, which changes the count.
- In HeliBoard's popup key order setting, turn off **symbols**, **language** and **language (priority)**, and leave **layout** on. Otherwise extra popups are added and the count no longer matches.

Put the flag **last** in the list. A flag listed first removes the small hint in the key's corner.

### Forcing rows of 5

With a matching `N`, a long list becomes one row as wide as the screen, and a smaller `N` is rejected. Lists with more than 5 characters therefore carry two flags, in this order:

```json
{ "label":"!fixedColumnOrder!0" },
{ "label":"!fixedColumnOrder!5" }
```

This relies on a quirk. HeliBoard validates only the first flag it finds: it sees that `0` is wrong and removes it. The `5` is never checked, and is then used as the column count.

- Do not swap the two. The `5` would be removed and the order would go back to the default.
- Rows fill from the bottom: characters 1–5 are the bottom row, 6–10 the row above, and so on.
- A HeliBoard update could close this gap. Long lists would then probably show as one wide row or in the default order.

The `(` and `)` keys are a special case: HeliBoard adds its own flag to them, so these two flags would have no effect there.

### Fixed accent positions

Every letter popup uses the same grid, so an accent is always in the same place. Row 1 is the bottom row.

| Row | Col 1 | Col 2 | Col 3 | Col 4 | Col 5 |
|---|---|---|---|---|---|
| 4 | ǘ | ǜ | ǚ | ǖ | special (æ œ ə ı ß ð þ ĳ) |
| 3 | ring | ogonek | cedilla | comma below | stroke |
| 2 | breve | tilde | diaeresis | dot above (and ŀ) | macron |
| 1 | acute | double acute | grave | circumflex | caron |

- Gaps are blank entries written `"<space>|"`: a label that types an empty string.
- Each blank in one list needs a **different** space character (`\u00A0`, `\u2000`, `\u3000` and so on), or HeliBoard merges them.
- Every list is padded to a multiple of 5, and `N` in the flag counts the blanks too.
- Empty rows above the last used one are left out.

The number row does not use this grid.

### How reliable this is

These notes come from reading HeliBoard's source in December 2026, mainly `latin/utils/PopupKeysUtils.kt`, `keyboard/Key.java` and `keyboard/PopupKeysKeyboard.java`. The single flag has been tried on a phone; the two-flag rows of 5 and the blank entries have not been confirmed there yet.

### Importing changes

After editing `Heliboard`, import the layout into HeliBoard again.
