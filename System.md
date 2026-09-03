# System

Since v0.5.0. `steam.system` is the curated layer over `ISteamUtils`: the facts
about the machine and the Steam client this app runs under, plus the two
gamepad keyboards. It is called `system` because the generated `ISteamUtils`
class already owns `steam.utils`.

Everything here reads the running Steam client, so it answers right away.
[showGamepadTextInput](#showgamepadtextinput) is the one exception: it opens
the Big Picture keyboard and resolves when the user is done with it.

One method comes from a different interface. [gameLanguage](#gamelanguage) is
`ISteamApps.GetCurrentGameLanguage`, because it belongs next to
[uiLanguage](#uilanguage) and nowhere else.

The `System` instance is created lazily and cached on the `Steam` object. The
overlay calls of `ISteamUtils` are on [Overlay](Overlay), and avatars have
their own decode in [social.avatar](Social#avatar); [image](#image) here is the
generic form for any Steam image handle.

## appId

```ts
appId(): number
```

The app id this process is running under, as Steam sees it. `steam.appId` is
the one `init` was given; this is Steam's answer, which is the better one to
trust when the app id came from `steam_appid.txt`.

## isSteamDeck

```ts
isSteamDeck(): boolean
```

Whether the app runs on a Steam Deck. Use it to switch to the controller-first
UI and the larger text Valve's Deck Verified checks look for.

SDK 1.65 replaced the old `IsSteamRunningOnSteamDeck` with
`IsRunningOnSteamHardware`, which names the hardware instead of answering yes
or no, so this compares against `k_ESteamHardwareTypeSteamDeck`. It is false on
every other machine, Steam Machine and Steam Frame included. Read
`steam.utils.IsRunningOnSteamHardware()` directly when you care which one.

## Client mode

```ts
isBigPicture(): boolean
isVr(): boolean
isChinaLauncher(): boolean
```

`isBigPicture` is Big Picture mode, which is also the mode a Steam Deck runs
in, and it is what gates the gamepad keyboards. `isVr` is whether Steam runs in
VR. `isChinaLauncher` is the Steam China build, which has its own rules for
anti-addiction and age checks, so an app that ships there must branch on it.

## uiLanguage

```ts
uiLanguage(): string
```

The language the Steam client UI is in, as an API language code, for example
`english` or `german`.

## gameLanguage

```ts
gameLanguage(): string
```

The language this app was launched in, same code format. **This is the one to
localize the game with**: the user may run the client in one language and the
game in another.

## ipCountry

```ts
ipCountry(): string
```

The two letter ISO 3166-1 country code Steam geolocated this user's IP to, for
example `DE`. It is a guess from the IP address, not the country on the
account, so treat it as a default for matchmaking or currency rather than a
fact.

## serverTime

```ts
serverTime(): Date
```

Steam's own wall clock time, as a `Date`. Use it wherever a local clock could
be wrong or tampered with, for example a daily reward or an event window.

```ts
import { init } from 'steamwand.js';

const steam = init({ appId: 480 });
console.log(steam.system.serverTime().toISOString());
console.log(steam.system.gameLanguage(), steam.system.ipCountry());
steam.close();
```

## Idle times

```ts
secondsSinceAppActive(): number
secondsSinceComputerActive(): number
```

Seconds since this app started, and seconds since the last user input anywhere
on this computer. The second one is how you tell an idle machine from an idle
game.

## batteryPower

```ts
batteryPower(): number | 'ac'
```

Remaining battery charge in percent on a laptop or a handheld, or the string
`'ac'` when the machine runs on mains power. Steam reports 255 for mains power;
this turns that into `'ac'` so a plugged-in machine can never look like a
full battery.

```ts
const power = steam.system.batteryPower();
if (power !== 'ac' && power < 20) console.log('save the game');
```

## isOverlayEnabled

```ts
isOverlayEnabled(): boolean
```

Whether the Steam overlay can render over this app. The same read as
[overlay.isEnabled](Overlay#isenabled), here because it is a fact about the
client.

## image

```ts
image(handle: number): SteamImage | null
```

One Steam image by handle, as raw RGBA pixels. Handles come from other calls,
for example the avatar handles on `ISteamFriends`. Two flat calls under the
hood: `GetImageSize` for the dimensions, then `GetImageRGBA` into a buffer of
exactly that size.

Returns `null` when Steam does not know the handle, which includes handle 0.
Throws `Error: steamwand: GetImageRGBA returned false (...)` when the size was
known but the pixels could not be read.

## showGamepadTextInput

```ts
showGamepadTextInput(options: GamepadTextInputOptions): Promise<string | null>
```

Opens the full screen gamepad keyboard and resolves with what the user typed,
or `null` if they dismissed it without submitting.

**It only shows up in Big Picture mode and on Steam Deck.** Everywhere else the
show call fails and this rejects at once. The text is fetched with
`GetEnteredGamepadTextInput` inside the dismissal callback, the only moment
Steam still holds it.

```ts
const name = await steam.system.showGamepadTextInput({
  description: 'Your name',
  maxChars: 32,
});
if (name !== null) console.log(name);
```

Throws `Error: steamwand: ShowGamepadTextInput returned false (not in Big
Picture mode?)`.

## The floating keyboard

```ts
showFloatingGamepadTextInput(
  mode: number, x: number, y: number, width: number, height: number,
): boolean
dismissFloatingGamepadTextInput(): boolean
```

`showFloatingGamepadTextInput` opens the floating keyboard over a text field,
given that field's rectangle in pixels from the top left of the window. `mode`
is an `EFloatingGamepadTextInputMode`: 0 single line, 1 multiple lines, 2
email, 3 numeric. It returns `false` outside Big Picture mode, and
`dismissFloatingGamepadTextInput` returns true when a keyboard was open and is
now closing.

Unlike [showGamepadTextInput](#showgamepadtextinput) this pair does not return
the text. Steam types into whatever field the app has focused, so the app reads
its own field.

## onIpCountryChanged

```ts
onIpCountryChanged(listener: () => void): () => void
```

Subscribes to the country changing under this user's IP, and returns an
unsubscribe function. The callback carries no payload, so read the new value
with [ipCountry](#ipcountry).

## onLowBattery

```ts
onLowBattery(listener: (minutesLeft: number) => void): () => void
```

Subscribes to Steam's low battery warning. Steam sends it once the battery
drops under 10 percent, and again every minute after that, with the minutes it
thinks are left. A good moment to autosave.

```ts
const off = steam.system.onLowBattery((minutes) => {
  console.log(`${minutes} minutes left, saving`);
});
// later: off();
```

## Types

### SteamImage

Returned by [image](#image).

| Field    | Type     | Meaning |
| -------- | -------- | ------- |
| `width`  | `number` | Width in pixels. |
| `height` | `number` | Height in pixels. |
| `rgba`   | `Buffer` | Raw pixels, 4 bytes each in RGBA order, `width * height * 4` long. |

### GamepadTextInputOptions

Taken by [showGamepadTextInput](#showgamepadtextinput). Only `description` is
required.

| Field          | Type     | Default | Meaning |
| -------------- | -------- | ------- | ------- |
| `description`  | `string` | none    | Prompt shown above the keyboard. |
| `mode`         | `number` | `0`     | `EGamepadTextInputMode`: 0 normal, 1 password (the text is masked). |
| `lineMode`     | `number` | `0`     | `EGamepadTextInputLineMode`: 0 single line, 1 multiple lines. |
| `maxChars`     | `number` | `256`   | Maximum characters the user may enter. |
| `existingText` | `string` | `''`    | Text the field starts with. |

## Errors

| Shape | When |
| --- | --- |
| `Error: steamwand: ShowGamepadTextInput returned false (not in Big Picture mode?)` | The keyboard could not be shown, which is the normal outcome outside Big Picture mode and Steam Deck. |
| `Error: steamwand: GetEnteredGamepadTextInput returned false (...)` | Steam had text but refused to copy it out. |
| `Error: steamwand: GetImageRGBA returned false (...)` | [image](#image) read a size but not the pixels. |

Nothing here throws `SteamResultError`: no method waits for a call result.

## What this layer does not do

The rest of `ISteamUtils` is on the raw generated `steam.utils`:

- The overlay calls, wrapped separately on [Overlay](Overlay):
  `SetOverlayNotificationPosition`, `SetOverlayNotificationInset`,
  `BOverlayNeedsPresent`.
- The call-result plumbing, which the dispatch pump owns:
  `IsAPICallCompleted`, `GetAPICallFailureReason`, `GetAPICallResult`.
- `IsRunningOnSteamHardware` in its raw form, when you need to tell a Steam
  Machine or a Steam Frame from a Deck, plus
  `GetSteamHardwareDefaultConfig`.
- `IsRunningUnderProton`, `GetIPv6ConnectivityState`, `GetConnectedUniverse`,
  `GetIPCCallCount` and `CheckFileSignature`.
- `StartVRDashboard`, `IsVRHeadsetStreamingEnabled`,
  `SetVRHeadsetStreamingEnabled` and `SetGameLauncherMode`.
- `InitFilterText` and `FilterText`, Steam's profanity filter.
- `DismissGamepadTextInput`, which closes the full screen keyboard from code
  instead of waiting for the user.

[Flat API](Flat-API) explains the calling convention.

Next: [Controllers](Controllers), the other layer a Steam Deck build needs.
