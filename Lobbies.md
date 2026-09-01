# Lobbies

Since v0.3.0. `steam.lobbies` is the curated layer over `ISteamMatchmaking`:
create, join and search lobbies, read and write lobby data, send lobby chat.

Three methods are `async` and await their call result through the dispatch pump:
[create](#create), [join](#join) and [list](#list). Everything else reads or
writes the client's **local lobby cache**, which only holds lobbies this user is
in or has just found through `list`. A cached read for any other lobby answers
with an empty string, an empty array or `0`, not with an error.

Failures come out in three shapes: a refused async call throws
`SteamResultError` with the `EResult` attached, a flat call that returns `false`
throws a plain `Error`, and a rejected join throws an `Error` naming the
`EChatRoomEnterResponse`, which is a different enum entirely. See
[Errors](#errors).

The `Lobbies` instance is created lazily and cached on the `Steam` object. All
lobby ids are `CSteamID` values, so `bigint`.

## create

```ts
create(type: number, maxMembers: number): Promise<bigint>
```

Creates a lobby and joins it. The caller becomes the owner.

| Parameter    | Type     | Meaning |
| ------------ | -------- | ------- |
| `type`       | `number` | `ELobbyType`: 0 private, 1 friends-only, 2 public, 3 invisible, 4 private unique. |
| `maxMembers` | `number` | Member limit including the owner. Steam allows at most 250. |

Steam destroys a lobby that has no members left, so a lobby only outlives the
process when somebody else joined it.

```ts
import { init, flat } from 'steamwand.js';

const steam = init({ appId: 480 });
const lobbyId = await steam.lobbies.create(flat.ELobbyType.k_ELobbyTypePublic, 4);
steam.lobbies.setData(lobbyId, 'map', 'de_dust2');
steam.close();
```

Throws `SteamResultError` with `operation: 'CreateLobby'`, for example
`k_EResultLimitExceeded`.

## join

```ts
join(lobbyId: bigint): Promise<void>
```

Joins an existing lobby. Once it resolves, the lobby data and the member list
are in the local cache, so [getData](#getdata), [listData](#listdata) and
[getMembers](#getmembers) answer for it right away.

**A failed join does not carry an `EResult`.** Steam answers `LobbyEnter_t` with
an `EChatRoomEnterResponse`, a different enum, so there is no `SteamResultError`
to catch here: the thrown `Error` names the response instead, for example
`steamwand: JoinLobby failed: k_EChatRoomEnterResponseFull`. The other values
you will meet are `...DoesntExist`, `...NotAllowed`, `...Banned` and
`...RatelimitExceeded`.

```ts
const [first] = await steam.lobbies.list({ slotsAvailable: 1 });
if (first) {
  await steam.lobbies.join(first);
  console.log(steam.lobbies.getMembers(first));
}
```

## leave

```ts
leave(lobbyId: bigint): void
```

Leaves a lobby. Steam has no result for this, so it cannot fail from
JavaScript. Leaving as the last member destroys the lobby; leaving as the owner
hands ownership to another member.

## list

```ts
list(opts?: LobbySearchOptions): Promise<bigint[]>
```

Searches for lobbies of this app and returns the matching ids, at most 50, best
match first.

**The filters apply to this one request and to nothing after it.** Steam keeps
them on the client until `RequestLobbyList` goes out and then clears them, so
every call needs its own `opts`. There is no way to set a filter once and reuse
it, and a second `list()` with no `opts` is unfiltered.

Every match is in the local cache when the promise resolves, so `getData` and
`getMemberLimit` answer for a lobby you have not joined.

```ts
const ids = await steam.lobbies.list({
  stringFilters: { map: 'de_dust2' },
  slotsAvailable: 1,
  maxResults: 10,
});
console.log(ids.map((id) => steam.lobbies.getData(id, 'map')));
```

## getMembers

```ts
getMembers(lobbyId: bigint): bigint[]
```

The Steam ids of everyone currently in the lobby, owner included. Reads the
local cache, so it only answers for a lobby this user is in and gives an empty
array otherwise.

## getOwner

```ts
getOwner(lobbyId: bigint): bigint
```

The owner's Steam id, or `0n` when the user is not in that lobby.

## setOwner

```ts
setOwner(lobbyId: bigint, steamId: bigint): void
```

Hands ownership to another member. Only the current owner may do this, and the
new owner must already be in the lobby. Throws
`Error: steamwand: SetLobbyOwner returned false (...)` otherwise.

## getMemberLimit

```ts
getMemberLimit(lobbyId: bigint): number
```

The member limit, or `0` when the lobby is not in the local cache.

## setMemberLimit

```ts
setMemberLimit(lobbyId: bigint, maxMembers: number): void
```

Changes the limit, owner only, at most 250. Search results reflect the new
limit after the next [list](#list).

## inviteUser

```ts
inviteUser(lobbyId: bigint, steamId: bigint): void
```

Invites a user. When they accept, they get a `GameLobbyJoinRequested_t`
callback carrying the lobby id to pass to [join](#join). Subscribe to that with
`steam.on`, see [Core API](Core-API#on).

## getData

```ts
getData(lobbyId: bigint, key: string): string
```

One lobby data value. An unset key, or a lobby that is not cached, gives an
empty string.

## setData

```ts
setData(lobbyId: bigint, key: string, value: string): void
```

Writes one lobby data value, owner only. Keys are capped at 255 UTF-8 bytes and
values at 8192. Every member gets a `LobbyDataUpdate_t` callback, and lobby data
is exactly what [list](#list) filters on, so this is how a lobby advertises its
map, mode or version.

Throws `Error: steamwand: SetLobbyData returned false (...)` when the user is
not the owner or the key is too long.

## deleteData

```ts
deleteData(lobbyId: bigint, key: string): void
```

Removes one key, owner only. Throws when the user is not the owner or the key
was not set.

## listData

```ts
listData(lobbyId: bigint): Record<string, string>
```

Every key and value at once. Empty when the lobby is not in the local cache.

```ts
const lobbyId = await steam.lobbies.create(flat.ELobbyType.k_ELobbyTypePublic, 4);
steam.lobbies.setData(lobbyId, 'map', 'de_dust2');
console.log(steam.lobbies.listData(lobbyId)); // { map: 'de_dust2' }
```

## getMemberData

```ts
getMemberData(lobbyId: bigint, steamId: bigint, key: string): string
```

One value a member set on themselves, for example their chosen character or
their ready flag. Empty string when the key is unset.

## setMemberData

```ts
setMemberData(lobbyId: bigint, key: string, value: string): void
```

Writes one value on **this user's own** membership. A member can only write
their own data, which is why there is no Steam id parameter. Every member gets a
`LobbyDataUpdate_t` callback. Steam has no result for this, so it cannot fail
from JavaScript.

## sendChat

```ts
sendChat(lobbyId: bigint, message: string): void
```

Sends a message to every member of the lobby, this user included. The text goes
out as UTF-8 with a terminating NUL, which is what [onChat](#onchat) and Valve's
own samples expect. Max 4096 UTF-8 bytes including the terminator.

Throws `Error: steamwand: SendLobbyChatMsg returned false (...)` when the user
is not in that lobby or the message is too long.

## onChat

```ts
onChat(lobbyId: bigint, listener: (message: LobbyChatMessage) => void): () => void
```

Subscribes to the chat of one lobby and returns an unsubscribe function.
Messages for other lobbies are filtered out, so one listener per lobby is
enough, and this user's own messages arrive too.

The message text is not in the callback. Steam only says "entry number N is
ready", so the payload is fetched with `GetLobbyChatEntry` inside the same pump
frame, before Steam drops it. The trailing NUL is stripped again, so text round
trips through `sendChat` unchanged.

```ts
const off = steam.lobbies.onChat(lobbyId, (m) =>
  console.log(m.senderSteamId, m.message),
);
steam.lobbies.sendChat(lobbyId, 'hello');
// later: off();
```

Calling the returned function more than once is harmless.

## Types

### LobbySearchOptions

Filters for one [list](#list) call. Every field is optional, and every field
applies to that request only.

| Field           | Type                      | Meaning |
| --------------- | ------------------------- | ------- |
| `stringFilters` | `Record<string, string>`  | Lobby data keys that must equal these values. Compared as strings, with `k_ELobbyComparisonEqual`. |
| `numberFilters` | `Record<string, number>`  | Lobby data keys that must equal these numbers. Compared as 32-bit integers. |
| `slotsAvailable`| `number`                  | Only lobbies with at least this many open slots. |
| `distance`      | `number`                  | `ELobbyDistanceFilter`: 0 close, 1 default, 2 far, 3 worldwide. |
| `maxResults`    | `number`                  | Stop searching after this many matches. Steam returns at most 50 either way. |

Only equality comparisons are exposed. The other `ELobbyComparison` members and
the near-value and compatible-members filters are on the raw interface, see
[below](#what-this-layer-does-not-do).

### LobbyChatMessage

Handed to an [onChat](#onchat) listener.

| Field           | Type     | Meaning |
| --------------- | -------- | ------- |
| `senderSteamId` | `bigint` | Steam id of the member who sent it. |
| `message`       | `string` | The text, decoded as UTF-8, terminator removed. |

## Errors

| Shape | When |
| --- | --- |
| `SteamResultError` | `CreateLobby` completed with a non-OK `EResult`. It is the only method here that reports through an `EResult`. |
| `Error: steamwand: JoinLobby failed: <EChatRoomEnterResponse name>` | The join was refused. Not an `EResult`, so not a `SteamResultError`. |
| `Error: steamwand: <call> returned false (invalid handle or argument?)` | `SetLobbyData`, `DeleteLobbyData`, `SetLobbyOwner`, `SetLobbyMemberLimit`, `InviteUserToLobby` or `SendLobbyChatMsg` returned `false`. Usually: not the owner, not in the lobby, or a value over its cap. |
| `SteamApiCallError` | `create`, `join` or `list` never produced a usable result, or completed carrying a different callback struct. See [How It Works](How-It-Works). |

`leave` and `setMemberData` have no failure path at all, because Steam returns
nothing from them.

## What this layer does not do

The rest of `ISteamMatchmaking` is on the raw generated `steam.matchmaking`:

- `SetLobbyType` and `SetLobbyJoinable`, which change a lobby after
  [create](#create) fixed its type.
- `SetLobbyGameServer` and `GetLobbyGameServer`, the handoff from a lobby to a
  game server, plus the `LobbyGameCreated_t` callback.
- `RequestLobbyData`, which pulls one uncached lobby's data without joining, and
  `SetLinkedLobby`.
- The filters `list` does not expose: `AddRequestLobbyListNearValueFilter`,
  `AddRequestLobbyListCompatibleMembersFilter`, and the non-equality
  `ELobbyComparison` members.
- The favorite-games list: `GetFavoriteGameCount`, `GetFavoriteGame`,
  `AddFavoriteGame`, `RemoveFavoriteGame`.
- Server browsing, which is a separate interface (`ISteamMatchmakingServers`)
  and is not wrapped at all.

The lobby callbacks are not wrapped either, apart from the chat one. Subscribe
to `LobbyDataUpdate_t`, `LobbyChatUpdate_t` (someone joined, left or was kicked)
and `GameLobbyJoinRequested_t` with `steam.on`, which decodes them from the
generated layouts. [Flat API](Flat-API) explains the calling convention, and
[Core API](Core-API#on) covers `steam.on`.
