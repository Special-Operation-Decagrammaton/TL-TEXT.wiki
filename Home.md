## Welcome to the TL-TEXT Wiki

Welcome to the official documentation for the **TL-TEXT** project. This repository is dedicated to the systematic translation and localization of 😭 game scenario data. 

This wiki provides the technical specifications required to maintain script logic integrity while localizing dialogue and UI text.

---

### 📂 Documentation Index

#### 1. [Excel Localization](https://github.com/Special-Operation-Decagrammaton/TL-TEXT/wiki/Excel-Localization)
Learn about the structure of the `ScenarioScriptExcel` tables. This section covers how the game engine reads the relationship between Group IDs, Selection Groups, and Asset IDs.

#### 2. [Text Formatting (TextJp)](https://github.com/Special-Operation-Decagrammaton/TL-TEXT/wiki/Text-Formatting)
A comprehensive guide for the **TextJp** column. Covers dialogue syntax, player name tags (`[USERNAME]`), color codes, and selection button formatting. Use this to ensure localized text displays correctly in-game.

#### 3. [Script Formatting (ScriptKr)](https://github.com/Special-Operation-Decagrammaton/TL-TEXT/wiki/Script-Formatting)
Technical documentation for the **ScriptKr** logic column. This is essential for translators and editors to understand character slot movements, expressions, screen overlays (`#st`), and advanced engine commands like `#video` or `#timeline`.

#### 4. [Frequently Asked Questions (FAQ)](https://github.com/Special-Operation-Decagrammaton/TL-TEXT/wiki/FAQ)
Answers common questions regarding repository architecture (`TL-TEXT` vs `RAW-TEXT`), automated `main` branch key filtering, branch pipelines (`en-ori`, `en-ext`, regional fallbacks), and scenario desync/softlocks.