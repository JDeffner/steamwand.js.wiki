# Social

Since v0.5.0. `steam.social` is the curated layer over `ISteamFriends`: the
local persona, the friend list, avatars, and rich presence. It is called
`social` because the generated `ISteamFriends` class already owns
`steam.friends`.

Nothing here is `async`. Every read answers from the Steam client's local
cache, so the whole layer is synchronous, and the two things that do take time
(persona data for a stranger, avatar pixels) are handled by asking Steam to
fetch and reading again from a callback. The client only caches persona data
for users it has a reason to know about: friends, people in the same lobby, and
anybody you asked for with
[requestUserInformation](#requestuserinformation). For everyone else the reads
answer with an empty string or a zero, not with an error.

The overlay half of the same interface lives on [Overlay](Overlay); clans, chat
and coplay stay on the raw `steam.friends`. The `Social` instance is created
lazily and cached on the `Steam` object. Steam ids are `bigint`.

## The local persona

```ts
personaName(): string
personaState(): number
```

The local user's display name, the one other players see, and their
`EPersonaState`: 0 offline, 1 online, 2 busy, 3 away, 4 snooze, 7 invisible.

## listFriends

```ts
listFriends(flags?: number): Friend[]
```

The friend list with names, states and relationships, in Steam's order.

`flags` is an `EFriendFlags` bit field and defaults to `k_EFriendFlagAll`,
which is everything the client knows about, blocked users and clan members
included. Pass `k_EFriendFlagImmediate` for the plain friend list.

```ts
import { init, flat } from 'steamwand.js';

const steam = init({ appId: 480 });
const online = steam.social
  .listFriends(flat.EFriendFlags.k_EFriendFlagImmediate)
  .filter((f) => f.state !== flat.EPersonaState.k_EPersonaStateOffline);
console.log(online.map((f) => f.name));
steam.close();
```

## friendName and friendState

```ts
friendName(steamId: bigint): string
friendState(steamId: bigint): number
```

One user's persona name and `EPersonaState`. An uncached user reads back as an
empty name and offline (0), and offline is indistinguishable from actually
being offline, so call [requestUserInformation](#requestuserinformation) first
when that matters.

## requestUserInformation

```ts
requestUserInformation(steamId: bigint, nameOnly?: boolean): boolean
```

Asks Steam to fetch persona data for a user who is not a friend. `nameOnly`
(default `false`) fetches only the name and the avatar, which is faster.

Returns `true` when Steam started a fetch and `false` when the data was already
cached. A `false` means no callback follows. The data arrives on
[onPersonaStateChange](#onpersonastatechange); read it back with
[friendName or friendState](#friendname-and-friendstate), or with
[avatar](#avatar).

```ts
const other = 76561197960287930n;
if (steam.social.requestUserInformation(other, true)) {
  steam.social.onPersonaStateChange((e) => {
    if (e.steamId === other) console.log(steam.social.friendName(other));
  });
}
```

## onPersonaStateChange

```ts
onPersonaStateChange(listener: (change: PersonaStateChange) => void): () => void
```

Subscribes to persona changes of any user the client tracks, and returns an
unsubscribe function. This fires often and for many users, the local one
included, so filter on `steamId` before doing work.

## avatar

```ts
avatar(steamId: bigint, size?: AvatarSize): Avatar | null
```

A user's avatar as raw RGBA pixels. `size` is `'small'` (32x32), `'medium'`
(64x64, the default) or `'large'` (184x184), but read the reported `width` and
`height` rather than assuming them.

Steam hands out an image handle first and loads the pixels afterwards, so the
first call for an uncached user returns `null`. Subscribe to
`AvatarImageLoaded_t` with `steam.on` and call this again from the listener.
For a non-friend, call [requestUserInformation](#requestuserinformation) first
to start the fetch at all.

```ts
const me = steam.steamId();
const off = steam.on('AvatarImageLoaded_t', (e) => {
  if (e.m_steamID !== me) return;
  const a = steam.social.avatar(me, 'large');
  if (a) console.log(a.width, a.height, a.rgba.length);
  off();
});
```

Throws `Error: steamwand: GetImageSize returned false (...)` when Steam refuses
the handle it just handed out.

## setRichPresence

```ts
setRichPresence(key: string, value: string): void
```

Sets one rich presence key on the local user. Friends read it with
[getRichPresence](#getrichpresence-and-listrichpresence), and Steam shows the
value of the `status` key in the friend list. The `connect` key is the one
Steam turns into a "Join game" option, which arrives on the other side as
[onGameRichPresenceJoinRequested](#ongamerichpresencejoinrequested).

Steam allows 20 keys, 64 bytes per key and 256 bytes per value. An empty
`value` removes the key.

```ts
steam.social.setRichPresence('status', 'In the lobby');
steam.social.setRichPresence('connect', '+connect_lobby 109775242724');
```

Throws `Error: steamwand: SetRichPresence returned false (...)` when a key or
value is too long, or the 20 key limit is reached.

## clearRichPresence

```ts
clearRichPresence(): void
```

Removes every rich presence key of the local user. Steam has no result for
this, so it cannot fail from JavaScript.

## getRichPresence and listRichPresence

```ts
getRichPresence(steamId: bigint, key: string): string
listRichPresence(steamId: bigint): Record<string, string>
```

One rich presence key of a user, or all of them at once on a null-prototype
object so a key named `toString` is safe. Only friends running the same app
have rich presence, and only once the client cached it. Pass the local Steam id
to read back what [setRichPresence](#setrichpresence) wrote.

## onGameRichPresenceJoinRequested

```ts
onGameRichPresenceJoinRequested(
  listener: (request: RichPresenceJoinRequest) => void,
): () => void
```

Fires when a friend clicks "Join game" while this app is already running. The
connect string is whatever that friend put in their `connect` key. When the app
is not running, Steam passes the same string on the command line as
`+connect <value>` instead, so handle both paths.

## onGameLobbyJoinRequested

```ts
onGameLobbyJoinRequested(listener: (request: LobbyJoinRequest) => void): () => void
```

Fires when the user accepts a lobby invite while this app is running. Pass
`lobbyId` straight to [lobbies.join](Lobbies#join).

```ts
steam.social.onGameLobbyJoinRequested(async (r) => {
  await steam.lobbies.join(r.lobbyId);
});
```

## Types

### Friend

One entry from [listFriends](#listfriends).

| Field          | Type     | Meaning |
| -------------- | -------- | ------- |
| `steamId`      | `bigint` | Steam id of the friend. |
| `name`         | `string` | Persona name, empty while Steam has not cached it. |
| `state`        | `number` | `EPersonaState`. |
| `relationship` | `number` | `EFriendRelationship`: 0 none, 1 blocked, 3 friend. |

### Avatar

Returned by [avatar](#avatar). `AvatarSize` is
`'small' | 'medium' | 'large'`.

| Field    | Type     | Meaning |
| -------- | -------- | ------- |
| `width`  | `number` | Image width in pixels. |
| `height` | `number` | Image height in pixels. |
| `rgba`   | `Buffer` | Raw pixels, 4 bytes each in RGBA order, `width * height * 4` long. |

### PersonaStateChange

| Field         | Type     | Meaning |
| ------------- | -------- | ------- |
| `steamId`     | `bigint` | The user whose persona changed. |
| `changeFlags` | `number` | `EPersonaChange` bit field: which parts changed. |

### RichPresenceJoinRequest

| Field     | Type     | Meaning |
| --------- | -------- | ------- |
| `steamId` | `bigint` | The friend who sent the invite. |
| `connect` | `string` | That friend's `connect` key, max 256 bytes. |

### LobbyJoinRequest

| Field     | Type     | Meaning |
| --------- | -------- | ------- |
| `lobbyId` | `bigint` | Lobby to pass to `steam.lobbies.join`. |
| `steamId` | `bigint` | The friend who invited, or a clan id for a group invite. |

## Errors

| Shape | When |
| --- | --- |
| `Error: steamwand: SetRichPresence returned false (invalid handle or argument?)` | A key or value is over its byte cap, or the 20 key limit is reached. |
| `Error: steamwand: GetImageSize returned false (...)`, `GetImageRGBA returned false (...)` | [avatar](#avatar) got a handle from Steam that Steam then refused. |

Nothing here throws `SteamResultError`, because nothing here waits for a call
result.

## What this layer does not do

The rest of `ISteamFriends` is on the raw generated `steam.friends`:

- The overlay calls, wrapped separately on [Overlay](Overlay).
- Clans: `GetClanCount`, `GetClanName`, `GetClanOfficerCount`, and the clan
  chat calls.
- Coplay: `GetCoplayFriendCount` and `GetFriendCoplayGame`.
- `GetFriendGamePlayed`, which says which app a friend is in and which lobby.
- `SetPersonaName`, `SetPlayedWith`, `SetListenForFriendsMessages` and the
  friend messaging calls.
- The friend groups: `GetFriendsGroupCount` and its index reads.

[Flat API](Flat-API) explains the calling convention.

Next: [Overlay](Overlay), the dialog half of the same interface.
