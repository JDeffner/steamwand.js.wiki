# DLC

Since v0.5.0. `steam.dlc` is the curated layer over `ISteamApps`, and it has
exactly one method. It is called `dlc` because the generated `ISteamApps` class
already owns `steam.apps`, and because listing DLC is the only thing in that
interface this layer does.

That narrow scope is the point. Every other call on `ISteamApps` is a one-line
read that needs no wrapper: `BIsSubscribedApp(appId)` already answers with a
boolean, `GetAppBuildId()` already answers with a number. `GetDLCCount` plus
`BGetDLCDataByIndex` is the exception, because it is an index loop over a call
with three out-buffers, and getting the name buffer wrong there reads garbage.
A curated wrapper has to fix real ergonomics to earn its place; renaming one
call does not.

The `Apps` instance is created lazily and cached on the `Steam` object. Its
class name is `Apps`, not `Dlc`, because it wraps `ISteamApps`; only the getter
is renamed.

## listDlc

```ts
listDlc(): DlcInfo[]
```

The DLC of the running app, one entry per DLC, in Steam's order. Empty when the
app has none.

This is a local read against the Steam client, so it needs no round trip.
**The list is what Steam knows about the app, not what the user owns.** Check
ownership separately with `steam.apps.BIsSubscribedApp(appId)`, and installed
state with `steam.apps.BIsDlcInstalled(appId)`.

```ts
import { init } from 'steamwand.js';

const steam = init({ appId: 480 });
for (const dlc of steam.dlc.listDlc()) {
  console.log(dlc.appId, dlc.name, steam.apps.BIsDlcInstalled(dlc.appId));
}
steam.close();
```

Names are read into a 128-byte buffer, which is what Valve's own samples use.
An index Steam refuses is skipped rather than pushed as a half-filled entry, so
the returned array can be shorter than `GetDLCCount()`.

### Owned DLC only

There is no flag for it. Filter the list yourself:

```ts
const owned = steam.dlc
  .listDlc()
  .filter((d) => d.available && steam.apps.BIsSubscribedApp(d.appId));
```

`available` and owned are different questions: `available` is Steam's flag for
"still on the store and not hidden", which a DLC the user already owns can
lose.

## Types

### DlcInfo

One entry from [listDlc](#listdlc).

| Field       | Type      | Meaning |
| ----------- | --------- | ------- |
| `appId`     | `number`  | App id of the DLC. |
| `available` | `boolean` | True while the DLC is available for purchase or install, so neither hidden nor removed. |
| `name`      | `string`  | Display name, in the Steam client language. |

App ids are 32-bit, so `number` and not `bigint`.

## Errors

None. `listDlc` never throws: a DLC entry Steam refuses is skipped, and an app
with no DLC gives an empty array. If the array is empty and you expected
entries, the app id is wrong or Steam has not finished loading the app's data.

## What this layer does not do

Everything else on `ISteamApps` stays on the raw generated `steam.apps`, and
most of it is usable as it is:

**Ownership and licences**

- `BIsSubscribed`, `BIsSubscribedApp(appId)`, `BIsDlcInstalled(appId)`.
- `BIsSubscribedFromFreeWeekend`, `BIsSubscribedFromFamilySharing`,
  `BIsTimedTrial`, which is the one with out-buffers for the seconds allowed
  and played.
- `GetAppOwner`, the Steam id that owns the licence, which differs from the
  player under Family Sharing.
- `GetEarliestPurchaseUnixTime(appId)`, `BIsVACBanned`, `BIsCybercafe`,
  `BIsLowViolence`.

**DLC beyond the list**

- `InstallDLC(appId)` and `UninstallDLC(appId)`, which start a download or free
  the space. `InstallDLC` reports through the `DlcInstalled_t` callback, so
  subscribe with [steam.on](Core-API#on).
- `GetDlcDownloadProgress(appId, ...)`, an out-buffer pair of bytes downloaded
  and bytes total.
- `SetDlcContext(appId)`, which tells Steam which DLC the app is currently
  acting as.

**Install and build**

- `GetAppInstallDir`, `BIsAppInstalled`, `GetAppBuildId`,
  `GetInstalledDepots`, `MarkContentCorrupt`, `GetFileDetails`.

**Betas**

- `GetCurrentBetaName`, `GetNumBetas`, `GetBetaInfo`, `SetActiveBeta`.

**Launch and language**

- `GetLaunchQueryParam(key)` and `GetLaunchCommandLine`, which carry the
  `+connect` string a lobby or rich presence invite passes when the app was not
  running.
- `GetAvailableGameLanguages`. The current one is
  [system.gameLanguage()](System#gamelanguage).
- `SetGamePerformanceSetting` and `SetGameRenderResolution`, the Steam Deck
  performance hints.
- `RequestAppProofOfPurchaseKey` and `RequestAllProofOfPurchaseKeys`, the CD
  key retrieval for apps that still have keys.

[Flat API](Flat-API) explains the calling convention, including the out-buffer
helpers the DLC download progress call needs.

Next: [System](System) for the client and machine facts, which is where
`GetCurrentGameLanguage` ended up.
