<p align="center">
  <img src="assets/logo.png" alt="Compendium" width="160">
</p>

<h1 align="center">Compendium</h1>

<p align="center">An unofficial companion for <strong>Sorcery: Contested Realm</strong>.<br>Your cards, collection, decks and matches in one Android app.</p>

This repository holds the public alpha releases of Compendium. Each release is a signed APK you install yourself. The app is in alpha: features are still changing, expect rough edges, and please report what you find.

## What it does

Compendium is one app with five parts.

| | |
|---|---|
| **Home** | Your decks, your figures, and a quick way back to the last thing you opened. |
| **Collection** | Track what you own by printing and finish, keep wanted lists, and add cards by pointing the camera at them with The Seer. |
| **Decks** | Build and manage decks, see their stats, compare them with your collection, and share them by link or QR code. Explore shows decks other players have shared. |
| **Play** | A life counter for your matches, with a journal of every game, your rivals and your record. |
| **Browse** | Every card, the rules and the official FAQs, searchable offline. Community Rulings let you read and ask questions about how cards work. Add your own notes and bookmarks. |

It works offline. You sign in once (Google, Discord or email), and after that the app keeps working with no connection. When you are back online, your collection, decks and matches sync to your account, and the same account opens on the website at [compendium.sadkinglabs.com](https://compendium.sadkinglabs.com).

Card art is the one thing that needs a connection the first time you see a card. After that it is kept on your phone.

## A quick tour

The five parts sit along the bottom of the screen.

<table>
  <tr>
    <td align="center" valign="top" width="33%"><img src="assets/guide/home.png" alt="Home" width="200"><br><b>Home</b><br>Your page, your decks, and quick ways to start: create a deck, add cards, start a match, or open The Seer.</td>
    <td align="center" valign="top" width="33%"><img src="assets/guide/collection.png" alt="Collection" width="200"><br><b>Collection</b><br>How much of the game you own, where your cards are kept, and your wanted lists.</td>
    <td align="center" valign="top" width="33%"><img src="assets/guide/decks.png" alt="Decks" width="200"><br><b>Decks</b><br>Your library of decks. Explore shows the decks other players have made public.</td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="assets/guide/play.png" alt="Play" width="200"><br><b>Play</b><br>Your record, a calendar of your matches, and the journal. Tap <b>+</b> to start a match.</td>
    <td align="center" valign="top"><img src="assets/guide/browse.png" alt="Browse" width="200"><br><b>Browse</b><br>Every card, the rules, your bookmarks and notes (Marginalia) and Community Rulings. Search it all from the bar at the bottom.</td>
    <td align="center" valign="top"><img src="assets/guide/life-counter.png" alt="The life counter in a match" width="200"><br><b>Life counter</b><br>Life, mana and thresholds for both players on one phone, facing each other, or a match across two phones.</td>
  </tr>
</table>

## Requirements

- An Android phone running **Android 10 or later**, with a 64-bit ARM processor. That covers almost every phone sold since 2019.
- An up-to-date **Android System WebView** (it updates through the Play Store).
- Phones without Google services that use Huawei's own WebView are not tested and may not work.

## Install with Obtainium (recommended)

[Obtainium](https://github.com/ImranR98/Obtainium) is a free, open-source app that installs apps straight from their release pages and tells you when a new version is out. Set it up once and it keeps Compendium up to date.

1. **Install Obtainium.** On your phone, open [Obtainium's releases page](https://github.com/ImranR98/Obtainium/releases/latest). Scroll down to **Assets**, download `app-arm64-v8a-release.apk` and open it. (If that one will not install, `app-release.apk` works on every phone.) Android will ask whether your browser may install apps: allow it.

   <img src="assets/guide/obtainium-release.png" alt="Obtainium's latest release on GitHub" width="240">

2. **Add Compendium.** Open Obtainium. Allow its notifications when it asks, so it can tell you about updates. Tap **Add**, paste this address into **App source URL**, then tap the **+** beside it:

   ```
   https://github.com/sadkinglabs/compendium-release
   ```

   <img src="assets/guide/obtainium-add.png" alt="Obtainium's app list with the Add button" width="240"> <img src="assets/guide/obtainium-url.png" alt="Obtainium's Add app page with the Compendium address" width="240">

3. **Install.** Tap **Install**. The first time, Android asks whether Obtainium may install apps: allow it.
4. **Open Compendium** and sign in with Google, Discord or email. You only do this once.

   <img src="assets/guide/sign-in.png" alt="Compendium's sign-in screen" width="240">

## Manual install

1. Open the [latest release](https://github.com/sadkinglabs/compendium-release/releases/latest) on your phone.
2. Download the `.apk` file and open it.
3. Allow your browser to install apps when Android asks.

You will need to come back here for each update.

## Updates, and where you hear about them

- **In Obtainium.** It checks for new releases in the background and sends a notification when one is out. Tap it, then tap **Update**. You can change how often it checks in Obtainium's settings.
- **In the app.** When a newer build has been published, Compendium shows a notice with a link to its release page.
- **On Discord.** Each release is announced on the Compendium Discord, with its notes. [Join the Discord](https://discord.gg/PBBsJvmBxA).
- **On GitHub.** Tap **Watch** at the top of this page, choose **Custom**, and tick **Releases** to get an email for each one.

Every update installs over the one you have. Your data stays where it is, and it is also on your account. Never uninstall the app to update it.

## Checking a download

Every release is signed with the same key. Its SHA-256 fingerprint is:

```
C6:4B:BE:E4:22:DA:9F:C4:7A:CC:85:3E:3F:3E:B2:6B:9C:86:6F:EF:F2:C0:12:ED:98:99:8C:5E:9A:A3:8B:A3
```

Each release also carries a `.sha256` file beside the APK, so you can compare the download with it. Android refuses an update signed with a different key, so an APK from anywhere else will not install over this one.

## Privacy

- Your collection, decks and matches live on your phone and on your Compendium account.
- Diagnostics are off until you say yes. The app asks once, and you can change your answer in Settings.
- The Privacy page is linked from the sign-in screen and from Settings.

## Reporting a problem

In the app, tap your picture at the top right, then **Settings** and **Report a problem**. It copies your app version and opens the [Compendium Discord](https://discord.gg/PBBsJvmBxA): paste it into your message, then say what you were doing, what you expected and what happened.

## Credits

Card data and art are powered by the [Kairos Archive](https://kairosarchive.net).

Compendium is an unofficial, fan-made companion app. It is not affiliated with, endorsed by, or sponsored by the makers of Sorcery: Contested Realm. The card data, rules text and card art are the property of their respective owners.
