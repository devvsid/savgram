<p align="center">
  <img src="assets/banner.svg" width="100%" alt="entinyGram" />
</p>

# entinyGram

an independent patchset on top of official Telegram and Inugram.

[download](https://github.com/entinyGram/android/releases) · [website](https://entaytion.is-a.dev/entinygram) · [channel](https://t.me/entinyGram) · [donate](https://entaytion.is-a.dev/donate)

## highlights

everything entinygram adds lives in **settings → entinygram**, grouped into pages. the full list is in [FEATURES.md](FEATURES.md).

- [hidden chats](FEATURES.md#privacy--protection): hide selected chats behind a separate Secret PIN from search, folders, storage usage and notifications.
- [ghost mode](FEATURES.md#privacy--protection): hide read receipts, story views, online status and typing.
- [kept deleted messages](FEATURES.md#privacy--protection): keep deleted messages and browse the edit history.
- [protected content](FEATURES.md#unlocks--restrictions): copy, save and forward from protected chats.
- [translation & ai](FEATURES.md#translation--ai): translate chats, transcribe voice, use your own ai providers.
- [local chat folders](FEATURES.md#chat-list--folders): create more folders after reaching telegram's limit.
- [custom interface](FEATURES.md#appearance--customization): themes, tabs, chat layout and message menus.
- [plugin system](FEATURES.md#proxy-plugins--performance): plugins from the catalog or your own with the sdk.

## hidden chats

**Hidden Chats** keeps chosen chats completely out of sight while leaving the rest of the app looking ordinary.

- **hidden entry point:** nothing shows up in regular Settings — **press and hold the Search button** on the chat list to open the unlock prompt.
- **separate secret pin:** uses its own numeric Secret PIN per account, with an automatic cooldown after 5 wrong guesses.
- **decoy disguise:** supports a biometric fingerprint prompt (scanning opens your normal chat list; tap **Use PIN** for Hidden Chats), a separate **Decoy PIN**, and an optional **Accept app passcode as decoy** toggle (off by default, enforced distinct from your Secret PIN).
- **hidden across the app:** selected chats stay out of your main chat list, folders, Search results, Forward/Share sheets, Recent Chats, launcher shortcuts, unread badges, notifications, incoming calls (optional while locked), and **Storage Usage / cache details**.
- **auto-lock & controls:** locks and returns to the normal chat list when turning the screen off, leaving the app, switching accounts, or leaving Hidden Chats (while keeping attachments/forwarding working from an unlocked hidden chat). Includes screenshot blocking and an optional screen-off call hang-up toggle (off by default; keeps proximity ear calls and normal calls untouched).
- **privacy scope:** local UI hiding on the device only — it does not encrypt local databases/media on disk or hide chats across other logged-in devices.

## docs

- [contributor guide](docs/README.md): setup, workspace layout, local builds and release CI.
- [features and patches](FEATURES.md): what ships and where it lives.
- [JavaScript and Python SDKs](docs/README.md#plugin-development): guides for plugin authors.

## credits

entinygram builds on [inugram](https://github.com/teidesu/inugram) by [@teidesu](https://github.com/teidesu) and the official [telegram for android](https://github.com/TelegramMessenger/Telegram-Android) client. thanks to the forks credited next to each feature in [FEATURES.md](FEATURES.md).

## license

the patchset and fork code are released under the [MIT license](LICENSE). the built app contains telegram for android (GPL-2.0-or-later) and other third-party components under their own licenses.
