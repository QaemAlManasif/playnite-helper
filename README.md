# Playnite Helper

The small Windows helper for the **Playnite Library** widget (iCUE on the CORSAIR XENEON EDGE, and Spacedash). It reads your Playnite library and launches games from the widget. It can add a small extension to Playnite so the widget sees changes straight away.

It replaces the Playnite module of **Qaem Hub**, which is discontinued. It answers at the same address, `ws://127.0.0.1:57100/m/playnite`, so the widget you already have keeps working: there's nothing to update in iCUE.

## Install

1. **If Qaem Hub is installed, uninstall it first:** Settings > Apps > Installed apps > Qaem Hub > Uninstall. The same goes for a "… Module" app from qaemdev.com. The installer refuses to run while either is installed, because they hold the same port.
2. Download **[the latest Playnite Helper installer (.msi)](https://github.com/QaemAlManasif/playnite-helper/releases/latest)** from Releases.
3. Open the downloaded file. It installs for your Windows account only: no administrator rights and no restart.

Windows may say "Windows protected your PC", because the installer isn't code-signed yet. Choose **More info > Run anyway**. Each release lists the file's SHA-256, so you can check you got the file published here.

## What it does on your PC

- Installs into `%LOCALAPPDATA%\QaemDev\Playnite Helper`.
- Runs in the background and starts with Windows. It has no window and no tray icon: open **Playnite Helper** from the Start menu to see whether it's running, or quit it.
- Listens only on this PC, on `127.0.0.1:57100`, which it shares with the other QaemDev helpers. Only widgets running in iCUE or Spacedash may connect; web pages can't. Nothing is reachable from the network.
- Keeps its data in `%LOCALAPPDATA%\QaemHub\data\playnite`, the folder Qaem Hub used, so your settings carry over.
- Downloads nothing and updates nothing by itself. New versions are published here as releases.

## Uninstall

Settings > Apps > Installed apps > **Playnite Helper** > Uninstall. Its data and log stay in `%LOCALAPPDATA%\QaemHub\data\playnite`; delete that folder to remove them as well.

## Support

- **Setup guide:** [qaemdev.com/guides/playnite-library-setup](https://qaemdev.com/guides/playnite-library-setup)
- **Product page:** [qaemdev.com/products/playnite-library](https://qaemdev.com/products/playnite-library)
- **Help:** [qaemdev.com/support](https://qaemdev.com/support)

A copy of the setup guide is also in [SETUP.md](SETUP.md).
