# ISO to GOD for Android

Convert Xbox 360 and original Xbox ISOs to Games on Demand (GOD) on your phone, then send them to your console over your home network with Aurora's FTP server.

**Android 5.0 or later · arm64 devices**

## Features

### Convert
- Converts `.iso` files, including ISOs inside `.zip`, `.rar` and `.7z` archives (password-protected archives too)
- Shows game names and Title IDs while you browse for ISOs, with **Select all**
- Queues several games, with reordering, progress and time estimates
- Groups multi-disc games and reports missing discs
- Sends install discs' content packages
- **Save phone space:** sends the game part by part, so no GOD copy stays on the phone
- Sends games you've already converted, straight from the phone, SD card or USB drive

### Console
- Browse folders on the Xbox, with game names, Title IDs and search
- View the games on the Xbox, with sizes, discs and updates, and delete them
- Send DLC, Arcade games and title updates (unzipped packages) to the right folder
- Marks games on your phone that are already on the Xbox

## Requirements
- An Android phone or tablet (arm64)
- An Xbox 360 that can run Aurora, with its FTP server enabled
- The phone and console on the same local network

## Getting started
1. Install the APK and allow storage access.
2. Start Aurora on your Xbox.
3. In **Settings**, tap **Find my Xbox** (or type its IP address), check the user and password, then **Test connection**.
4. In **Console**, open the folder your games go in and tap **Use this folder**. The default is `/Hdd1/Content/0000000000000000`. For any other folder, add it to Aurora's scan paths.
5. In **Convert**, tap **Add games**, then **Convert**.
6. Run a content scan in Aurora.

## Good to know
- FTP is not encrypted. The app only connects to addresses on your local network.
- Deleting games from the Xbox cannot be undone.
- Saved games and profiles are not supported.
- **Share log** can include file names and console addresses. Check it before posting it in an issue.

## Building from source
On Ubuntu or Debian, with JDK 11 or later:

```sh
sudo apt-get install aapt apksigner zipalign dalvik-exchange android-sdk-platform-23
sh build.sh
```

The result is `IsoToGod.apk`.

### Signing key
If there is no `release.keystore` next to `build.sh`, the script creates one. Keep it private and backed up: an update must be signed with the same key to install over an existing copy. **Never commit it.** Add this to `.gitignore`:

```
release.keystore
build/
*.apk
```

## Third-party components
- Conversion logic ported from [iso2god-rs](https://github.com/iliazeus/iso2god-rs) (MIT, see `LICENSE-iso2god-rs`). The title list comes from the same project.
- `lib/arm64-v8a/lib7z.so` is [7-Zip](https://www.7-zip.org) 26.06 (LGPL). Its RAR code is under the unRAR restriction: it may not be used to recreate the RAR compression algorithm.
  - Built from [ip7z/7zip](https://github.com/ip7z/7zip), tag `26.06`, with only the 7z, Zip and Rar handlers (the other `*_OBJS` lists in `Format7zF/Arc_gcc.mak` emptied), using `zig cc -target aarch64-linux-musl`, static, `-D_GNU_SOURCE -DZ7_AFFINITY_DISABLE`.

## Disclaimer
This project is not affiliated with or endorsed by Microsoft. Xbox and Xbox 360 are trademarks of Microsoft. Use it only with games you own, and follow the laws where you live.
Built with the help of AI. Back up anything on your console that you can't afford to lose.
