# Excel Localization Documentation

This document provides a comprehensive guide to the translation and localization files used for the game’s text assets. All localization files follow a **TOML-based format** where specific keys or IDs are mapped to text strings.

### 📁 Output Structure
Localization files are dumped either as **standalone single TOML files** or organized into **directories of TOML files** (split by Character ID, Group ID, or Costume ID):
* **Single TOML Files:** Placed directly in the localization root (e.g., `LocalizeExcel.toml`, `LocalizeSkillExcel.toml`, `CharacterDialogFieldExcelTable.toml`).
* **Directories of TOML Files:** Folders containing split files (e.g., `ScenarioScript/<GroupId>.toml`, `CharacterDialogExcel/<CharacterId>.toml`).

### 🔍 Student ID Lookup
Many files in this repository use numerical **Character IDs** (e.g., `10129`, `10015`) as filenames or key prefixes. If you do not know which student a file belongs to, you can look up the ID on **[SchaleDB Students List](https://schaledb.com/student)**.

* **Don't forget to enable "Show Item IDs" in SchaleDB Settings to see the Character IDs.**

---

## 1. ScenarioCharacterNameExcel
Used for translating Character names and Club names appearing specifically within the game story.

* **File:** `ScenarioCharacterNameExcel.toml` (Single File)
* **Format:** `KEY-PROPERTY = "TEXT"` (The Key is a unique hash).
* **Available Properties:** `NameJP`, `NicknameJP`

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
Used for translating standard student skill names, skill descriptions, and skill invoke popups.

* **File:** `LocalizeSkillExcel.toml` (Single File)
* **Format:** `KEY-PROPERTY = "TEXT"` (The Key is a unique hash).
* **Available Properties:** `NameJp`, `DescriptionJp`, `SkillInvokeLocalizeJp`

### Example
```toml
# Raw
2076841881-NameJp = "私は抗い続けます！"
2076841881-DescriptionJp = "会心ダメージ率を[c][007eff]14%[-][/c]増加"
2076841881-SkillInvokeLocalizeJp = "抗い続けます！"

# Translated
2076841881-NameJp = "I Will Keep Resisting!"
2076841881-DescriptionJp = "Increases Crit Damage by [c][007eff]14%[-][/c]"
2076841881-SkillInvokeLocalizeJp = "I will keep resisting!"
```

---

## 3. LocalizeSkillNewExcel
Used for translating newer skill format entries (skill names, descriptions, and invoke popups).

* **File:** `LocalizeSkillNewExcel.toml` (Single File)
* **Format:** `KEY-PROPERTY = "TEXT"` (The Key is a unique hash).
* **Available Properties:** `NameJp`, `DescriptionJp`, `SkillInvokeLocalizeJp`

### Example
```toml
# Raw
100101-NameJp = "精密射撃"
100101-DescriptionJp = "敵1人に対して攻撃力分のダメージ"
100101-SkillInvokeLocalizeJp = "ロックオン"

# Translated
100101-NameJp = "Precision Shot"
100101-DescriptionJp = "Deals damage to 1 enemy based on ATK"
100101-SkillInvokeLocalizeJp = "Locked On"
```

---

## 4. LocalizeSkillEffectExcel
Used for translating skill effect names, descriptions, and suffix texts (e.g. status effects, buffs/debuffs).

* **File:** `LocalizeSkillEffectExcel.toml` (Single File)
* **Format:** `KEY-PROPERTY = "TEXT"` (The Key is a unique hash).
* **Available Properties:** `SkillEffectNameJp`, `SkillEffectDescriptionJp`, `SuffixTextJp`

### Example
```toml
# Raw
10001-SkillEffectNameJp = "攻撃力増加"
10001-SkillEffectDescriptionJp = "攻撃力が上昇します。"
10001-SuffixTextJp = "増加"

# Translated
10001-SkillEffectNameJp = "ATK Boost"
10001-SkillEffectDescriptionJp = "Increases Attack."
10001-SuffixTextJp = "Boost"
```

---

## 5. LocalizeExcel
Used for general UI text, including Main Screen elements, popups, buttons, and generic descriptions.

* **File:** `LocalizeExcel.toml` (Single File)
* **Format:** `KEY = "TEXT"` (The Key is a unique hash).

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

## 6. LocalizeErrorExcel
Used for translating system and error messages (network errors, input validation, server alerts).

* **File:** `LocalizeErrorExcel.toml` (Single File)
* **Format:** `KEY = "TEXT"` (The Key is a unique hash).

### Example
```toml
# Raw
100001 = "ネットワークエラーが発生しました。"
100002 = "セッションがタイムアウトしました。"

# Translated
100001 = "A network error has occurred."
100002 = "The session has timed out."
```

---

## 7. LocalizeEtcExcel
Used for translating specific entities like Character Names (in lists), Items, Furniture, Gacha banners, and Mission descriptions.

* **File:** `LocalizeEtcExcel.toml` (Single File)
* **Format:** `KEY-PROPERTY = "TEXT"` (The Key is a unique hash).
* **Available Properties:** `NameJp`, `DescriptionJp`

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

## 8. LocalizeGachaShopExcel
Used for translating recruitment banner titles, sub-banners, tabs, and gacha descriptions.

* **File:** `LocalizeGachaShopExcel.toml` (Single File)
* **Format:** `GACHASHOPID-PROPERTY = "TEXT"`
* **Available Properties:** `TabNameJp`, `TitleNameJp`, `SubTitleJp`, `GachaDescriptionJp`

### Example
```toml
# Raw
90061001-TabNameJp = "★3確定（爆発）"
90061001-TitleNameJp = "★3生徒確定募集（爆発タイプ）"
90061001-SubTitleJp = "爆発タイプの★3生徒が1人確定！"
90061001-GachaDescriptionJp = "爆発タイプの★3生徒を確実に仲間に迎えましょう。"

# Translated
90061001-TabNameJp = "3★ Guaranteed (Explosive)"
90061001-TitleNameJp = "3★ Student Guaranteed Recruitment (Explosive Type)"
90061001-SubTitleJp = "Guarantees one 3★ Explosive student!"
90061001-GachaDescriptionJp = "Recruit a guaranteed 3★ Explosive-type student to your team."
```

---

## 9. ScenarioScript
Contains scripts for game stories (Main, Sub, Bond, and Event stories). Files are split into a directory by **Group ID** (e.g., `ScenarioScript/1013502.toml`).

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
110XXXXX = Minigame Story
70XXXXXX = Mini Story
80XXXXXX = Valentine Story
90XXXXXX = Special Story (Volume Ex)
XXX00XXXXXX = Mini Open World Story

V = Volume
C = Chapter
E = Episode
```

* **Format:** 
  * `GROUPID-LINE = "TEXT"` for spoken dialogue text.
  * `GROUPID-LINE-SCR = "TEXT"` optional tag for game engine script text (e.g. player choices, narrator commands `#na;`, `#q;`).
* **Note:** Missing line numbers are reserved for game engine commands without readable dialogue.

### Example
```toml
# Raw
1013502-1 = "ストレス解消 "
1013502-3 = "……。"
1013502-5-SCR = "[s1]話を聞く"

# Translated
1013502-1 = "Stress Relief"
1013502-3 = "...."
1013502-5-SCR = "[s1]Listen to her"
```

---

## 10. LocalizeCharProfileExcel
Used for student profile information. Files are split into a directory by **Character ID** (e.g., `LocalizeCharProfileExcel/10129.toml`).

* **Format:** `CHARACTERID-PROPERTY = "TEXT"`
* **Available Properties:**
  `BirthdayJp`, `CharacterAgeJp`, `CharacterSSRNewJp`, `ClubNameForGachaJp`, `FamilyNameJp`, `FullNameJp`, `HobbyJp`, `PersonalNameJp`, `ProfileIntroductionJp`, `SchoolYearJp`, `StatusMessageJp`, `WeaponDescJp`, `WeaponNameJp`

### Example
```toml
# Raw
10129-BirthdayJp = "8月31日"
10129-CharacterAgeJp = "16歳"
10129-ClubNameForGachaJp = "正義実現委員会"

# Translated
10129-BirthdayJp = "August 31st"
10129-CharacterAgeJp = "16 years old"
10129-ClubNameForGachaJp = "Justice Realization Committee"
```

---

## 11. CharacterVoiceSubtitleExcel
Contains subtitles for character voice lines triggered during combat and battle events. Files are split into a directory by **Character ID** (e.g., `CharacterVoiceSubtitleExcel/10129.toml`).

* **Format:** `CHARACTERID-CVGROUP-LINE = "TEXT"`
* **Available Properties:** 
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

## 12. CharacterDialogSubtitleExcel
Contains subtitles for non-battle voice lines (Cafe interactions, Gacha pulls, Title screen, and Event shops). Files are split into a directory by **Character ID** (e.g., `CharacterDialogSubtitleExcel/10129.toml`).

* **Format:** `CHARACTERID-CVGROUP-LINE = "TEXT"`
* **Available Properties:**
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

## 13. CharacterDialogExcel
Used for floating lobby and interaction dialog text boxes for character sprites or Live2D models. Files are split into a directory by **Character ID** (e.g., `CharacterDialogExcel/10015.toml`).

* **Format:** `CHARACTERID-DISPLAYORDER-INDEX = "TEXT"`
* **Note:** Sequential `INDEX` prevents collisions when a character has multiple dialogue lines under the same `DisplayOrder`.

### Example
```toml
# Raw
10015-10-1 = "今日の任務は、\nなんでしょう？"
10015-20-1 = "あっ、お片づけは、\nアリスの\n担当でしたね……。"

# Translated
10015-10-1 = "What's today's mission?"
10015-20-1 = "Oh, Aris was in charge of cleaning up..."
```

---

## 14. CharacterDialogEventExcel
Used for special dialogue appearing during seasonal and limited-time events. Files are split into a directory by **Original Character ID** (e.g., `CharacterDialogEventExcel/10001.toml`).

* **Format:** `CHARACTERID-EVENTID-DISPLAYORDER-INDEX = "TEXT"`
* **Note:** Uses `EventID` and sequential `INDEX` to prevent dialogue from multiple different events or rerun events from colliding.

### Example
```toml
# Raw
10001-701-10130-1 = "お帰りなさい、先生。また会えて嬉しいわ。"
10001-701-10140-1 = "ふわぁ……眠い……。"

# Translated
10001-701-10130-1 = "You're back, Sensei. Nice to see you again."
10001-701-10140-1 = "Ugh... Sleepy..."
```

---

## 15. CharacterDialogBattlePassExcel
Used for character dialogue shown on the Battle Pass (Grand Campaign / Guide Mission) screens. Files are split into a directory by **Costume Unique ID** (e.g., `CharacterDialogBattlePassExcel/1000101.toml`).

* **Format:** `COSTUMEUNIQUEID-DISPLAYORDER = "TEXT"`

### Example
```toml
# Raw
1000101-10 = "作戦準備、完了しています。"
1000101-20 = "先生、次の任務の指示をお願いします。"

# Translated
1000101-10 = "Operation preparations are complete."
1000101-20 = "Sensei, please give instructions for the next mission."
```

---

## 16. CharacterDialogFieldExcelTable
Used for dialogue displayed on mini-open world field maps, exploration modes, and RPG field events.

* **File:** `CharacterDialogFieldExcelTable.toml` (Single File)
* **Format:** `GROUPID-TARGETINDEX-DIALOGTYPE-INDEX = "TEXT"`

### Example
```toml
# Raw
1-1-Talk-1 = "この先には何があるんでしょうか……？"
1-1-Talk-2 = "気をつけて進みましょう、先生。"

# Translated
1-1-Talk-1 = "I wonder what lies ahead...?"
1-1-Talk-2 = "Let's proceed with caution, Sensei."
```

---

## 17. CharacterDialogEmojiExcel
Used for floating emoji dialog bubbles and reaction icons during field interactions.

* **File:** `CharacterDialogEmojiExcel.toml` (Single File)
* **Format:** `GROUPID-TARGETINDEX-DIALOGTYPE-INDEX = "TEXT"`

### Example
```toml
# Raw
10-1-Emoji-1 = "！"
10-2-Emoji-1 = "？"

# Translated
10-1-Emoji-1 = "!"
10-2-Emoji-1 = "?"
```

---

## 18. AcademyMessangerExcel
Used for translating the in-game MomoTalk messaging system (Chat/Messenger) dialogues. Files are split into a directory by **Character ID** (e.g., `AcademyMessangerExcel/10135.toml`).

* **Format:** `CHARACTERID-ID = "TEXT"`

### Example
```toml
# Raw
10135-101350010 = "先生、少しよろしいですか？"
10135-101350020 = "どうしたのケイちゃん？"

# Translated
10135-101350010 = "Sensei, may I have a moment of your time?"
10135-101350020 = "What's the matter, Kei-chan?"
```

---

## 19. TutorialCharacterDialogExcel
Used for introductory tutorial and guide dialogues spoken by tutorial guide characters (e.g. Rin, Sora, Arona).

* **File:** `TutorialCharacterDialogExcel.toml` (Single File)
* **Format:** `VOICEID-Localize = "TEXT"`

### Example
```toml
# Raw
10001-Localize = "先生、シャーレへようこそ！"
10002-Localize = "まずは基本操作を確認しましょう。"

# Translated
10001-Localize = "Welcome to Schale, Sensei!"
10002-Localize = "First, let's go over the basic controls."
```