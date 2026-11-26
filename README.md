# More Formables

**173 additional formables** across Europe, North Africa and the Middle East, connecting local leagues, regional unions and tier 4 powers.

Example routes:

- Pisa → Tuscany (1) → Tuscany–Emilia (2) → Central Italy (3) → Italy (4)
- German minor → Neckar League (1) → Swabia (2) → South German Federation (3) → Germany (4)
- Russian minor → Vladimir–Suzdal (1) → Muscovy (2) → Central Rus (3) → Russia (4)
- Moroccan minor → Rif (1) → Morocco (2) → Western Maghreb (3) → Maghrebi Empire (4)
- Levantine minor → Damascus (1) → Syria (2) → Fertile Crescent (3) → Mashriqi Empire (4)

Routes are optional. Native tier limits apply. Existing national formations retain their requirements.

All 44 added tier 3 and 4 formations have individual descriptions following the tone of the base game.

## Install

Download the ZIP from [Releases](https://github.com/LordVanra/EU5MoreFormables/releases). Extract its `european_formable_progression` folder into `Documents/Paradox Interactive/Europa Universalis V/mod`, enable **More Formables**, and restart EU5. Use your redirected Documents folder if applicable.

**Close EU5 before updating mod files**, then fully restart it. Updating formation definitions during a running session can leave the formables list stale.

Your game rule must allow **Plausible** formables. Use the normal Formable Countries screen.

## Names and flags

Most regional formations use geographic names, including **South Italy**, Liguria, Emilia and Moravia. Five alliance titles retain League. Normandy, Tyrol, Aragon, Ifriqiya and East/West Persia use geographic names. Danube and Illyria keep the same base names across tiers, with native government-rank titles distinguishing them. Unions, leagues, federations and other complete political names display without an extra government-rank prefix.

South Italy uses the vanilla **Two Sicilies** flag design.

The country-name formatting override preserves vanilla fallback rules and Rename Any Country custom names. Load More Formables after Rename Any Country; other mods replacing `country_name_construction` may need a compatibility merge.

## Requirements

Each formation specifies culture eligibility, a capital inside its territory, directly owned key cities, and 70% of its land for tier 1 or 65% for tiers 2–4. You must be independent and at peace. Native formation rules also apply.

Higher tiers can raise government rank. Existing higher ranks are preserved. Primary culture, religion and government type stay with your country.

See [the catalog](formables_catalog.json) and [full guide](GUIDE.txt) for the complete list.

## Compatibility and validation

Built for **EU5 1.4.5**. Uses separate formable, flag, color and localization files. Works independently of Realm Cultural Outreach. Flag textures are referenced from the installed game.

Local checks cover all 173 entries, 31 example tier routes, 44 individual descriptions, and map references from the enabled RNW playset. **Save loading and the formables list were confirmed working in v1.0.2 with the RNW playset after a full restart.** The v1.0.4 naming update passed local checks. Updating the mounted files during play was followed by a script reload and an access-violation crash; a fresh launch of this version remains unverified. Individual formation requirements and effects have not all been tested. Keep the mod enabled after saving as an added country.
