# Excel Localization Documentation

This document provides a comprehensive guide to the translation and localization files used for the game’s text assets. All localization files follow a **TOML-based format** where specific keys or IDs are mapped to text strings.

### 🔍 Student ID Lookup
Many files in this repository (Sections 6–10) use numerical **Character IDs** (e.g., `10129`, `10015`) as filenames or key prefixes. If you do not know which student a file belongs to, you can look up the ID on **[SchaleDB Students List](https://schaledb.com/student)**.

*   **Dont forget to enable "Show Item IDs" in SchaleDB Settings to see the Character IDs.**

---

## 1. ScenarioCharacterNameExcel
Used for translating Character names and Club names appearing specifically within the game story.

*   **Format:** `KEY-PROPERTY = "TEXT"` (The Key is a unique hash).
*   **Available Properties:** `NameJP`, `NicknameJP`

### Example
```toml
# Raw
2552765017-NameJP = "カノエ"
2552765017-NicknameJP = "オカルト研究会"

# Translated
2552765017-NameJP = "Kanoe"
2552765017-NicknameJP = "Occult Research Society"
```

---

## 2. LocalizeSkillExcel
Used for translating skill names and their corresponding descriptions.

*   **Format:** `KEY-PROPERTY = "TEXT"` (The Key is a unique hash).
*   **Available Properties:** `NameJP`, `DescriptionJp`

### Example
```toml
# Raw
2076841881-NameJp = "私は抗い続けます！"
2076841881-DescriptionJp = "会心ダメージ率を[c][007eff]14%[-][/c]増加"

# Translated
2076841881-NameJp = "I Will Keep Resisting!"
2076841881-DescriptionJp = "Increases Crit Damage by [c][007eff]14%[-][/c]"
```

---

## 3. LocalizeExcel
Used for general UI text, including Main Screen elements, popups, and generic descriptions.

*   **Format:** `KEY = "TEXT"` (The Key is a unique hash).

### Example
```toml
# Raw
961292126 = "第30任務"
1031455859 = "#街 #芸術 #文化 #広場"

# Translated
961292126 = "Mission 30"
1031455859 = "#Street #Art #Culture #Plaza"
```

---

## 4. LocalizeEtcExcel
Used for translating specific entities like Character Names (in lists), Items, Furniture, Gacha banners, and Mission descriptions.

*   **Format:** `KEY-PROPERTY = "TEXT"` (The Key is a unique hash).
*   **Available Properties:** `NameJP`, `DescriptionJp`

### Example
```toml
# Raw
1188045821-NameJp = "タカネ"
1188045821-DescriptionJp = "こちらの生徒さんを受け入れることができます。"

# Translated
1188045821-NameJp = "Takane"
1188045821-DescriptionJp = "You can recruit this student."
```

---

## 5. ScenarioScript
Contains scripts for game stories (Main, Sub, Bond, and Event stories). Files are split by **Group ID** (e.g., `1013502.toml`).

### Catalog for GroupIds
```bash
1EE = Introduction
2EE = Total Assault + Boss Introduction
3EE = Tactical Challenge Introduction
4EE = Shop Introduction
5EE = Crafting Introduction
6EE = Joint Firing Drill Introduction
7EE = Tasks Introduction
8EE = Grand Assault Introduction
9EE = Final Restriction Introduction
CCEE = Club Story
VCCEE = Main Story (School Volume)
VVCCEE = Main Story+ (Volume F)
1XXXXEE - 2XXXXEE = Character Bond Story
100XXXXX = Event Story
110XXXXX= Minigame Story
70XXXXXX = Mini Story
80XXXXXX = Valentine Story
90XXXXXX = Special Story (Volume Ex)
XXX00XXXXXX = Mini Open World Story

V = Volume
C = Chapter
E = Episode
```

*   **Format:** `GROUPID-LINES = "TEXT"`
*   **Note:** Missing line numbers are usually reserved for game engine scripts (scenes, effects, etc.).

### Example
```toml
# Raw
1013502-1 = "ストレス解消 "
1013502-3 = "……。"

# Translated
1013502-1 = "Stress Relief"
1013502-3 = "...."
```

---

## 6. LocalizeCharProfileExcel
Used for student profile information. Files are split by **Character ID** (e.g., `10129.toml`).

*   **Format:** `CHARACTERID-PROPERTY = "TEXT"`
*   **Available Properties:**
    `BirthdayJp`, `CharacterAgeJp`, `CharacterSSRNewJp`, `FamilyNameJp`, `FullNameJp`, `HobbyJp`, `PersonalNameJp`, `ProfileIntroductionJp`, `SchoolYearJp`, `StatusMessageJp`, `WeaponDescJp`, `WeaponNameJp`

### Example
```toml
# Raw
10129-BirthdayJp = "8月31日"
10129-CharacterAgeJp = "16歳"

# Translated
10129-BirthdayJp = "August 31st"
10129-CharacterAgeJp = "16 years old"
```

---

## 7. CharacterVoiceSubtitleExcel
Contains subtitles for character voice lines triggered during combat. Files are split by **Character ID**.

*   **Format:** `CHARACTERID-PROPERTY-LINES = "TEXT"`
*   **Available Properties:** 
    `CVGroup_Battle_Buffed_X`, `CVGroup_Battle_Covered_X`, `CVGroup_Battle_Defense_X`, `CVGroup_Battle_In_X`, `CVGroup_Battle_Move_X`, `CVGroup_Battle_Recovery_X`, `CVGroup_Battle_TacticalAction_X`, `CVGroup_Battle_Victory_X`, `CVGroup_CommonSkill`, `CVGroup_CommonSkill_X`, `CVGroup_ExSkill_X`, `CVGroup_ExSkill_Level_X`, `CVGroup_Formation_In_X`, `CVGroup_Formation_Select`, `CVGroup_FormchangeX_Battle_Buffed_X`, `CVGroup_FormchangeX_Battle_Defense_X`, `CVGroup_FormchangeX_Battle_In_X`, `CVGroup_FormchangeX_Battle_Move_X`, `CVGroup_FormchangeX_Battle_Recovery_X`, `CVGroup_FormchangeX_Battle_TacticalAction_X`, `CVGroup_FormchangeX_Battle_Victory_X`, `CVGroup_FormchangeX_CommonSkill`, `CVGroup_FormchangeX_ExSkill_X`, `CVGroup_FormchangeX_ExSkill_Level_X`, `CVGroup_FormchangeX_Formation_In_X`, `CVGroup_FormchangeX_Formation_Select`, `CVGroup_FormchangeX_Formchange`, `CVGroup_FormchangeX_Tactic_In_X`, `CVGroup_FormchangeX_Tactic_Victory_X`, `CVGroup_Growup_X`, `CVGroup_Relationship_Up_X`, `CVGroup_Summon_Retreat_XX`, `CVGroup_Tactic_In_X`, `CVGroup_Tactic_Victory_X` (X denotes an index number).

### Example
```toml
# Raw
10129-CVGroup_Battle_Buffed_1-1 = "支援、受け取りました！"
10129-CVGroup_Battle_Covered_1-1 = "隠れます！"

# Translated
10129-CVGroup_Battle_Buffed_1-1 = "Support received!"
10129-CVGroup_Battle_Covered_1-1 = "I'll take cover!"
```

---

## 8. CharacterDialogSubtitleExcel
Contains subtitles for non-battle voice lines, such as Cafe interactions, Gacha pulls, and Event shops. Files are split by **Character ID**.

*   **Format:** `CHARACTERID-PROPERTY-LINES = "TEXT"`
*   **Available Properties:**
    `CVGroup_Cafe_IdleX`, `CVGroup_CharacterGet_IdleX`, `CVGroup_UICarrierBridge_EnterX`, `CVGroup_UICarrierBridge_IdleX`, `CVGroup_UICarrierHangar_EnterX`, `CVGroup_UICarrierHangar_IdleX`, `CVGroup_UICarrierLobby_EnterX`, `CVGroup_UICarrierLobby_IdleX`, `CVGroup_UIEventBoxGachaShop_BoxGachaFinishX`, `CVGroup_UIEventBoxGachaShop_BoxGachaPrizeX`, `CVGroup_UIEventBoxGachaShop_EnterX`, `CVGroup_UIEventBoxGachaShop_IdleX`, `CVGroup_UIEventCardShop_EnterX`, `CVGroup_UIEventCardShop_IdleX`, `CVGroup_UIEventCardShop_PrizeX`, `CVGroup_UIEventFieldMission_BuyX`, `CVGroup_UIEventFieldMission_EnterX`, `CVGroup_UIEventFieldMission_IdleX`, `CVGroup_UIEventFieldMission_InteractionX`, `CVGroup_UIEventFortuneGachaShop_EnterX`, `CVGroup_UIEventFortuneGachaShop_IdleX`, `CVGroup_UIEventFortuneGachaShop_LuckX`, `CVGroup_UIEventFortuneGachashop_Card_EnterX`, `CVGroup_UIEventFortuneGachashop_Card_IdleX`, `CVGroup_UIEventFortuneGachashop_Card_LuckX`, `CVGroup_UIEventFortuneGachashop_Cooking_EnterX`, `CVGroup_UIEventFortuneGachashop_Cooking_IdleX`, `CVGroup_UIEventFortuneGachashop_Cooking_LuckX`, `CVGroup_UIEventFortuneGachashop_Garapon_EnterX`, `CVGroup_UIEventFortuneGachashop_Garapon_IdleX`, `CVGroup_UIEventFortuneGachashop_Garapon_LuckX`, `CVGroup_UIEventFortuneGachashop_Ramen_EnterX`, `CVGroup_UIEventFortuneGachashop_Ramen_IdleX`, `CVGroup_UIEventFortuneGachashop_Ramen_LuckX`, `CVGroup_UIEventLobby_EnterX`, `CVGroup_UIEventLobby_IdleX`, `CVGroup_UIEventMiniGameMission_BuyX`, `CVGroup_UIEventMiniGameMission_EnterX`, `CVGroup_UIEventMiniGameMission_IdleX`, `CVGroup_UIEventMiniGameMission_InteractionX`, `CVGroup_UIEventMission_BuyX`, `CVGroup_UIEventMission_EnterX`, `CVGroup_UIEventMission_IdleX`, `CVGroup_UIEventMission_InteractionX`, `CVGroup_UIEventShop_BuyX`, `CVGroup_UIEventShop_EnterX`, `CVGroup_UIEventShop_IdleX`, `CVGroup_UIEventTreasure_EnterX`, `CVGroup_UIEventTreasure_FindTreasureX`, `CVGroup_UIEventTreasure_GetTreasureX`, `CVGroup_UIEventTreasure_IdleX`, `CVGroup_UIEventTreasure_RoundRenewalX`, `CVGroup_UIMiniEventBoxGachaShop_BoxGachaFinishX`, `CVGroup_UIMiniEventBoxGachaShop_BoxGachaPrizeX`, `CVGroup_UIMiniEventBoxGachaShop_EnterX`, `CVGroup_UIMiniEventBoxGachaShop_IdleX`, `CVGroup_UIMiniEventLobby_EnterX`, `CVGroup_UIMiniEventLobby_IdleX`, `CVGroup_UIMiniEventShop_BuyX`, `CVGroup_UIMiniEventShop_EnterX`, `CVGroup_UIMiniEventShop_IdleX`, `CVGroup_UISpecialOperationLobby_CollectionOpenX`, `CVGroup_UISpecialOperationLobby_EnterX`, `CVGroup_UISpecialOperationLobby_IdleX`, `CVGroup_UISpecialOperationLobby_StoryOpenX`, `CVGroup_UITitle_IdleX`, `CVGroup_WeaponGet_IdleX` (X denotes an index number).

### Example
```toml
# Raw
10129-CVGroup_UITitle_Idle1-1 = "ブルーア、アーカイ……ブ。"
10129-CVGroup_CharacterGet_Idle1-1 = "こ、これも自警団任務の延長……です。\nトリニティと先生の安全のために、尽力いたします。"

# Translated
10129-CVGroup_UITitle_Idle1-1 = "Blue Ar...chive."
10129-CVGroup_CharacterGet_Idle1-1 = "Th-this is also an extension of the Vigilante Committee's mission...\nI will do my best for the safety of Trinity and you, Sensei."
```

---

## 9. CharacterDialogExcel & EventExcel
Used for the floating dialog text boxes on the main screen (Lobby) and Event screens for character sprites or Live2D models. Files are split by **Character ID**.

*   **Format:** `CHARACTERID-LINES = "TEXT"`

### Example
```toml
# Raw
10015-10 = "今日の任務は、\nなんでしょう？"
10015-20 = "あっ、お片づけは、\nアリスの\n担当でしたね……。"

# Translated
10015-10 = "What's today's mission?"
10015-20 = "Oh, Aris was in charge of cleaning up..."
```

---

## 10. AcademyMessangerExcel
Used for translating the in-game messaging system (Chat/Messenger) dialogues. Files are split by **Character ID**.

*   **Format:** `CHARACTERID-LINES = "TEXT"`

### Example
```toml
# Raw
10135-101350010 = "先生、少しよろしいですか？"
10135-101350020 = "どうしたのケイちゃん？"

# Translated
10135-101350010 = "Sensei, may I have a moment of your time?"
10135-101350020 = "What's the matter, Kei-chan?"
```