# Frequently Asked Questions (FAQ)

This document explains the architecture, repository roles, branch workflow, and fallback logic used in the Blue Archive localization pipeline.

---

## 1. Repositories & Their Roles

### What is the difference between `TL-TEXT` and `RAW-TEXT`?
* **`BA-TL-TEXT` (`TL-TEXT`):** The **input** repository. It contains the actual translated TOML localization files used by the build tool (`Malkuth`) to patch the game assets.
* **`BA-RAW-TEXT` (`RAW-TEXT`):** The **reference** repository. It stores automated dumps of raw text assets extracted from both Global (GL) and Japanese (JP) game clients, along with diffs of untranslated text. Translators use this as a reference baseline to author new translations to be committed into `TL-TEXT`.

---

## 2. Automated Key Filtering (`main` Branch)

### How does the `main` branch handle new game updates?
The `main` branch of both `TL-TEXT` and `RAW-TEXT` runs an automated comparison between existing Global (GL) English localization and Japanese (JP) text:
* Whenever JP gets an update (new events, banners, story chapters, or UI text), the system detects text sections or keys present in JP that do not exist in Global yet.
* For every new or untranslated section, files and keys are automatically created in `RAW-TEXT`, making it immediately clear what new text needs manual translation.

---

## 3. Branch Structure & Translation Pipeline

### How does each translation branch work?

#### `en-ori` (Original Global English)
* **What it is:** A direct mapping of official Global English localization onto the Japanese client's structure.
* **Coverage:** Only includes text that Nexon/Yostar has officially released in Global.
* **Limitations:** Upcoming JP-exclusive events, newly released characters, and unreleased story chapters remain untranslated (raw Japanese) because Global does not have English text for them yet.

#### `en-ext` (Extended English / Fan Translation)
* **What it is:** The primary extended English translation branch, maintained by the project author and community contributors.
* **Coverage:** Starts with `en-ori` as the base, then layers community translations on top to cover JP-exclusive events, students, stories, and UI elements.
* **Why are some files partial or missing sections?** 
  Existing Global localization is already mapped directly into the base game assets. A dedicated branch in `RAW-TEXT` filters out strings that Global already translates, so `en-ext` in `TL-TEXT` only needs to contain the *missing* / untranslated delta. You only need to add an existing Global key if you intend to override or correct the official translation.

#### Multi-Language Branches (`ru_ru`, `pt_br`, etc.)
* **What they are:** Independent community translation branches targeting specific regional languages (e.g. Russian, Brazilian Portuguese).
* **Fallback Chain:** Each branch configures a fallback hierarchy:
  $$\text{Target Language (e.g. ru\_ru)} \longrightarrow \text{Fallback (en-ext)} \longrightarrow \text{Base (en-ori / JP)}$$
* **Why this matters:** When a regional branch is still work-in-progress, any line not yet translated in that language automatically falls back to `en-ext` (English) instead of reverting to untranslated Japanese.

---

## 4. Known Issues & Softlocks

### Why do some scenarios experience softlocks or glitches?
Because `en-ori` and `en-ext` inherit official Global localization files and map them onto Japanese scenario structures without complete per-dialogue verification checks:
* Differences in scenario line counts, branching script triggers, or special tags (such as `[s1]`, `[c]`, speaker tags, or selection choices) between JP and GL can occasionally desync script flow.
* In rare cases, this tag/line mismatch can cause dialogue boxes to freeze or trigger a scenario softlock during story playback.
