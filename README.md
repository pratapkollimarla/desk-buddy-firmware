# ENCLSR WORKS Desk Buddy firmware

Official firmware releases for supported ENCLSR WORKS Desk Buddy devices.

## Installing an update

On Desk Buddy, open **Settings → Software updates**, then choose **Install** when an update is available. Alternatively, open **Device → Software updates** on the local dashboard.

Keep USB power connected through restart and for one further minute. Updates require an internet connection. Your Wi-Fi details, device name and personal settings stay on your device.

A device without update-enabled firmware needs its initial installation by USB. Firmware packages here are app-only updates for the LCDWIKI ES3C28P ESP32-S3 board with 16 MB flash, OPI PSRAM and the ENCLSR WORKS voice-model/partition layout. Do not install them on other hardware.

## Release files

- `firmware.bin`: application image.
- `release.json`: signed version, compatibility and image checksum information.
- `publisher-public.pem`: public signature-verification key.

These release files contain no saved customer Wi-Fi credentials. Publisher private keys and device backups are never uploaded to this repository.

ENCLSR WORKS · Designed by Prathap
