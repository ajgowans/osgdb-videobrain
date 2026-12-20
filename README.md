# Obscure Systems Games DB for MiSTer - Umtech VideoBrain

Collection of Umtech VideoBrain software for the [MiSTer core](https://github.com/MiSTer-devel/VideoBrain_MiSTer). Source: VideoBrain-1G1R-v5.0.zip.

Contains the complete 18 known retail/prototype cartridge dumps in preferred VBC format plus homebrew, patches, tests, keyboard-entry programs and usable tape images. VBC cartridges retain embedded mapper metadata and are byte-identical to the corresponding source BIN payloads. The incomplete Financier dump, duplicate raw BINs, BIOS files, music source files, documentation and blank recording/printer images are retained in the original source ZIP.

### How to install

Add the following entry to `downloader.ini` on the root of your MiSTer SD card and run MiSTer Downloader or Update All.

```ini
[ajgowans/osgdb-videobrain]
db_url = https://raw.githubusercontent.com/ajgowans/osgdb-videobrain/db/db.json.zip
```
