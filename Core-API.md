# Core API

The handwritten surface: one function to start, one class to hold everything,
four error types. The curated workshop layer is on [Workshop](Workshop), and
the generated interface classes are on [Flat-API](Flat-API).

```ts
import { init, Steam, SteamInitError, SteamResultError, flat } from 'steamwand.js';
```

## init

```ts
function init(opts?: InitOptions): Steam;
```

Initializes the Steam API and returns a ready `Steam`. In order:

1. When `opts.appId` is given, sets `process.env.SteamAppId` and
   `process.env.SteamGameId` to that number as a string.
2. Loads the redistributable (`opts.libPath`, or the bundled one for this
   platform).
3. Calls `SteamAPI_InitFlat` with a 1024-byte error buffer.
4. On failure, throws `SteamInitError` carrying Valve's own diagnostic text.
5. Calls `SteamAPI_ManualDispatch_Init`, creates the dispatch pump on the
   pipe from `SteamAPI_GetHSteamPipe`, and starts it.

`steam.appId` is `opts.appId` when given, otherwise
`Number(process.env.SteamAppId ?? 0)`.

**Throws.** `SteamInitError` when `SteamAPI_InitFlat` returns anything other
than `k_ESteamAPIInitResult_OK`. `err.initResult` is the raw
`ESteamAPIInitResult` value, and `err.message` is Steam's text, or
`SteamAPI_InitFlat failed (<result>)` when Steam wrote nothing. A missing or
unloadable library throws from koffi before that point, and an unsupported
`process.platform` throws `steamwand: unsupported platform <name>`.

Calling `init` twice in one process is not supported: manual dispatch owns the
process-wide callback queue.

## InitOptions

| Option | Type | Default | Meaning |
| --- | --- | --- | --- |
| `appId` | `number` | none | App id to initialize under. Omit to rely on `steam_appid.txt` or an existing `SteamAppId` environment variable. |
| `libPath` | `string` | the bundled `runtime/<platform>/steam_api*` file | Absolute path of the `steam_api` library to load. |
| `pumpIntervalMs` | `number` | `50` | Manual-dispatch pump interval in milliseconds. |

## class Steam

Returned by `init`. The constructor is public
(`new Steam(native, dispatch, appId)`), but it expects an already initialized
`SteamNative` and a started `SteamDispatch`, so use `init`.

### Properties

| Member | Type | Notes |
| --- | --- | --- |
| `appId` | `number` | The app id this instance was initialized with. Readonly. |
| `native` | `SteamNative` | The loaded library and the symbol cache. Readonly. |
| `dispatch` | `SteamDispatch` | The running callback pump. Readonly. |

### Interface getters

Each getter builds its interface class on first access and caches it for the
lifetime of the `Steam` object. Construction calls the versioned accessor
(`SteamAPI_SteamApps_v009` and friends) and throws
`steamwand: <accessor> returned null (is Steam initialized?)` if Steam hands
back nothing.

| Getter | Type |
| --- | --- |
| `steam.user` | `flat.ISteamUser` |
| `steam.friends` | `flat.ISteamFriends` |
| `steam.utils` | `flat.ISteamUtils` |
| `steam.apps` | `flat.ISteamApps` |
| `steam.userStats` | `flat.ISteamUserStats` |
| `steam.ugc` | `flat.ISteamUGC` |
| `steam.workshop` | `Workshop`, the curated layer over `ugc` |

The other 19 interfaces have no getter. Build them from `steam.native`, once,
and keep the instance:

```ts
const storage = new flat.ISteamRemoteStorage(steam.native);
console.log(storage.GetFileCount());
```

### steamId

```ts
steamId(): bigint;
```

The local user's 64-bit Steam id, straight from `ISteamUser.GetSteamID()`.

### accountId

```ts
accountId(): number;
```

The lower 32 bits of the Steam id, as a `number`
(`Number(this.steamId() & 0xffffffffn)`). This is the value the UGC query
functions want, for example `steam.workshop.getUserItems(1, steam.accountId())`.

### on

```ts
on<T>(callbackName: string, listener: (data: T) => void): () => void;
```

Subscribes to a plain Steam callback by its struct name, for example
`'ItemInstalled_t'` or `'DownloadItemResult_t'`. The name is looked up in the
generated callback table, the payload is decoded with the layout for this
platform (the `win64` table on Windows, `posix` elsewhere), and the decoded
object is handed to the listener. Fields keep their C names.

Returns an unsubscribe function. `T` is not checked against the layout, so
declare it from the struct's real fields.

```ts
const stop = steam.on<{ m_unAppID: number; m_nPublishedFileId: bigint }>(
  'ItemInstalled_t',
  (d) => console.log(d.m_unAppID, d.m_nPublishedFileId),
);
stop();
```

**Throws** `steamwand: unknown callback struct '<name>'` for a name that is not
in the table. Call results (the reply to an async call, such as
`CreateItemResult_t`) do not arrive here; they resolve the promise returned by
the call instead.

### close

```ts
close(): void;
```

Stops the pump and calls `SteamAPI_Shutdown`. Idempotent: the second call
returns immediately. Pending async calls reject with
`steamwand: dispatch stopped while call was in flight`.

## Value conventions

- **64-bit values are `bigint`.** Steam ids, published file ids, UGC query
  handles, update handles, and API call handles. Write literals with the `n`
  suffix: `steam.workshop.getItem(3141592653n)`. Parameters that accept an id
  are typed `bigint | number` so a small literal still works, but returns are
  always `bigint`.
- **Out parameters are `Buffer`s you allocate.** The generated signature is
  `Buffer | null`, and the size argument is separate, so pass `buf.length`
  yourself. Read the result back with the normal Buffer methods.

  ```ts
  const name = Buffer.alloc(256);
  if (steam.apps.GetCurrentBetaName(name, name.length)) {
    console.log(name.toString('utf8', 0, name.indexOf(0)));
  }
  ```

- **`const char *` returns are plain strings.** koffi copies them, so there is
  nothing to free.
- **String array parameters use `stringArray`.** Anywhere the flat API takes a
  `SteamParamStringArray_t *`, pass `stringArray(['gameplay', 'ui'])`.
- **Enums are plain const objects**, not TypeScript enums:
  `flat.EResult.k_EResultOK`, `flat.EWorkshopFileType.k_EWorkshopFileTypeCommunity`.

## Errors

### SteamInitError

```ts
class SteamInitError extends Error {
  readonly initResult: number; // ESteamAPIInitResult
}
```

Thrown only by `init`. `message` is Valve's diagnostic text from the
`SteamAPI_InitFlat` error buffer, so it says things like which app id was
expected or that no Steam client is running.

### SteamResultError

```ts
class SteamResultError extends Error {
  readonly operation: string; // e.g. 'CreateItem'
  readonly result: number; // EResult
}
```

Thrown by the [Workshop](Workshop) layer when a call completes with a
non-OK `EResult`. The message is `${operation} failed: ${eResultName(result)}`,
for example `SubmitItemUpdate failed: k_EResultAccessDenied`.

### SteamApiCallError

```ts
class SteamApiCallError extends Error {
  readonly callbackId: number;
}
```

Thrown when the call itself never produced a usable result, which is different
from a call that completed with a bad `EResult`. Three messages:

| Message | Cause |
| --- | --- |
| `Steam returned an invalid API call handle` | The flat function returned handle `0`. `callbackId` is `0`. |
| `SteamAPI_ManualDispatch_GetAPICallResult failed` | Steam refused to hand over the completed result. |
| `Steam reported an IO failure for this API call` | Steam set the `bFailed` flag on the result. |

### eResultName

```ts
function eResultName(result: number): string;
```

The `EResult` constant name for a number, for example `1` gives
`'k_EResultOK'`. Unknown values come back as `` `EResult(${result})` ``.

### Plain Errors

Not every failure has a class. These are thrown as `Error`, all prefixed with
`steamwand:`.

| Message | Thrown by |
| --- | --- |
| `unsupported platform <name>` | The loader, on a `process.platform` that is not win32, linux, or darwin. |
| `<accessor> returned null (is Steam initialized?)` | An interface constructor. |
| `unknown callback struct '<name>'` | `steam.on`. |
| `dispatch stopped while call was in flight` | `close()`, for each pending call. |
| `buffer too small for struct (<n> < <size>)` | `decodeStruct`, on a payload shorter than the layout. |
| `no generated layout for struct <name>` | `flat.layoutOf`, for a struct with no layout table (unions are excluded). |

## Package exports

Everything below is exported from the package root.

| Export | Kind | Purpose |
| --- | --- | --- |
| `init` | function | Initialize Steam and start the pump. Returns `Steam`. |
| `Steam` | class | The handle returned by `init`: interfaces, callbacks, shutdown. |
| `InitOptions` | type | Options accepted by `init`. |
| `SteamNative` | class | The loaded `steam_api` library, its core exports, and the symbol cache. |
| `SteamDispatch` | class | The manual dispatch pump: `runFrame`, `callResult`, `on`, `start`, `stop`. |
| `SteamApiCallError` | class | An async call that produced no usable result. |
| `SteamInitError` | class | `SteamAPI_InitFlat` failed. |
| `SteamResultError` | class | A call completed with a non-OK `EResult`. |
| `eResultName` | function | `EResult` number to constant name. |
| `decodeStruct` | function | Decode raw callback bytes with a `StructLayout`. |
| `StructLayout` | type | `{ size, fields }` for one struct on one platform. |
| `FieldLayout` | type | `{ name, offset, type }` for one field. |
| `FieldType` | type | The field type union used by `FieldLayout`. |
| `stringArray` | function | Build a `SteamParamStringArray_t` argument from a `string[]`. |
| `Workshop` | class | The curated workshop layer. See [Workshop](Workshop). |
| `QueryOptions` | type | Language and description options for workshop queries. |
| `UpdateProgress` | type | Status and byte counts reported during an upload. |
| `WorkshopItem` | type | One workshop item, decoded and named. |
| `WorkshopItemUpdate` | type | The fields one `submitUpdate` writes. |
| `WorkshopStatistic` | type | Names of the item statistics that queries return. |
| `UserItemsPage` | type | One page of a user's items plus `totalResults`. |
| `flat` | namespace | The whole generated layer: 25 interface classes, enums, consts, struct and callback layouts. See [Flat-API](Flat-API). |

`SteamNative` and `SteamDispatch` are exported because `steam.native` and
`steam.dispatch` have those types, and because an async flat call needs the
pump directly:

```ts
const call = steam.ugc.CreateItem(steam.appId, flat.EWorkshopFileType.k_EWorkshopFileTypeCommunity);
const result = await steam.dispatch.callResultStruct<flat.CreateItemResult_t>(
  call,
  flat.layoutOf('CreateItemResult_t'), // picks the win64 or posix table for you
);
console.log(result.m_eResult, result.m_nPublishedFileId);
```

[How-It-Works](How-It-Works) explains the pump, the loader, and the offset
tables. [Recipes](Recipes) has worked examples.
