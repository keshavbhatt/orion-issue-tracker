# Orion has moved

This repository is archived. Orion's new home is **[keshavbhatt/orion-packaging](https://github.com/keshavbhatt/orion-packaging)**:

- [Report a problem or ask for a feature](https://github.com/keshavbhatt/orion-packaging/issues)
- [Download the latest release](https://github.com/keshavbhatt/orion-packaging/releases/latest)
- [Read the guide](https://github.com/keshavbhatt/orion-packaging/blob/main/GUIDE.md)

Orion streams and downloads torrents on Linux. Version 5 is new from the ground up.

## Install or update

**Snap**

```sh
sudo snap refresh orion-desktop    # update
sudo snap install orion-desktop    # first install
```

**Flatpak** (new versions arrive on Flathub a little later than in the Snap Store)

```sh
flatpak update com.ktechpit.orion             # update
flatpak install flathub com.ktechpit.orion    # first install
```

**AppImage**: download the file from the [latest release](https://github.com/keshavbhatt/orion-packaging/releases/latest), then:

```sh
chmod +x orion-*-x86_64.AppImage
./orion-*-x86_64.AppImage
```

The AppImage does not update itself: download the new file when a release appears.
