# Recipes

Working snippets for the tasks a mod tool actually performs. Every block is a
complete file: copy it, change the app id and the paths, run it with `tsx`. The
Steam client must be running and logged in. `steam.close()` stops the dispatch
pump and shuts the API down, so call it before the process ends.

## Upload a new item with progress

`createItem` gives you an empty item, `submitUpdate` fills it. Upload it as
private first so a half finished mod never appears in the public listing, then
flip the visibility when you are done. `onProgress` polls `GetItemUpdateProgress`
every 500 ms by default and `p.status` is an `EItemUpdateStatus` member. Keep the
returned `fileId`, a `bigint`: it is the only handle to the item from now on.

```ts
import { init, flat, type UpdateProgress } from 'steamwand.js';

const VISIBILITY = flat.ERemoteStoragePublishedFileVisibility;
const onProgress = (p: UpdateProgress) => {
  const pct = p.bytesTotal > 0n ? Number((p.bytesProcessed * 100n) / p.bytesTotal) : 0;
  console.log(`status ${p.status} ${pct}%`);
};

async function main() {
  const steam = init({ appId: 480 });
  try {
    const created = await steam.workshop.createItem();
    if (created.legalAgreementRequired) console.warn('accept the Workshop legal agreement first');
    await steam.workshop.submitUpdate(
      created.fileId,
      {
        title: 'Custom Name Lists',
        description: 'Adds name lists for every culture.',
        contentPath: 'C:/mods/name-lists',
        previewPath: 'C:/mods/name-lists/preview.png',
        tags: ['gameplay', 'localization'],
        visibility: VISIBILITY.k_ERemoteStoragePublishedFileVisibilityPrivate,
        changeNote: 'first upload',
      },
      { onProgress, progressIntervalMs: 250 },
    );
    console.log('published as', created.fileId.toString());
  } finally {
    steam.close();
  }
}

void main();
```

## Update an existing item

`submitUpdate` only writes the fields you pass, so a content-only update leaves
title, description and tags alone. Do not pass `contentPath` when you only change
text, because it re-uploads the whole folder. A non-OK result throws
`SteamResultError`, which carries the `operation` and the raw `EResult`.

```ts
import { init, SteamResultError, eResultName } from 'steamwand.js';

const FILE_ID = 3786319531n;

async function main() {
  const steam = init({ appId: 480 });
  try {
    // Text only. The uploaded content is untouched.
    await steam.workshop.submitUpdate(FILE_ID, {
      description: 'Adds name lists for every culture, now including Iberia.',
      changeNote: '1.4.0: Iberian name lists',
    });
    // Content only, later.
    await steam.workshop.submitUpdate(FILE_ID, {
      contentPath: 'C:/mods/name-lists',
      changeNote: '1.4.1: fixed a typo in the Castilian list',
    });
  } catch (err) {
    if (err instanceof SteamResultError) console.error(err.operation, eResultName(err.result));
    else throw err;
  } finally {
    steam.close();
  }
}

void main();
```

## Add translations for several languages

Steam keeps one title and one description per language, and an update handle
writes to exactly one language. A translated item therefore needs one
`submitUpdate` per language, run in sequence, never in parallel. Submit the
default text first, because that is what Steam shows to anyone whose client
language has no translation.

```ts
import { init } from 'steamwand.js';

const FILE_ID = 3786319531n;

const translations: Record<string, { title: string; description: string }> = {
  german: { title: 'Eigene Namenslisten', description: 'Namenslisten fuer jede Kultur.' },
  french: { title: 'Listes de noms', description: 'Des listes de noms pour chaque culture.' },
  schinese: { title: '自定义名称列表', description: '为每种文化添加名称列表。' },
};

async function main() {
  const steam = init({ appId: 480 });
  try {
    // Default (English) text first.
    await steam.workshop.submitUpdate(FILE_ID, {
      title: 'Custom Name Lists',
      description: 'Adds name lists for every culture.',
      changeNote: 'text update',
    });
    for (const [language, text] of Object.entries(translations)) {
      await steam.workshop.submitUpdate(FILE_ID, { language, ...text });
      console.log('wrote', language);
    }
    // Read one back to confirm.
    const de = await steam.workshop.getItem(FILE_ID, { language: 'german' });
    console.log(de?.title, '|', de?.description);
  } finally {
    steam.close();
  }
}

void main();
```

`language` takes Steam's API language code (`german`, `schinese`, `brazilian`),
not the display name and not an ISO code. See
[Workshop](Workshop#per-language-text).

## Walk a user's published items page by page

`getUserItems` takes a 1-based page and a 32-bit account id, which is the lower
half of the Steam id. `steam.accountId()` gives you the local user's. Each page
holds at most `flat.kNumUGCResultsPerPage` (50) items, and `totalResults` counts
the whole list, so stop when you have collected that many or when a page comes
back empty.

```ts
import { init, flat, type WorkshopItem } from 'steamwand.js';

async function main() {
  const steam = init({ appId: 480 });
  try {
    const all: WorkshopItem[] = [];
    let total = 0;
    for (let page = 1; ; page++) {
      const result = await steam.workshop.getUserItems(page, steam.accountId(), {
        sortOrder: flat.EUserUGCListSortOrder.k_EUserUGCListSortOrder_CreationOrderDesc,
      });
      total = result.totalResults;
      all.push(...result.items);
      if (result.items.length === 0 || all.length >= total) break;
    }
    console.log(`${all.length} of ${total} items`);
    for (const item of all) {
      const updated = new Date(item.timeUpdated * 1000).toISOString().slice(0, 10);
      console.log(item.fileId.toString(), updated, item.title, item.statistics.numSubscriptions);
    }
  } finally {
    steam.close();
  }
}

void main();
```

Change `listType` to read another list, for example
`flat.EUserUGCList.k_EUserUGCList_Subscribed` or `k_EUserUGCList_Favorited`.

## Read an item that belongs to another app

`getItem` queries by published file id, and the file id is global. A tool
initialized on Spacewar (480) can therefore read a Crusader Kings III item
without owning or running that game. `longDescription: true` gives the full
description instead of the truncated preview text, and `language` picks which
translation you get back.

```ts
import { init } from 'steamwand.js';

const CK3_ITEM = 3786319531n;

async function main() {
  const steam = init({ appId: 480 });
  try {
    const item = await steam.workshop.getItem(CK3_ITEM, {
      language: 'japanese',
      longDescription: true,
    });
    if (!item) return console.log('no such item');
    console.log(item.title, 'in app', item.consumerAppId);
    console.log('owner', item.ownerSteamId.toString());
    console.log('preview', item.previewUrl);
    console.log('subscriptions', item.statistics.numSubscriptions ?? 0n);
  } finally {
    steam.close();
  }
}

void main();
```

For a user's items from another app, pass `appId` to `getUserItems`. It is used
as both the creator app id and the consumer app id of the query.

## List subscribed items and their install paths

This is raw `ISteamUGC` territory, so out params are `Buffer`s you allocate
yourself: 8 bytes per `uint64`, 4 bytes per `uint32`. `GetSubscribedItems` writes
an array of `PublishedFileId_t`, so the buffer is `8 * count` bytes and you read
each id with `readBigUInt64LE(i * 8)`. `GetItemState` returns a bit field of
`EItemState` flags, so test it with `&`. Pass the same `bIncludeLocallyDisabled`
to `GetNumSubscribedItems` and `GetSubscribedItems` or the counts disagree.

```ts
import { init, flat } from 'steamwand.js';

const S = flat.EItemState;
const NAMED_STATES: [number, string][] = [
  [S.k_EItemStateSubscribed, 'subscribed'], [S.k_EItemStateInstalled, 'installed'],
  [S.k_EItemStateNeedsUpdate, 'needs-update'], [S.k_EItemStateDownloading, 'downloading'],
  [S.k_EItemStateDownloadPending, 'download-pending'], [S.k_EItemStateLegacyItem, 'legacy'],
  [S.k_EItemStateDisabledLocally, 'disabled-locally'],
];
const stateFlags = (state: number) =>
  NAMED_STATES.filter(([bit]) => state & bit).map(([, name]) => name).join(',') || 'none';

function main() {
  const steam = init({ appId: 480 });
  try {
    const count = steam.ugc.GetNumSubscribedItems(false);
    const ids = Buffer.alloc(count * 8);
    const written = steam.ugc.GetSubscribedItems(ids, count, false);
    for (let i = 0; i < written; i++) {
      const fileId = ids.readBigUInt64LE(i * 8);
      const size = Buffer.alloc(8); // uint64 out
      const folder = Buffer.alloc(1024); // char[] out
      const ts = Buffer.alloc(4); // uint32 out
      const installed = steam.ugc.GetItemInstallInfo(fileId, size, folder, folder.length, ts);
      const path = installed
        ? folder.toString('utf8', 0, Math.max(folder.indexOf(0), 0))
        : '(not installed)';
      console.log(fileId.toString(), stateFlags(steam.ugc.GetItemState(fileId)), path);
    }
  } finally {
    steam.close();
  }
}

main();
```

`GetItemInstallInfo` returns `false` when the item is not installed, and then the
buffers still hold whatever you allocated them with, so check the return value
before you read them. `size` holds the bytes on disk, `ts` the Unix timestamp of
the last update.

## Download an item and wait for it

`DownloadItem` only queues the download and returns a `boolean`, so the return
value tells you nothing about the outcome. The result arrives as two plain
callbacks: `DownloadItemResult_t` when the transfer ends (with `m_eResult`) and
`ItemInstalled_t` when the files are on disk. `steam.on` subscribes by struct
name, decodes with the generated per-platform layout, and returns an unsubscribe
function. Filter on `m_nPublishedFileId`, because both callbacks fire for every
item the client downloads. `GetItemDownloadInfo` fills two `uint64` out params
for a progress bar.

```ts
import { init, flat } from 'steamwand.js';

const FILE_ID = 3786319531n;

function main() {
  const steam = init({ appId: 480 });
  const offDownload = steam.on<flat.DownloadItemResult_t>('DownloadItemResult_t', (d) => {
    if (d.m_nPublishedFileId === FILE_ID) console.log('transfer result', d.m_eResult);
  });
  const offInstalled = steam.on<flat.ItemInstalled_t>('ItemInstalled_t', (d) => {
    if (d.m_nPublishedFileId !== FILE_ID) return;
    const folder = Buffer.alloc(1024);
    steam.ugc.GetItemInstallInfo(FILE_ID, Buffer.alloc(8), folder, folder.length, Buffer.alloc(4));
    console.log('installed at', folder.toString('utf8', 0, Math.max(folder.indexOf(0), 0)));
    offDownload();
    offInstalled();
    clearInterval(ticker);
    steam.close();
  });
  if (!steam.ugc.DownloadItem(FILE_ID, true)) {
    steam.close();
    return console.error('DownloadItem returned false (not subscribed, or unknown id)');
  }
  const ticker = setInterval(() => {
    const done = Buffer.alloc(8);
    const total = Buffer.alloc(8);
    if (steam.ugc.GetItemDownloadInfo(FILE_ID, done, total)) {
      console.log(`${done.readBigUInt64LE(0)} / ${total.readBigUInt64LE(0)} bytes`);
    }
  }, 500);
}

main();
```

Compare `m_eResult` against `flat.EResult.k_EResultOK`. The dispatch pump is
`unref`'d, so it never holds the process open by itself. The `setInterval` above
does, which is what keeps this script alive until the install callback clears it.

## Unlock an achievement

`SetAchievement` writes to the local cache only. Nothing reaches Steam, and no
toast appears, until `StoreStats` succeeds. Both return `false` when the
achievement name is not defined for this app id. `GetAchievement` reports the
current state through a one-byte out param, and `ClearAchievement` plus
`StoreStats` puts it back while you test.

```ts
import { init } from 'steamwand.js';

const ACHIEVEMENT = 'ACH_WIN_ONE_GAME';

function main() {
  const steam = init({ appId: 480 });
  try {
    const achieved = Buffer.alloc(1);
    if (steam.userStats.GetAchievement(ACHIEVEMENT, achieved)) {
      console.log('already unlocked?', achieved[0] === 1);
    }
    if (!steam.userStats.SetAchievement(ACHIEVEMENT)) {
      return console.error('unknown achievement name for this app id');
    }
    if (!steam.userStats.StoreStats()) return console.error('StoreStats failed');
    console.log('unlocked', ACHIEVEMENT);
  } finally {
    steam.close();
  }
}

main();
```

## Read DLC and the install directory

`GetAppInstallDir` and `BGetDLCDataByIndex` both write into `char` buffers you
allocate, and neither trims the result, so cut it at the first NUL with
`indexOf(0)`. `BGetDLCDataByIndex` fills three out params at once: a `uint32`
app id, a one-byte boolean, and the name buffer.

```ts
import { init } from 'steamwand.js';

const CK3 = 1158310;
const cstr = (buf: Buffer) => buf.toString('utf8', 0, Math.max(buf.indexOf(0), 0));

function main() {
  const steam = init({ appId: 480 });
  try {
    const folder = Buffer.alloc(1024);
    steam.apps.GetAppInstallDir(CK3, folder, folder.length);
    console.log('installed at', cstr(folder), 'owned', steam.apps.BIsSubscribedApp(CK3));
    console.log('game language', steam.apps.GetCurrentGameLanguage());
    for (let i = 0; i < steam.apps.GetDLCCount(); i++) {
      const dlcAppId = Buffer.alloc(4);
      const available = Buffer.alloc(1);
      const name = Buffer.alloc(256);
      if (!steam.apps.BGetDLCDataByIndex(i, dlcAppId, available, name, name.length)) continue;
      const id = dlcAppId.readUInt32LE(0);
      console.log(id, cstr(name), 'installed:', steam.apps.BIsDlcInstalled(id));
    }
  } finally {
    steam.close();
  }
}

main();
```

`GetDLCCount` and `BGetDLCDataByIndex` report DLC for the app id the process was
initialized with, so run this under the app id you care about.

## Run the binding in a child process

An FFI mistake, a wrong buffer size or a bad handle, faults inside the native
library and takes the whole process down. There is no exception to catch. If the
host must survive (a VS Code extension, an editor plugin, a build server), run
steamwand in a forked child and treat a non-zero exit as a failed job. This is
how the CK3 modding toolkit uses it. The child does one job and exits:

```ts
// steam-worker.ts
import { init } from 'steamwand.js';

type Job = { fileId: string; title: string; contentPath: string };

process.on('message', async (job: Job) => {
  const steam = init({ appId: 1158310 });
  try {
    await steam.workshop.submitUpdate(BigInt(job.fileId), {
      title: job.title,
      contentPath: job.contentPath,
      changeNote: 'published from the toolkit',
    });
    process.send?.({ ok: true });
  } catch (err) {
    process.send?.({ ok: false, error: (err as Error).message });
  } finally {
    steam.close();
    process.exit(0);
  }
});
```

The parent never loads steamwand at all:

```ts
// host.ts
import { fork } from 'node:child_process';

function publish(job: { fileId: string; title: string; contentPath: string }) {
  return new Promise<void>((resolve, reject) => {
    const child = fork(require.resolve('./steam-worker'));
    let settled = false;
    child.on('message', (msg: { ok: boolean; error?: string }) => {
      settled = true;
      if (msg.ok) resolve();
      else reject(new Error(msg.error));
      child.kill();
    });
    child.on('exit', (code) => {
      if (!settled) reject(new Error(`steam worker died (exit code ${code})`));
    });
    child.send(job);
  });
}

publish({ fileId: '3786319531', title: 'Names', contentPath: 'C:/mods/name-lists' })
  .then(() => console.log('published'))
  .catch((err) => console.error(err.message));
```

Send `bigint` file ids across the process boundary as strings, because the IPC
channel uses JSON, which cannot carry a `bigint`. Convert back with `BigInt(...)`
in the child. Keep the child short-lived, one job per fork, so a fault can only
lose that job.
