# SCMDB Chinese Translation (SCMDB_zh_cn)

Community Chinese (Simplified) translation files for [SCMDB](https://scmdb.net) — the Star Citizen Missions, Crafting & Mining Database.

Generated from the community-maintained Chinese `global.ini` using the [SCMDB Community Language Support Kit](https://github.com/KrovaxCode/SCMDB_LANG).

## Usage

Append the `lang` parameter to any SCMDB page URL (set once, the preference is saved in your browser):

LIVE:

```
https://scmdb.net?lang=https://raw.githubusercontent.com/Walkersifolia/SCMDB_zh_cn/main/lang-zh_CN-live.json
```

PTU:

```
https://scmdb.net?lang=https://raw.githubusercontent.com/Walkersifolia/SCMDB_zh_cn/main/lang-zh_CN-ptu.json
```

Select the corresponding LIVE or PTU dataset in SCMDB. Users with an account can also set the translation file's Raw URL in **Settings** to sync it across devices.

To remove the translation: visit `https://scmdb.net?lang=clear`, or remove the URL from Settings.

## Current Status

| Version | Total keys | Translated | Missing | No loc key | Placeholder fallback |
|---|---|---|---|---|---|
| 5.0.0-live.13486822 (LIVE) | 7259 | 7095 | 2 | 1780 | 74 |
| 4.10.3-ptu.13093654 (PTU) | 6515 | 6295 | 0 | 1753 | 69 |

Notes:
- Covers missions, locations, ships, items, factions and other game data, plus 80 interface entries supported by the site's `scmdb_ui_*` mechanism. The same sidecar also supplies 164 `_noloc_*` game-data names (66 crafting slots, 60 manufacturers, 28 stats, 8 fire modes and 2 range categories).
- LIVE also includes 8 official-Chinese interface loc aliases (4 `ContractScope_*` contract scopes and 4 `Maps_Amenities_CareerBoard_*` guild terminal labels) and 13 blueprint-pool reward names (7 optics and 6 Metamaterial Tests), all taken from existing official Chinese text.
- Both versions count translated entries using `tr != en`. Entries retaining English: 164 in LIVE and 220 in PTU.
- Two LIVE entries are missing (`CriminalGuild_RepUI_Name`, `UDM_LocalDelivery_desc`): they are new 5.0.0 keys whose text is not yet present in the official Chinese `global.ini`.

The 5.0.0 LIVE update adds Nyx-system local courier/hauling, salvage and salvage-rights contracts, plus new weapons and attachments (Hellion pistol, Model-K2 and Skarnov rifles, Verdict LMG), Venture "Rust Society" armour and Wikelo Special ship names; reputation (REP) reward tags (`<EM3>…REP</EM3>`) in the official Chinese mission titles are stripped and not displayed, and some older escort and site-defence contracts were removed in the 5.0.0 content rotation.

The 2026-12-26 LIVE Chinese text hotfix (same build, `5.0.0-live.13486822`) has been synced: mission texts and blueprint reward lists are refreshed, the new "蓝图池"/"祝您起降平安" decoration tags are removed, 8 contract interface loc aliases (fixing English fallbacks such as `Merc. Contracts` and `Regional`) and 13 blueprint-pool reward names are added, and 8 malformed `<EM4>` tag pairs, 2 mistranslations/quotes and 30 duplicated characters from the official source are corrected.

## Maintenance

Translations are built offline from the community-maintained Chinese `global.ini`, upstream [SCMDB_LANG](https://github.com/KrovaxCode/SCMDB_LANG) tooling and templates, and SCMDB datasets.

Build tools, templates and the maintenance manual are kept locally by the maintainer. Translation filenames stay the same, so existing links continue to work after updates.

## Files

- `lang-zh_CN-live.json` — LIVE Chinese translation
- `lang-zh_CN-ptu.json` — PTU Chinese translation
- `scmdb_ui_zh-CN.json` — community Chinese source for SCMDB website UI strings and `_noloc_*` names (80 `scmdb_ui_*` + 164 `_noloc_*` entries); already embedded into the translation file

> Version info lives in the `version` field inside the JSON.

Star Citizen game data belongs to Cloud Imperium Games.
