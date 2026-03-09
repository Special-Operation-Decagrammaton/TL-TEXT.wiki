## 1. ScenarioCharacterNameExcel
This is an excel for translating Character and Club name which was used in the game story.

Format for this Text:
```toml
KEY-PROPERTY = "TEXT"
# KEY is hashed
```

Available Property
```bash
NameJP
NicknameJP
```

Example
```toml
# Raw
2552765017-NameJP = "カノエ"
2552765017-NicknameJP = "オカルト研究会"

# Translated
2552765017-NameJP = "Kanoe"
2552765017-NicknameJP = "Occult Research Society"
```

## 2. LocalizeSkillExcel
As the name tells, this is an excel for translating skill description.

Format for this Text:
```toml
KEY-PROPERTY = "TEXT"
# KEY is hashed
```

Available Property
```bash
NameJP
DescriptionJp
```

Example
```toml
# Raw
2076841881-NameJp = "私は抗い続けます！"
2076841881-DescriptionJp = "会心ダメージ率を[c][007eff]14%[-][/c]増加"

# Translated
2076841881-NameJp = "I Will Keep Resisting!"
2076841881-DescriptionJp = "Increases Crit Damage by [c][007eff]14%[-][/c]"
```

## 3. LocalizeExcel
This is an excel for translating UI text such as Main Screen Text, Description Text, Popup Text, etc.

Format for this Text:
```toml
KEY = "TEXT"
# KEY is hashed
```

Example
```toml
# Raw
961292126 = "第30任務"
1031455859 = "#街 #芸術 #文化 #広場"

# Translated
961292126 = "Mission 30"
1031455859 = "#Street #Art #Culture #Plaza"
```

## 4. LocalizeEtcExcel
Similiar to `LocalizeExcel` but this is an excel for translating Character Name, Items, Furniture, Gacha, Stage or Mission Description.

Format for this Text:
```toml
KEY-PROPERTY = "TEXT"
# KEY is hashed
```

Available Property
```bash
NameJP
DescriptionJp
```

```toml
# Raw
1188045821-NameJp = "タカネ"
1188045821-DescriptionJp = "こちらの生徒さんを受け入れることができます。"

# Translated
1188045821-NameJp = "Takane"
1188045821-DescriptionJp = "You can recruit this student."
```

## 4. ScenarioScript
This is an excel for translating game story script such as Main Story, Sub Story, Bond Story, Event Story, etc.

For easy management we split and filtered each text by Group Id to its own files.
```
1013502.toml
1013503.toml
```

Format for this Text:
```toml
GROUPID-LINES = "TEXT"
```
The missing lines were game script, used for managing scenario character, scene, effect.

Example
```toml
# Raw
1013502-1 = "ストレス解消 "
1013502-3 = "……。"

# Translated
1013502-1 = "Stress Relief"
1013502-3 = "...."
```

## 5. LocalizeCharProfileExcel
As the name suggests, this is an excel for translating character profile.

For easy management we split and filtered each text by Character Id to its own files.
```
10129.toml
10130.toml
```

Format for this Text:
```toml
CHARACTERID-PROPERTY = "TEXT"
```

Available Property
```bash
BirthdayJp
CharacterAgeJp
CharacterSSRNewJp
FamilyNameJp
FullNameJp
HobbyJp
PersonalNameJp
ProfileIntroductionJp
SchoolYearJp
StatusMessageJp
WeaponDescJp
WeaponNameJp
```

Example
```toml
# Raw
10129-BirthdayJp = "8月31日"
10129-CharacterAgeJp = "16歳"

# Translated
10129-BirthdayJp = "August 31st"
10129-CharacterAgeJp = "16 years old"
```

## 6. CharacterVoiceSubtitleExcel
This is an excel for translating character voice subtitle when its in battle.
It can be previewed in the character voice recap.

For easy management we split and filtered each text by Character Id to its own files.
```
10129.toml
10130.toml
```

Format for this Text:
```toml
CHARACTERID-PROPERTY-LINES = "TEXT"
```

Available Property
```bash
CVGroup_Battle_Buffed_X
CVGroup_Battle_Covered_X
CVGroup_Battle_Defense_X
CVGroup_Battle_In_X
CVGroup_Battle_Move_X
CVGroup_Battle_Recovery_X
CVGroup_Battle_TacticalAction_X
CVGroup_Battle_Victory_X
CVGroup_CommonSkill
CVGroup_CommonSkill_X
CVGroup_ExSkill_X
CVGroup_ExSkill_Level_X
CVGroup_Formation_In_X
CVGroup_Formation_Select
CVGroup_FormchangeX_Battle_Buffed_X
CVGroup_FormchangeX_Battle_Defense_X
CVGroup_FormchangeX_Battle_In_X
CVGroup_FormchangeX_Battle_Move_X
CVGroup_FormchangeX_Battle_Recovery_X
CVGroup_FormchangeX_Battle_TacticalAction_X
CVGroup_FormchangeX_Battle_Victory_X
CVGroup_FormchangeX_CommonSkill
CVGroup_FormchangeX_ExSkill_X
CVGroup_FormchangeX_ExSkill_Level_X
CVGroup_FormchangeX_Formation_In_X
CVGroup_FormchangeX_Formation_Select
CVGroup_FormchangeX_Formchange
CVGroup_FormchangeX_Tactic_In_X
CVGroup_FormchangeX_Tactic_Victory_X
CVGroup_Growup_X
CVGroup_Relationship_Up_X
CVGroup_Summon_Retreat_XX
CVGroup_Tactic_In_X
CVGroup_Tactic_Victory_X

# X corresponds to an index number
```

Example
```toml
# Raw
10129-CVGroup_Battle_Buffed_1-1 = "支援、受け取りました！"
10129-CVGroup_Battle_Covered_1-1 = "隠れます！"

# Translated
10129-CVGroup_Battle_Buffed_1-1 = "Support received!"
10129-CVGroup_Battle_Covered_1-1 = "I'll take cover!"
```

## 7. CharacterDialogSubtitleExcel
This is an excel for translating character dialog subtitle such as Popup Dialog in Character in Event Screen, Cafe Character Dialog Popup, Event Minigame Dialog, Character Gacha Dialog, etc.
It can be previewed in the character voice recap.

For easy management we split and filtered each text by Character Id to its own files.
```
10129.toml
10130.toml
```

Format for this Text:
```toml
CHARACTERID-PROPERTY-LINES = "TEXT"
```

Available Property
```bash
CVGroup_Cafe_IdleX
CVGroup_CharacterGet_IdleX
CVGroup_UICarrierBridge_EnterX
CVGroup_UICarrierBridge_IdleX
CVGroup_UICarrierHangar_EnterX
CVGroup_UICarrierHangar_IdleX
CVGroup_UICarrierLobby_EnterX
CVGroup_UICarrierLobby_IdleX
CVGroup_UIEventBoxGachaShop_BoxGachaFinishX
CVGroup_UIEventBoxGachaShop_BoxGachaPrizeX
CVGroup_UIEventBoxGachaShop_EnterX
CVGroup_UIEventBoxGachaShop_IdleX
CVGroup_UIEventCardShop_EnterX
CVGroup_UIEventCardShop_IdleX
CVGroup_UIEventCardShop_PrizeX
CVGroup_UIEventFieldMission_BuyX
CVGroup_UIEventFieldMission_EnterX
CVGroup_UIEventFieldMission_IdleX
CVGroup_UIEventFieldMission_InteractionX
CVGroup_UIEventFortuneGachaShop_EnterX
CVGroup_UIEventFortuneGachaShop_IdleX
CVGroup_UIEventFortuneGachaShop_LuckX
CVGroup_UIEventFortuneGachashop_Card_EnterX
CVGroup_UIEventFortuneGachashop_Card_IdleX
CVGroup_UIEventFortuneGachashop_Card_LuckX
CVGroup_UIEventFortuneGachashop_Cooking_EnterX
CVGroup_UIEventFortuneGachashop_Cooking_IdleX
CVGroup_UIEventFortuneGachashop_Cooking_LuckX
CVGroup_UIEventFortuneGachashop_Garapon_EnterX
CVGroup_UIEventFortuneGachashop_Garapon_IdleX
CVGroup_UIEventFortuneGachashop_Garapon_LuckX
CVGroup_UIEventFortuneGachashop_Ramen_EnterX
CVGroup_UIEventFortuneGachashop_Ramen_IdleX
CVGroup_UIEventFortuneGachashop_Ramen_LuckX
CVGroup_UIEventLobby_EnterX
CVGroup_UIEventLobby_IdleX
CVGroup_UIEventMiniGameMission_BuyX
CVGroup_UIEventMiniGameMission_EnterX
CVGroup_UIEventMiniGameMission_IdleX
CVGroup_UIEventMiniGameMission_InteractionX
CVGroup_UIEventMission_BuyX
CVGroup_UIEventMission_EnterX
CVGroup_UIEventMission_IdleX
CVGroup_UIEventMission_InteractionX
CVGroup_UIEventShop_BuyX
CVGroup_UIEventShop_EnterX
CVGroup_UIEventShop_IdleX
CVGroup_UIEventTreasure_EnterX
CVGroup_UIEventTreasure_FindTreasureX
CVGroup_UIEventTreasure_GetTreasureX
CVGroup_UIEventTreasure_IdleX
CVGroup_UIEventTreasure_RoundRenewalX
CVGroup_UIMiniEventBoxGachaShop_BoxGachaFinishX
CVGroup_UIMiniEventBoxGachaShop_BoxGachaPrizeX
CVGroup_UIMiniEventBoxGachaShop_EnterX
CVGroup_UIMiniEventBoxGachaShop_IdleX
CVGroup_UIMiniEventLobby_EnterX
CVGroup_UIMiniEventLobby_IdleX
CVGroup_UIMiniEventShop_BuyX
CVGroup_UIMiniEventShop_EnterX
CVGroup_UIMiniEventShop_IdleX
CVGroup_UISpecialOperationLobby_CollectionOpenX
CVGroup_UISpecialOperationLobby_EnterX
CVGroup_UISpecialOperationLobby_IdleX
CVGroup_UISpecialOperationLobby_StoryOpenX
CVGroup_UITitle_IdleX
CVGroup_WeaponGet_IdleX

# X corresponds to an index number
```

Example
```toml
# Raw
10129-CVGroup_UITitle_Idle1-1 = "ブルーア、アーカイ……ブ。"
10129-CVGroup_CharacterGet_Idle1-1 = "こ、これも自警団任務の延長……です。\nトリニティと先生の安全のために、尽力いたします。"

# Translated
10129-CVGroup_UITitle_Idle1-1 = "Blue Ar...chive."
10129-CVGroup_CharacterGet_Idle1-1 = "Th-this is also an extension of the Vigilante Committee's mission...\nI will do my best for the safety of Trinity and you, Sensei."
```

## 8. CharacterDialogExcel & CharacterDialogEventExcel
This excel is for character dialog in main game screen and event in Sprite or L2D form.

For easy management we split and filtered each text by Character Id to its own files.
```
10129.toml
10130.toml
```

Format for this Text:
```toml
CHARACTERID-LINES = "TEXT"
```

Example
```toml
# Raw
10015-10 = "今日の任務は、\nなんでしょう？"
10015-20 = "あっ、お片づけは、\nアリスの\n担当でしたね……。"

# Translated
10015-10 = "What's today's mission?"
10015-20 = "Oh, Aris was in charge of cleaning up..."
```

## 9. AcademyMessangerExcel
This excel is for character dialog in main game screen and event in Sprite or L2D form.

For easy management we split and filtered each text by Character Id to its own files.
```
10129.toml
10130.toml
```

Format for this Text:
```toml
CHARACTERID-LINES = "TEXT"
```

Example
```toml
# Raw
10135-101350010 = "先生、少しよろしいですか？"
10135-101350020 = "どうしたのケイちゃん？"

# Translated
10135-101350010 = "Sensei, may I have a moment of your time?"
10135-101350020 = "What's the matter, Kei-chan?"
```