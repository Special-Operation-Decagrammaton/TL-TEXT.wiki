This documentation covers the formatting and syntax rules for the **TextJp** column. This column is used exclusively for localized Japanese dialogue, player choices, and UI text.

---

## 1. Localized Dialogue Basics

The text entered in this column is what appears in the game's text box when the language is set to Japanese. 

*   **Line Breaks**: Use the `#n` tag to force a newline.
    *   *Example:* `お疲れ様です、先生。#n今日も一日頑張りましょう！`
*   **Player Replacement**: Use tags to automatically insert player information.
    *   *Example:* `[USERNAME]先生、お待ちしておりました。`

---

## 2. Special Formatting Tags

These tags can be used within dialogue strings to modify the appearance or behavior of the text.

| Tag | Result |
| :--- | :--- |
| `[USERNAME]` | Replaces with the player's profile name. |
| `[CALLNAME]` | Replaces with the player's honorific (e.g. 先生). |
| `[HEXCODE]...[-]` | Changes the text color. (e.g., `[FF0000]警告[-]` for Red). |
| `#n` | Inserts a newline character. |
| `[log=Name]...[/log]` | Attributes a specific name to the speaker in the history log without showing a nameplate on screen. |

---

## 3. Player Choices (Selections)

Choices are defined using bracketed tags at the end of a dialogue line or as standalone entries.

*   **Standard Choice `[s]`**: Displays a button. Text remains in the dialogue log.
    *   *Format:* `[s]\"選択肢のテキスト\"`
*   **Hidden Selection `[ns]`**: Displays a button, but text is **not** repeated in the log.
    *   *Format:* `[ns]\"選択肢のテキスト\"`
*   **Targeting**: Includes a specific jump ID.
    *   *Format:* `[s101]\"あっちに行ってみよう\"`

---

## 4. Multi-Part Entries

Some entries (like Titles or Screen Overlays) require multiple segments of text separated by semicolons (`;`).

*   **Episode Titles**: `[Chapter Number];[Chapter Title]`
    *   *Example:* `第1話;シャーレへようこそ`
*   **Narrative Overlays**: Cinematic subtitles or location text.
    *   *Example:* `数日後……`

---

## 5. Practical Formatting Examples

### Basic Dialogue with Newline
`[USERNAME]先生、お仕事の時間ですよ。#n準備はいいですか？`

### Log Override (L2D/Bond Story)
`[log=ケイ 교복]お会いできて嬉しいです、[USERNAME]様。[/log]`
*(On screen: dialogue only. In log: speaker identified as Kay School Uniform)*

### Color-Coded System Message
`[FF6666]警告：システムが一時的に停止しています[-]`

### More Dialogue Choice
`[ns1]\"マカロン\"\n[ns2]\"クッキー\"`