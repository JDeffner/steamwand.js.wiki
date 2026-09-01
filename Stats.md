# Stats

Since v0.3.0. `steam.stats` is the curated layer over `ISteamUserStats`: the
achievements and the per-user stats of the logged-in account.

Steam loads the current user's stats during `init`, so the read methods answer
right away. Almost everything here is a local read against the client's copy.
`unlock`, `clear`, `store` and `resetAll` are the only synchronous methods that
send anything to Steam, and only three methods are `async`:
[getNumberOfCurrentPlayers](#getnumberofcurrentplayers),
[getGlobalPercentages](#getglobalpercentages) and
[requestUserStats](#requestuserstats).

Failures come out in two shapes. A flat call that returns `false`, which for
this interface almost always means the API name is not one this app defines,
throws a plain `Error` prefixed with `steamwand:`. An async call that Steam
refuses throws `SteamResultError` with the `EResult` attached. See
[Errors](#errors).

The `Stats` instance is created lazily and cached on the `Steam` object. The
leaderboard half of the same interface lives on
[Leaderboards](Leaderboards); the global stat calls stay on the raw
`steam.userStats`.

## isAchieved

```ts
isAchieved(name: string): boolean
```

Whether the current user unlocked the achievement. `name` is the API name from
the partner site, not the display name.

```ts
if (!steam.stats.isAchieved('ACH_WIN_ONE_GAME')) {
  steam.stats.unlock('ACH_WIN_ONE_GAME');
}
```

Throws `Error: steamwand: GetAchievement returned false (...)` when the app has
no achievement with that API name.

## getAchievement

```ts
getAchievement(name: string): AchievementState
```

The same read plus the unlock time. `unlockTime` is Unix seconds while the
achievement is unlocked and `null` while it is locked, so there is no epoch-zero
date to filter out.

```ts
const { achieved, unlockTime } = steam.stats.getAchievement('ACH_WIN_ONE_GAME');
if (achieved) console.log(new Date(unlockTime! * 1000));
```

Throws the same `Error` as `isAchieved` for an unknown API name.

## getDisplay

```ts
getDisplay(name: string): AchievementDisplay
```

The display name, the description and the hidden flag, in the Steam client
language. The text comes from the achievement configuration on the partner site,
so a field that was never configured reads back as an empty string, and an
unknown API name gives three empty fields rather than an error. A hidden
achievement has an empty `description` until the user unlocks it.

## listAchievements

```ts
listAchievements(): string[]
```

The API names of every achievement this app defines, in partner-site order.
Steam knows the list only once it has the app's stats schema, so an empty array
right after `init` means the schema has not arrived yet, not that the app has no
achievements.

```ts
for (const name of steam.stats.listAchievements()) {
  console.log(name, steam.stats.getDisplay(name).name, steam.stats.isAchieved(name));
}
```

## unlock

```ts
unlock(name: string): void
```

Sets the achievement and stores immediately, because Steam draws the unlock
toast on the store. Unlocking an already unlocked achievement does nothing.
Unlike the stat setters, this one needs no separate [store](#store).

Throws for an unknown API name, and for a failed store (naming `StoreStats`).

## clear

```ts
clear(name: string): void
```

Locks the achievement again and stores. Meant for testing; a released game
normally never clears an achievement.

## indicateProgress

```ts
indicateProgress(name: string, current: number, max: number): void
```

Draws the progress toast ("30 of 100 kills") and nothing else. It does not
unlock the achievement and it does not record the progress anywhere: keep the
count in a stat and call [unlock](#unlock) yourself when it reaches `max`. Steam
ignores the call when `current` is not above the last value it showed.

```ts
const kills = steam.stats.getInt('kills') + 1;
steam.stats.setInt('kills', kills);
steam.stats.store();
if (kills < 100) steam.stats.indicateProgress('ACH_100_KILLS', kills, 100);
else steam.stats.unlock('ACH_100_KILLS');
```

## getInt

```ts
getInt(name: string): number
```

An INT stat of the current user. A stat the user never set reads back as 0.
Throws for an API name the app does not define as an INT stat.

## getFloat

```ts
getFloat(name: string): number
```

A FLOAT stat, or an AVGRATE stat, which reads back as the current average.

## setInt

```ts
setInt(name: string, value: number): void
```

**The value stays local until [store](#store) runs.** That is deliberate: set
every stat that changed, then store once. Steam rejects a value above the
maximum the partner site configured, which surfaces at `store`, not here.

## setFloat

```ts
setFloat(name: string, value: number): void
```

Same, for a FLOAT stat. Local until `store`.

## updateAvgRate

```ts
updateAvgRate(name: string, sessionCount: number, sessionLength: number): void
```

Feeds one session into an AVGRATE stat, for example kills per hour. Steam keeps
the running average itself; read it back with [getFloat](#getfloat).
`sessionLength` is in the unit the stat is configured with, usually seconds.
Local until `store`.

```ts
steam.stats.updateAvgRate('kills_per_hour', 42, 1800);
steam.stats.store();
```

## store

```ts
store(): void
```

Sends every pending stat change to Steam. Nothing the setters wrote is persisted
until this runs, so call it at a natural break: end of a level, end of a match,
shutdown. It returns as soon as Steam accepted the batch, and the server round
trip finishes in the background.

Throws `Error: steamwand: StoreStats returned false (...)` when Steam refuses
the batch, which means it is not logged on, or a value is above its configured
maximum.

## resetAll

```ts
resetAll(alsoAchievements?: boolean): void
```

Resets every stat of the current user, and every achievement too when
`alsoAchievements` is `true` (default `false`). It stores by itself and it
cannot be undone. Meant for testing.

## getNumberOfCurrentPlayers

```ts
getNumberOfCurrentPlayers(): Promise<number>
```

How many people are playing this app right now.

```ts
console.log(await steam.stats.getNumberOfCurrentPlayers(), 'players online');
```

Throws `Error: steamwand: GetNumberOfCurrentPlayers failed (is Steam online?)`
when Steam sets the failure flag on the result, which is what an offline client
does.

## getGlobalPercentages

```ts
getGlobalPercentages(): Promise<Record<string, number>>
```

For every achievement of this app, the share of players who unlocked it, 0 to
100. One round trip (`RequestGlobalAchievementPercentages`) fills Steam's local
cache, then every percentage is read out of it. An achievement Steam has no data
for is absent from the record, so read it with `?? 0`.

```ts
const percent = await steam.stats.getGlobalPercentages();
console.log(percent['ACH_WIN_ONE_GAME']?.toFixed(1), '% of players');
```

Throws `SteamResultError` with `operation: 'RequestGlobalAchievementPercentages'`
on a non-OK result, for example `k_EResultFail` while the client is offline.

## requestUserStats

```ts
requestUserStats(steamId: bigint): Promise<void>
```

Downloads **another** user's stats and achievements into Steam's local cache.
The current user's are already there, so this is only for other people.

The method returns nothing on purpose. Once it resolves, the values are in the
cache and you read them with the user-scoped calls on the generated interface:
`GetUserStatInt32`, `GetUserStatFloat`, `GetUserAchievement` and
`GetUserAchievementAndUnlockTime`.

```ts
import { init, out } from 'steamwand.js';

const steam = init({ appId: 480 });
const friend = 76561197960287930n;
await steam.stats.requestUserStats(friend);

const kills = out.int32();
steam.userStats.GetUserStatInt32(friend, 'kills', kills.buffer);
console.log(kills.value);
steam.close();
```

Throws `SteamResultError` with `operation: 'RequestUserStats'`, typically
`k_EResultFail` when the other user's profile is private.

## Types

### AchievementState

Returned by [getAchievement](#getachievement).

| Field        | Type             | Meaning |
| ------------ | ---------------- | ------- |
| `achieved`   | `boolean`        | True once the user unlocked it. |
| `unlockTime` | `number \| null` | Unix seconds, or `null` while the achievement is locked. |

### AchievementDisplay

Returned by [getDisplay](#getdisplay). All three come from
`GetAchievementDisplayAttribute`.

| Field         | Type      | Attribute | Meaning |
| ------------- | --------- | --------- | ------- |
| `name`        | `string`  | `name`    | Localized display name. Empty when unconfigured or unknown. |
| `description` | `string`  | `desc`    | Localized description. Empty while a hidden achievement is locked. |
| `hidden`      | `boolean` | `hidden`  | True when Steam hides the achievement until it unlocks. The raw attribute is the string `'1'`. |

## Errors

| Shape | When |
| --- | --- |
| `Error: steamwand: <call> returned false (invalid handle or argument?)` | A flat call returned `false`. For this interface that is almost always an API name the app does not define, or a name used with the wrong type (`getInt` on a FLOAT stat). `<call>` is the flat name: `GetAchievement`, `SetStatInt32`, `StoreStats`, and so on. |
| `Error: steamwand: GetNumberOfCurrentPlayers failed (is Steam online?)` | The player-count result came back with its success flag clear. |
| `SteamResultError` | `RequestGlobalAchievementPercentages` or `RequestUserStats` completed with a non-OK `EResult`. `operation` and `result` are on the error. |
| `SteamApiCallError` | One of the three async calls never produced a usable result, or completed carrying a different callback struct. See [How It Works](How-It-Works). |

There is no separate "stat does not exist" error class. A wrong API name and a
wrong type both surface as the same plain `Error`, so check the name against
[listAchievements](#listachievements) or the partner site when one appears.

## What this layer does not do

The rest of `ISteamUserStats` is on the raw generated `steam.userStats`:

- Leaderboards. Those are wrapped separately, on [Leaderboards](Leaderboards).
- App-wide global stats: `RequestGlobalStats`, `GetGlobalStatInt64`,
  `GetGlobalStatDouble`, and the two `...History...` variants.
- The user-scoped reads after [requestUserStats](#requestuserstats):
  `GetUserStatInt32`, `GetUserStatFloat`, `GetUserAchievement`,
  `GetUserAchievementAndUnlockTime`.
- `GetAchievementIcon`, which returns a Steam image handle you resolve through
  `ISteamUtils`.
- `GetMostAchievedAchievementInfo` and `GetNextMostAchievedAchievementInfo`, the
  iterator form of the global percentages.
- `GetAchievementProgressLimitsInt32` and `GetAchievementProgressLimitsFloat`.

Those take raw `Buffer` out params and return flat booleans. [Flat
API](Flat-API) explains the calling convention.
