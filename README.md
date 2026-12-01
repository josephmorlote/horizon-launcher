![Horizon](logo.png)

# Horizon

**A calm, design-led home screen for Amazon Fire TV.**

Horizon replaces the busy, ad-filled Fire TV home with something that feels like a living room, not a shop window. A slow light drifting in each app's colours. A magazine cover for every app. A quiet page of words. Type set with care, motion that takes its time, and nothing trying to sell you anything.

It arrives fully set up and ready to use, and every detail can be changed: colours, type, glass, light, motion, even how Settings itself opens.

> **Install from the Fire TV with Downloader code `9379510`.**

![Ambient](screenshots/ambient.png)

| | |
|---|---|
| ![Ambient in Ember](screenshots/ambient-ember.png) | ![Hearth in the evening](screenshots/hearth.png) |
| **Ambient** with the Ember colour vibe | **Hearth** in its evening mode |
| ![Star](screenshots/star.png) | ![Ambient, Purest Dark](screenshots/ambient-dark.png) |
| **Star**, after Polestar | **Ambient** in Purest Dark |

---

## The themes

Each theme is its own world, with its own colours, type and options. **Saved Looks** keep a setup so you can switch back to it any time.

**Light and calm**
- **Ambient** (the default): a slow, living light in each app's colours, with one name set large. Glass or gradient titles, film grain, Color Vibes, and Purest Light or Purest Dark when you want no colour at all.
- **Hearth**: Ambient made cozy. Linen, sage, candlelight and fireside palettes, a warm serif, and evening versions designed for a dark room.
- **Star**: calm and exact, after Polestar. One monochrome page, fine hairlines, a light sans and a numbered index.

**Photographs and print**
- **Editorial**: every app a magazine cover, with your photos and a library of cover styles.
- **Passive**: a quiet page of words over a carousel of photographs.
- **Folio**: a numbered index on warm paper beside a mounted print.
- **Profile**: a row of arched windows holding your photographs.
- **Window**: each app a print set into the screen.
- **Classic**: a full-screen photo with a dock of apps.

**Colour and type**
- **Scroll**: a list of names beside slowly turning gradient art.
- **Swatch** and **Tile**: your apps as paint swatches or palette cards, solid or each with its own moving light.
- **Tabs**: bright stacked tabs with big, bold names.
- **Onyx**: pure black and hairlines.
- **Syntax**: your apps as a file in a code editor (Tokyo Night, Dracula, Nord, Catppuccin…).
- **Dots**: a dot-matrix screen where light follows you.
- **Halloween**: one looping video as a party backdrop.

## What makes it feel good

- **Living light.** Ambient and Hearth draw a soft, drifting light behind everything, tuned to run smoothly on a Fire TV Stick.
- **Titles with motion.** Typewriter, Split, Cascade, Ink and more. Each new slide types or builds its name in, header first, from the side the text is set against.
- **Now Playing.** When Spotify plays, the home screen changes to the song with the same motion as the titles. The greeting gives way to the song, and the artist and cover follow. Long titles shrink to fit.
- **Glass and gradient type.** Frosted, Clear, Smoked, Tinted and Prism glass, with a Show-Through level, and the small text can match.
- **Dark Mode per theme**, designed rather than dimmed. **Night Mode** dims everything for a dark room.
- **A daily word or quote** that swaps with the date.
- **Wake animations** when the TV comes on, in a choice of styles.
- **Settings that are easy to get around.** Grouped folders like a phone's settings, opening where you left them, with the TV's Wi-Fi, memory, heat and storage always in view.

Works on Fire TV devices running **Fire OS** (Fire TV Stick 4K / 4K Max, Lite, Cube and similar). It does **not** work on Vega OS devices (some 2025 models such as the Fire TV Stick 4K Select).

---

## Install (about 2 minutes, no computer needed)

1. On the Fire TV, open the **Appstore**, search for **Downloader** (by AFTVnews) and install it.
2. Go to **Settings → My Fire TV → About** and press Select on the device name 7 times to turn on Developer Options.
3. In **Settings → My Fire TV → Developer Options → Install unknown apps**, turn **Downloader** on.
4. Open Downloader and enter the code **9379510**, or this address, which does the same thing:

   ```
   https://github.com/josephmorlote/horizon-launcher/releases/latest/download/Horizon.apk
   ```

5. Choose **Install**, then **Open**.

Horizon opens in **Ambient**, fully set up. Press **Left** on the home screen to open Settings.

## Make Horizon your home screen (one click, no computer)

This makes the **Home button** open Horizon, makes the Fire TV **start on Horizon** whenever it's switched on, and turns on **Now Playing**, all from the TV:

1. Turn on **Settings → My Fire TV → Developer Options → ADB Debugging**.
2. In Horizon, open **Settings → Home Button → Home Button Setup → Set Up Home Button**.
3. A box **"Allow USB debugging?"** appears: tick **Always allow** and choose **Allow**.
4. It shows each step and finishes with **Done**. Press Home to try it. You can turn ADB Debugging off again afterwards.

If the "Allow" box never appeared or you chose Cancel, turn ADB Debugging off and on, then choose Set Up Home Button again. The **Check** rows on that page show at a glance whether everything is working.

## Updating

Horizon checks for a new version every time the Fire TV restarts, and offers it the next time you open Settings. You can also check any time in **Settings → System → Check for Updates**, or use the Downloader code again: it always gets the newest version.

Your themes, Saved Looks, favourites and photos stay as they are. Once in a while a version updates the default look; its release notes say so.

## Getting around

- **Left** on the home screen opens **Settings**. **Back** goes up a level; **Left and Right** change a value.
- Hold **Select** (or press **Menu**) on any app for its options: change photo or colour, favourite, rearrange, hide, app info, uninstall.
- **Settings → Look** holds everything about the theme you're on: its light, title, colours and Now Playing.
- **Add Photos from Phone** (Settings → Look) shows a QR code: scan it on a phone on the same Wi-Fi to send your own pictures.

## Optional extras

### Remote buttons

**Settings → Remote Buttons** lets the remote's app buttons open apps you choose, and teaches Horizon other buttons (Menu, Rewind, Fast Forward, the gear and more) to open Settings, go Home, cast or open any app.

The app buttons and the gear are handled by Fire OS itself, so Horizon needs permission to see those presses. Home Button Setup grants it; or, from a computer:

```
adb shell pm grant com.horizon.launcher android.permission.READ_LOGS
```

Then restart the Fire TV.

### Cast from a computer (any browser, nothing to install)

1. On the TV, open Horizon's **AirPlay** tile and choose **Cast from Computer**. It shows a 6-digit code.
2. On a computer on the same Wi-Fi, open **https://josephmorlote.github.io/horizon-launcher/cast** and type the code.
3. Choose **Share screen**. Press **Select** on the remote to switch between the whole picture and filling the TV.

Sound comes along from Chrome and Edge (tick "Share system audio"). The picture goes directly over your home network.

### Tune up the Fire TV

**Settings → System → Device Tune-Up** shows which of Amazon's background services are running, frees memory, and can block Fire OS updates by DNS. On newer Fire OS versions some of this needs a Windows PC once:

1. Turn on **Developer Options → ADB Debugging** on the TV. Device Tune-Up shows the TV's address.
2. Download **Tune Up Fire TV.cmd** and **tune-up-firetv.ps1** from this page into one folder.
3. Double-click **Tune Up Fire TV.cmd**, type the TV's address and answer the questions.
4. On the TV, choose **Allow** when it asks about USB debugging.

Nothing is uninstalled: run it again and choose "put everything back" to restore it all.

### Set up the Home button with a computer instead

Fire OS doesn't let apps replace the Amazon home screen directly, so Horizon uses a small helper (an accessibility service) that brings Horizon forward whenever the Amazon home appears. With [Android platform-tools](https://developer.android.com/tools/releases/platform-tools), and the TV's address in place of `192.168.1.50`:

```
adb connect 192.168.1.50:5555
adb shell pm grant com.horizon.launcher android.permission.WRITE_SECURE_SETTINGS
adb shell settings put secure enabled_accessibility_services com.horizon.launcher/com.horizon.launcher.override.HomeOverrideService
adb shell settings put secure accessibility_enabled 1
adb shell cmd notification allow_listener com.horizon.launcher/com.horizon.launcher.media.NowPlayingListener
```

The last line turns on Now Playing. It lets Horizon see the current song and whether it's playing; it doesn't read your notifications.

## Privacy

Horizon only goes online to check GitHub for updates (and, if you use it, Cast from Computer). It shows no ads and collects nothing.

## Credits & licences

- Classic's built-in wallpaper photos are from Wikimedia Commons (CC BY-SA / CC0 / Free Art License); each photographer is credited on screen and in **Settings → About**.
- Fonts: Instrument Serif by Rodrigo Fuenzalida & Jordan Egstad, and the other typefaces listed in Settings → About, under the SIL Open Font License 1.1.
- Horizon isn't affiliated with Amazon, Apple, Polestar or any app shown on it.
