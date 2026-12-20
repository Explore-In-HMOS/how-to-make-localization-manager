# How To Make Localization Manager

Smart wearable (HarmonyOS watch) codelab, "Quick Localization Manager": one scrollable page with an in-app language switch (English, Turkish, German, French, Spanish) and a playground for an ArkData device-local KV store. The user can open, close and delete the store, and put, get and delete key/value pairs typed into two text fields; the last result is shown in a log box. The chosen language is saved in the same KV store and restored on launch. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch); also declares phone, `deviceTypes: ["phone", "wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page (`KvStoreDemo` in `pages/Index.ets`) |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkData (`distributedKVStore`, `SINGLE_VERSION`, security level S3, no sync), Basic Services Kit, Performance Analysis Kit (`hilog`) |
| Permissions | None |
| Bundle name | `com.hmosdemos.wearable.how_to_make_localization_manager` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | UI: language buttons, store controls, key/value inputs, PUT/GET/DEL, log |
| `entry/src/main/ets/pages/KVStoreService.ets` | `KVStoreService` singleton (`kvStoreService`): promise wrapper over the callback KV APIs, key/value size checks, `utf8ByteLength()` |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Calls `kvStoreService.init(context, bundleName)` in `onCreate` |
| `entry/src/main/ets/util/Constants.ets` | Translation tables `EN`, `TR`, `DE`, `FR`, `ES` as `WordModel[]` |
| `entry/src/main/ets/model/WordModel.ets` | `langId`, `key`, `value` |
| `entry/src/main/ets/util/LangService.ets` | Older language helper (EN/TR only); not imported anywhere |
| `entry/src/main/ets/util/Logger.ets` | `hilog` wrapper |

## How localization and storage work

- UI strings are not resource strings: the page fills `@State words: Map<string, string>` from the `Constants.ets` table for the current `lang` (`loadWords()`), and every label reads `this.words.get('<key>')`. A new language needs a new table with the same 14 keys, a button, and a case in `loadLanguage()` and `loadWords()`.
- The language is stored as key `lang` with values `'1'` to `'5'` (EN, TR, DE, FR, ES) in the store `Store`, the same store the user edits. Deleting key `lang` or the whole store resets the language to English on next launch; switching language while the store is closed fails, since `put` needs an open store.
- `KVStoreService.init()` must run before `openStore()`; the page opens the store in `aboutToAppear`.
- Limits enforced in `validateKeyValue()`: key at most 1024 bytes, value at most 4 MB.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install` (no third-party packages).
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Keep all five translation tables in sync with the same keys.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
