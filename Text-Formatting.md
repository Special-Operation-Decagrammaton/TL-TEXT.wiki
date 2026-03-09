This documentation covers the formatting and syntax rules for the **TextJp** column. This column is used exclusively for localized Japanese dialogue, player choices, and UI text.

---

## 1. Localized Dialogue Basics

The text entered in this column is what appears in the game's text box when the language is set to Japanese. 

*   **Line Breaks**: Use the `#n` tag to force a newline.
    *   *Example:* `お疲れ様です、先生。#n今日も一日頑張りましょう！`
*   **Player Name**: Use the `[USERNAME]` tag to automatically insert the player's chosen name.
    *   *Example:* `[USERNAME]先生、お待ちしておりました。`

---

## 2. Special Formatting Tags

These tags can be used within dialogue strings to modify the appearance of the text.

| Tag | Result |
| :--- | :--- |
| `[USERNAME]` | Replaces with the player's profile name. |
| `[HEXCODE]...[-]` | Changes the text color. (e.g., `[FF0000]警告[-]` for Red). |
| `#n` | Inserts a newline character. |

---

## 3. Player Choices (Selections)

Choices are defined using bracketed tags at the end of a dialogue line or as standalone entries.

*   **Standard Choice `[s]`**: Displays a button. After the player clicks it, the text typically remains in the dialogue log.
    *   *Format:* `[s]\"選択肢のテキスト\"`
*   **Hidden Selection `[ns]`**: Displays a button, but the text is **not** repeated in the dialogue log after selection.
    *   *Format:* `[ns]\"選択肢のテキスト\"`
*   **Targeting**: If a choice needs to jump to a specific branch, a number can be included.
    *   *Format:* `[s101]\"あっちに行ってみよう\"`

---

## 4. Multi-Part Entries

Some entries (like Titles or Screen Overlays) require multiple segments of text. These must be separated by a semicolon (`;`) to match the logic structure.

*   **Episode Titles**: `[Chapter Number];[Chapter Title]`
    *   *Example:* `第1話;シャーレへようこそ`
*   **Narrative Overlays**: If the text is used for cinematic subtitles, simply provide the translation.
    *   *Example:* `数日後……`

---

## 5. Practical Formatting Examples

### Basic Dialogue with Newline
`[USERNAME]先生、お仕事の時間ですよ。#n準備はいいですか？`

### More Dialogue Choice
`[ns1]\"マカロン\"\n[ns2]\"クッキー\"`

### Color-Coded System Message
`[FF6666]警告：バッテリー残量が低下しています[-]`

### Localized Location Text
`シャーレ執務室`