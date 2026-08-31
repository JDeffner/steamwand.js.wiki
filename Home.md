# steamwand.js

TypeScript bindings for the Steamworks SDK with no native build step. The
binding layer is generated from `steam_api.json`, Valve's own machine-readable
description of the flat C API, and called through [koffi](https://koffi.dev)
FFI. `pnpm add steamwand.js` installs one dependency and the `steam_api`
redistributables. There is no node-gyp step, no prebuild matrix, and no C++ in
this repo.

Every other Node binding makes you compile someone else's native code to add a
function. greenworks is NAN-era C++ built on the pre-2014 RemoteStorage
workshop API. steamworks.js is solid, but each contribution means Rust,
napi-rs, and a three-platform build matrix; adding one setter
(`SetItemUpdateLanguage`) took two forked repos and a patch file. Here the flat
surface is already generated: 25 interfaces, 801 functions, and 191
callback structs with per-platform offset tables. When a new SDK ships, you
regenerate instead of porting.

## Quickstart

```ts
import { init } from 'steamwand.js';

async function main() {
  const steam = init({ appId: 480 }); // 480 is Spacewar, Valve's public test app
  console.log(steam.friends.GetPersonaName()); // 'joel'
  console.log(steam.steamId()); // 76561198000000000n
  console.log(steam.apps.GetCurrentGameLanguage()); // 'english'

  const stop = steam.on<{ m_nPublishedFileId: bigint }>('ItemInstalled_t', (d) =>
    console.log('item installed', d.m_nPublishedFileId),
  );

  const { fileId } = await steam.workshop.createItem();
  console.log('created', fileId);

  stop();
  steam.close();
}

main();
```

The Steam client must be running and logged in. 64-bit values (Steam ids, file
ids, handles) are `bigint` everywhere.

## Pages

| Page | What it covers |
| --- | --- |
| [Home](Home) | This page: what the library is, and where everything else lives. |
| [Getting-Started](Getting-Started) | Requirements, install, app id setup, your first script, process lifecycle. |
| [Core-API](Core-API) | `init`, `InitOptions`, the `Steam` class, the error classes, every package export. |
| [Workshop](Workshop) | The curated `steam.workshop` layer: create, update, query, delete, per-language text. |
| [Flat-API](Flat-API) | The generated `flat` namespace: interface classes, enums, consts, struct layouts. |
| [How-It-Works](How-It-Works) | The loader, the manual dispatch pump, and the offset-table struct decoder. |
| [Recipes](Recipes) | Short worked examples for common jobs. |
| [Troubleshooting](Troubleshooting) | Init failures, missing libraries, calls that never resolve, hard crashes. |
| [Regenerating](Regenerating) | Pointing the generator at a new SDK and checking the output. |
| [Development](Development) | Repo layout, tests, offline and live test runs. |

## Status and scope

The committed output is generated from SDK 1.65 (`sdk.lock.json` records the
version and the `steam_api.json` hash). Not covered:

- Game server APIs are not wired up.
- 18 of the 819 flat functions are skipped: those taking C function pointers
  (debug hooks, netsockets status callbacks) and those passing structs by value
  (Steam Input action data). The generator lists every skip when it runs.
- Structs containing C unions (`SteamNetworkingIdentity` and relatives) get no
  layout table, because `steam_api.json` cannot express unions and a guessed
  layout would read garbage. They are excluded loudly, not wrongly.
- An FFI mistake crashes the process instead of throwing. If you embed this in
  something that must survive (a VS Code extension, an editor), run it in a
  child process.

The SDK itself is not in this repo. Valve's license does not allow
redistributing the headers or `steam_api.json`, so regeneration needs your own
SDK download. See [Regenerating](Regenerating). Shipping the redistributable
binaries (`steam_api64.dll` and friends) is allowed, and they are in the
package under `runtime/`.
