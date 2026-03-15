# Scenario Script Formatting Documentation (ScriptKr)

This documentation outlines the formatting rules and command logic for the **ScriptKr** column. This column acts as the primary engine for scenario flow, character control, and visual effects.

---

## 1. Command Syntax Structure

Commands in the `ScriptKr` column follow a specific delimited pattern:
*   **Standard Commands**: Start with `#` (e.g., `#[command];[param1];[param2]`)
*   **Slot Commands**: Start with a character position number or alias (e.g., `[Slot];[Name];[FaceID];[Dialogue]`)

---

## 2. Character & Dialogue Logic

Characters are managed through "Slots" which determine their position on the screen.

### A. Position Slots
*   **Front Row**: `1`, `2`, `3`, `4`, `5`
*   **Back Row**: `b1`, `b2`, `b3`
*   **Group Aliases**: `all` (Entire screen), `all_f` (All front), `all_b` (All back).

### B. Slot Command Format
`[Slot];[CharacterName];[FaceID];[Dialogue]`
*   *Example:* `1;Arona;02;Welcome back, Sensei!`
*   If only changing expression: `1;Arona;04;`

### C. Narrative (No Sprite)
*   **`#na`**: Used for system text or narrator dialogue where no character sprite is highlighted.
    *   *Format:* `#na;[Name];[Text]` or `#na;[Text]`

---

## 3. Visual & Flow Commands

### A. Flow Control
*   **`#wait;[ms]`**: Pauses script execution for a specific duration in milliseconds.
*   **`#next`**: Forces the script to wait for a user tap before proceeding to the next row.
*   **`#all;hide`**: Immediately removes all character sprites and UI elements from the screen.

### B. Character Behaviors & Actions
These are used in the second parameter of a slot command to trigger movements or animations.
*   **Behaviors (Movement)**:
    *   `a` / `d`: Appear or Disappear instantly.
    *   `al` / `ar`: Appear by moving in from the Left or Right.
    *   `dl` / `dr`: Disappear by moving out to the Left or Right.
    *   `m1`-`m5` / `mb1`-`mb3`: Move the character currently in the slot to a new target slot.
*   **Actions (Animations)**:
    *   `shake`, `jump`, `hophop`, `greeting`, `stiff`, `falldownl`, `falldownr`.

### C. Screen Text (ST) Overlays
Used for cinematic text, subtitles, or "Screen Effects" (L2D Bond Stories).
*   **`#st`**: Left-aligned overlay.
*   **`#stm`**: Center-aligned overlay.
*   **`#str`**: Right-aligned overlay.
*   *Format:* `#[type];[position];[effect];[size];[text]`
*   **`#clearST`**: Clears overlays. Use `#clearST;smooth` for a fade-out.

---

## 4. Special Logic Tags

These tags are processed within the dialogue strings or narrative fields.

| Tag | Logic Result |
| :--- | :--- |
| `[USERNAME]` | Fetches and displays the player's account nickname. |
| `[CALLNAME]` | Fetches and displays the player's designated title (e.g., Sensei). |
| `#n` | Logic-level line break (replaced by `\n` at runtime). |
| `[log=Name]...[/log]` | **Backlog Override**: Attributes the text to `Name` in the History log while keeping the on-screen UI clean. |
| `[s][GroupID]Text` | Generates a branching selection button. |
| `[ns][GroupID]Text` | Generates a "No-Script" selection button (text is not repeated in the log). |

---

## 5. Camera & Environment

*   **Background Shakes**: `#bgshake`
*   **Zoom/Camera Positioning**:
    *   `#zmc`: Center Zoom
    *   `#zmlt` / `#zmlb`: Left-Top / Left-Bottom Zoom
    *   `#zmrt` / `#zmrb`: Right-Top / Right-Bottom Zoom
*   **Visual Effects**: `#fx;[EffectName];[X];[Y]`
*   **Location Splash**: `#place;[Text]` (Displays location name overlay).

---

## 6. Media & Script Termination

*   **`#video;[VideoID]`**: Plays a specific video asset.
*   **`#timeline;[ResPath]`**: Triggers a Unity Timeline asset for scripted cinematic sequences.
*   **`#ending;[Text]`**: Finalizes the scenario sequence with a "The End" display.
*   **`#continued`**: Displays the "To Be Continued" splash screen.