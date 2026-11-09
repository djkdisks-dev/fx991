# fx991 calculator firmware

Firmware releases for the ESP32-S3 conversion of a Casio fx-991ES PLUS C.

- `version.json`: the latest version number, its download link, size and MD5 checksum
- `firmware/fx991-v<version>.bin`: the compiled firmware for each release

The calculator's update menu (MODE, 3) reads
`https://raw.githubusercontent.com/djkdisks-dev/fx991/main/version.json`.
If the version there is newer than the installed one, it offers to install it. GitHub can take a few
minutes to show a new version.json after a push.

Nothing private is stored in the firmware: the Wi-Fi password, API key and course settings live only in the calculator's own flash.
