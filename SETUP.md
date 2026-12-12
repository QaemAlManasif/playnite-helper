# Set up Playnite Library with the Playnite Helper

> The latest version of this guide is at **[qaemdev.com/guides/playnite-library-setup](https://qaemdev.com/guides/playnite-library-setup)**.

Playnite Library puts your Playnite library on the XENEON EDGE: every game with its cover, how long you've played it and when you last did, from Steam, Epic, GOG, emulators and everything else you keep in Playnite. Tap a game to play it through Playnite. The widget reads your library through the Playnite Helper, a free app for your PC, and nothing leaves your PC.

Widgets you imported before the helpers came out may still say **Qaem Hub** in their messages; they mean this helper.

## Before you start

> **What you need**
>
> - **A CORSAIR XENEON EDGE with iCUE 5.45 or newer, on Windows.**
> - **The Playnite Helper**, QaemDev's free helper app. Step 1 installs it.
> - **Playnite 10**, installed or portable, with your games added. It's free from [playnite.link](https://playnite.link/).

## Step 1: Install the Playnite Helper

1. **If Qaem Hub is installed, uninstall it first:** Settings > Apps > Installed apps > Qaem Hub > Uninstall. Do the same for a "… Module" app from qaemdev.com. The installer refuses to run while either is installed.
2. Download the latest **Playnite Helper** installer (`.msi`) from [Releases](https://github.com/QaemAlManasif/playnite-helper/releases/latest).
3. Open the downloaded file. It installs for your Windows account only: no administrator rights and no restart.

> **Expect a SmartScreen warning**
>
> The installer isn't code-signed yet, so Windows may say **Windows protected your PC**. Choose **More info**, then **Run anyway**. Each release lists the file's SHA-256, so you can check you got the file published there.

The helper reads your Playnite library and starts games through Playnite. It never changes your library. It starts with Windows and runs in the background, with no window and no tray icon: open **Playnite Helper** from the Start menu to see whether it's running, or quit it.

If you used Playnite Library before, your settings carry over: they live in `%LOCALAPPDATA%\QaemHub\data\playnite`, and the helper uses the same folder.

## Step 2: Get and import the widget

1. Get the `.icuewidget` file from the Elgato Marketplace. If you bought it on qaemdev.com, download it from [Account → Downloads](https://qaemdev.com/account/downloads). The [Playnite Library page](https://qaemdev.com/products/playnite-library) links to both.
2. Double-click the file. iCUE picks it up and imports it.
3. If nothing happens, open iCUE, go to the **Widgets** panel, use the **+** button and choose the file.

## Step 3: Place it and pick its Widget type

Open your EDGE's layout in iCUE and drag **Playnite Library** onto it.

In the widget's settings beside the layout, choose a **Widget type**:

| Widget type | What it shows |
| --- | --- |
| Library | Your games, with source chips, sort and filter, as a spotlight, a showcase, a shelf of covers or a list. **Auto** picks by the tile's shape. |
| Recently played | The last games you played as wide cards, the running one first. |
| Favorites | The games you starred in Playnite, or one of your Playnite categories. |
| Now playing | The game you're playing, with its session time and total playtime. With nothing running, **Continue** with the last one. |

Add the widget more than once to give each copy its own job.

## Step 4: Connect to your library

There's no sign-in. Once the Playnite Helper is running, the widget finds Playnite and reads your library. The first read shows **Reading your Playnite library…** for a moment.

**While Playnite is closed**, the widget reads the library from Playnite's own files.

**While Playnite is open**, Playnite keeps its library to itself. A small read-only extension, **Playnite Library Bridge**, shares it so the widget stays up to date. Add it in one tap:

1. Open Playnite.
2. On the widget, tap **Install extension**. The helper adds it to Playnite.
3. When the widget says **Restart Playnite to finish**, tap **Restart Playnite**.

From then on the widget follows your library live while Playnite runs: new games, playtime and what's running.

> **The extension is optional**
>
> Without it, the widget still shows your library as Playnite left it when it last closed. If your library is already showing, a pill offers **Install the Playnite extension for live updates** instead of a full screen. You can also install it from the widget's settings.

## Step 5: Let iCUE reach the helper

The Playnite Helper holds no passwords or keys, so it lets the widget straight in: there's nothing to allow in the helper.

> **iCUE 5.51 and newer**
>
> If iCUE asks, allow the widget to reach `127.0.0.1` under **Settings → Widget Access** in iCUE. That's the Playnite Helper on your own PC.

## Play

- **Tap a game** to start it through Playnite, with your emulator profiles, scripts and playtime tracking as usual. Turn on **Ask before starting a game** if you'd rather confirm first.
- **Hold a game** (or tap its ⋯) for its details: Play, **Show in Playnite**, source and platform, playtime and launches, completion status, when it was added, genres, categories and tags.
- The widget never closes a game. Use **Show in Playnite**, or the game itself.

## Choose what it shows

In iCUE's widget settings, or the widget's own settings:

- **Source:** all sources, or one, such as Steam, Epic, GOG or games added to Playnite by hand and emulators. The widget's own settings list every source your library has.
- **Sort:** recently played, name, most played, most launched or recently added.
- **Games:** all games or favorites, and **Installed games only**.
- **Layout**, **Cover size**, **Names under covers** and **Playing banner**.
- **Text size**, and colours, or **Follow iCUE screen colours**.

## What it can access

The Playnite Helper reads your Playnite library: games, covers and backgrounds, playtime, sources, platforms, favorites, categories and tags. It never writes to your library, and the extension is read-only too. Games start through Playnite's own `playnite://` link, so Playnite does the launching.

Your library is read locally and nothing leaves your PC. The widget talks only to the helper on `127.0.0.1`.

## Good to know

- **Playnite owns your favorites, categories and hidden games.** Star or categorise games in Playnite and the widget follows. Hidden games stay hidden.
- **Covers and backgrounds** are the art you set in Playnite.
- **Read the library again** in the widget's settings reads everything afresh.

## Troubleshooting

### "Qaem Hub isn't running"

The Playnite Helper isn't running. Open **Playnite Helper** from the Start menu to start it. If it isn't installed, install it as in Step 1.

### "Turn on Playnite in Qaem Hub"

The widget can't find the Playnite Helper. Install it as in Step 1, or open it from the Start menu if it's installed but not running.

### "Update Qaem Hub"

Your Playnite Helper is older than the widget. Download the newest installer from [Releases](https://github.com/QaemAlManasif/playnite-helper/releases/latest) and run it.

### "Playnite isn't on this PC"

The helper couldn't find Playnite. Install it from [playnite.link](https://playnite.link/) and add your games. If you use a portable copy, start Playnite while the helper is running, so the helper can see where it is.

### "Add the Playnite extension"

Playnite is open, so its library is locked and there's no saved copy to show yet. Tap **Install extension**, then **Restart Playnite**. Or close Playnite, and the widget reads the library from its files.

### "Restart Playnite to finish"

The extension is installed, and Playnite loads it when it starts again. Tap **Restart Playnite**, or close and reopen Playnite yourself.

### "Your Playnite library is empty"

Add games in Playnite and they appear here. If you filtered to favorites, tap **Show all games**.

### A game doesn't start

The widget shows "Playnite didn't start …" when Playnite refuses. Start the game once from Playnite itself to see why, for example a missing install or emulator.
