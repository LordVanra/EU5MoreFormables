# Changelog

## 1.0.4

- Renamed Norman Union to Normandy and Tyrolean Union to Tyrol.
- Danubian Union/Empire now share Danube; Illyrian League/Union share Illyria. Native rank titles distinguish government ranks.
- Replaced regional Union/Crown labels with geographic names, including Aragon, Ifriqiya, East Persia and West Persia.
- Preserved all 173 tags, formation keys, requirements, rank effects and flags, including South Italy's Two Sicilies design.

Installed directly at the player's request. Local checks passed. The live update triggered a script reload immediately before an access-violation crash; fresh-launch verification remains pending.

## 1.0.3

- Replaced 78 excessive League names with regional names; six League titles remain.
- Renamed Southern Italian League to South Italy and assigned the exact vanilla Two Sicilies flag design.
- Complete political names such as leagues and unions no longer gain an extra rank prefix.
- Preserved native naming fallbacks and Rename Any Country custom-name handling.
- Kept all formation tags, requirements and rank effects stable.

Staged at the player's request while EU5 is running. Install after closing the game. The new naming/flag behavior is not yet tested in game.

## 1.0.2

- Added individual descriptions for all 44 tier 3 and tier 4 formations, following the base game's regional context and unification tone.
- Fixed the vanilla localization-key collision involving `XAD` by using namespaced country-name and adjective keys.
- Validated territory references against the effective map of the enabled playset, including RNW overrides.
- Formation tags, requirements, flags, colors and rank effects retain their existing definitions.

Structure and fixture checks passed. The player confirmed that save loading and the formables list work with the RNW playset after a full restart. A full test of every formation remains pending.

Updates should be installed with EU5 closed. The local build/install workflow now preserves unchanged files and their timestamps to avoid unnecessary live database reloads.
