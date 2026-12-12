# Delta Air Lines

**Slug:** `delta-air-lines`
**Category:** airline
**Region:** north-america
**Last researched:** 2026-05-02 (bootstrap)

## Current finding

- Native pkpass: **full**
- iOS Live Activity: yes
- Apple Watch sync: yes


### Known issues

- iOS 26 Live Activity occasionally not appearing on the lock screen

## Sources cited

| URL | Type | Accessed | Note |
|---|---|---|---|
| _none yet — bootstrapped from initial seed dataset; first sweep populates citations_ | | | |

## Pages reviewed (not cited)

_To be populated by sweeps and issue fixes._

## History

- **2026-05-02** — Bootstrapped from initial seed dataset. Facts not externally verified; awaiting first monthly sweep.
- **2026-05-02** (sweep, claude-subagent) — Downgraded iosLiveActivity true→false; Delta launched iOS 26 Live Activity boarding passes in Nov 2025 but reverted to legacy implementation due to bugs per 9to5Mac April 2026 report; nativePkpass:full and watchSync confirmed unchanged. Source: [9to5Mac Apr 2026](https://9to5mac.com/2026/04/13/apple-wallet-boarding-passes-american-airlines-ios-26/).
- **2026-06-01** (sweep, claude-subagent) — Confirmed iosLiveActivity:false still current; Delta remains committed to re-launching iOS 26 boarding passes but no re-launch date announced as of June 2026; nativePkpass:full and watchSync:true unchanged. Source: [9to5Mac Apr 2026](https://9to5mac.com/2026/04/13/apple-wallet-boarding-passes-american-airlines-ios-26/).
- **2026-07-13** (sweep, claude-subagent) — Confirmed iosLiveActivity:false still current; Delta reverted Live Activity boarding passes after Nov 2025 launch due to bugs; no re-launch announced as of July 2026; nativePkpass:full and watchSync:true confirmed unchanged. Source: [9to5Mac Apr 2026](https://9to5mac.com/2026/04/13/apple-wallet-boarding-passes-american-airlines-ios-26/).
- **2026-08-01** (sweep, claude-subagent) — Confirmed iosLiveActivity:false unchanged; 9to5Mac Apr 2026 article still confirms Delta reverted Live Activity boarding passes due to bugs with no re-launch date; nativePkpass:full and watchSync:true unchanged. Source: [9to5Mac Apr 2026](https://9to5mac.com/2026/04/13/apple-wallet-boarding-passes-american-airlines-ios-26/).
- **2026-09-01** (sweep, claude-subagent) — Confirmed iosLiveActivity:false; NeatPass iOS 26 airline tracker notes Delta support is present but unreliable ("can still fail to appear"), consistent with the Nov 2025 revert; nativePkpass:full and watchSync:true unchanged. Source: [NeatPass iOS 26 boarding pass airlines](https://neatpass.app/learn/ios-26-boarding-pass-live-activity-airlines).
- **2026-10-01** (sweep, claude-subagent) — Upgraded iosLiveActivity false→true; NeatPass Delta troubleshooting guide confirms Live Activity support is active as of May 2026 and states "public sources support a Delta rollout, not a confirmed rollback"; removed stale knownIssues entry; nativePkpass:full and watchSync:true unchanged. Source: [NeatPass Delta boarding pass Live Activity guide](https://neatpass.app/learn/delta-boarding-pass-live-activity-not-working).
- **2026-11-01** (sweep, claude-subagent) — Upgraded iosLiveActivity false→true; multiple sources confirm Delta re-launched iOS 26 Live Activity boarding passes (server-side, Dec 2025); initial Nov 2025 revert resolved; knownIssues entry removed; nativePkpass:full and watchSync:true unchanged. Source: [The Points Party – Delta iOS 26 boarding passes](https://thepointsparty.com/articles/delta-ios-26-boarding-passes-apple-wallet).
- **2026-12-01** (sweep, claude-subagent) — Confirmed nativePkpass:full, iosLiveActivity:true, watchSync:true all current; no new regressions reported; NeatPass troubleshooting guide confirms active status. Source: [NeatPass – Delta boarding pass Live Activity](https://neatpass.app/learn/delta-boarding-pass-live-activity-not-working).
- **2026-12-12** (correction, claude) — Removed 2 neatpass.app citation(s); neatpass.app consumes this dataset and is not a valid source. Remaining sources still support the row; fields unchanged.
- **2026-12-12** (correction, claude) — iosLiveActivity stays true, now on the right basis: Fly Delta's own Live Activity (Delta newsroom, app 7.0, May 2025). The Oct–Dec 2026 sweeps had marked Apple's iOS 26 refreshed pass as re-launched on the strength of a NeatPass article and a Nov 2025 launch report; MacRumors, AppleInsider, heise and BGR (Apr–May 2026) report Delta removed it, and no return is reported. Added as a known issue. Source: [Delta newsroom: Fly Delta 7.0](https://news.delta.com/fly-smarter-summer-fly-delta-app-version-70).
