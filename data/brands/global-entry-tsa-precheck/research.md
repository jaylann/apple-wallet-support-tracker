# Global Entry / TSA PreCheck

**Slug:** `global-entry-tsa-precheck`
**Category:** credentials
**Region:** north-america
**Last researched:** 2026-07-11

## Current finding

- Native pkpass: **none**
- iOS Live Activity: no
- Apple Watch sync: no

### Known issues

_none recorded_

## Sources cited

| URL | Type | Accessed | Note |
|---|---|---|---|
| https://www.cbp.gov/travel/trusted-traveler-programs/global-entry/global-entry-mobile-application | official | 2026-07-11 | CBP Global Entry Mobile app uses facial recognition, not an Apple Wallet card; no official Wallet pass. TSA PreCheck rides on the boarding pass via the KTN. |
| https://thepointsguy.com/news/global-entry-card-do-you-need-yours/ | press | 2026-07-11 | The physical Global Entry card is required at some land lanes; it is CBP-issued plastic, not a Wallet credential. |

## Pages reviewed (not cited)

_To be populated by sweeps and issue fixes._

## History

- **2026-07-11** (new-brand, claude) — New brand. No official Global Entry card in Apple Wallet; CBP requires the physical card and identity verification at kiosks/Ready Lanes. TSA PreCheck rides on the boarding pass via the Known Traveler Number.
- **2026-08-01** (sweep, claude-subagent) — Re-confirmed nativePkpass=none; CBP Global Entry Mobile app page re-verified live; search confirms TSA PreCheck cannot be added as standalone Wallet card in 2026; KTN indicator appears on boarding pass only. Source: [CBP – Global Entry Mobile Application](https://www.cbp.gov/travel/trusted-traveler-programs/global-entry/global-entry-mobile-application).
- **2026-09-01** (sweep, claude-subagent) — Re-confirmed nativePkpass=none; neither Global Entry card nor TSA PreCheck standalone card exists in Apple Wallet; KTN prints the TSA Pre indicator on the boarding pass Wallet pass only; nativePkpass=none unchanged. Source: [NeatPass – Global Entry & TSA PreCheck in Apple Wallet](https://neatpass.app/learn/global-entry-tsa-precheck-apple-wallet).
- **2026-10-01** (sweep, claude-subagent) — Re-confirmed nativePkpass=none; TSA Digital Identity page confirms PreCheck status is embedded in state mDL added to Apple Wallet but no standalone card exists; Global Entry card remains physical plastic; classification unchanged. Source: [TSA – Digital Identity and Facial Comparison Technology](https://www.tsa.gov/digital-id).
- **2026-11-01** (sweep, claude-subagent) — Re-confirmed nativePkpass=none; CBP launched new unified Trusted Traveler mobile app on Sept 15 2026 replacing Global Entry and Trusted Traveler apps; new app is standalone only with no Apple Wallet integration; nativePkpass=none unchanged. Source: [CBP – Trusted Traveler Mobile App](https://www.cbp.gov/travel/trusted-traveler-programs/trusted-traveler-mobile-app).
- **2026-12-01** (sweep, claude-subagent) — Re-confirmed nativePkpass=none; neither Global Entry card nor TSA PreCheck standalone card in Apple Wallet; PreCheck status may embed in state mDL but no dedicated pass; CBP Trusted Traveler app remains standalone; nativePkpass=none unchanged. Source: [NeatPass – Global Entry & TSA PreCheck in Apple Wallet](https://neatpass.app/learn/global-entry-tsa-precheck-apple-wallet).
- **2026-12-12** (correction, claude) — Removed 1 neatpass.app citation(s); neatpass.app consumes this dataset and is not a valid source. Remaining sources still support the row; fields unchanged.
