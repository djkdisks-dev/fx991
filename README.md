# fx991 calculator firmware

Firmware releases for the ESP32-S3 conversion of a Casio fx-991ES PLUS C.

Each release has two files:

- `firmware.bin`: the compiled firmware
- `version.json`: version number, download link, size and MD5 checksum

The calculator's update menu (MODE, 3) reads
`https://github.com/djkdisks-dev/fx991/releases/latest/download/version.json`.
If the version there is newer than the installed one, it offers to install it.

Nothing private is stored in the firmware: the Wi-Fi password, API key and course settings live only in the calculator's own flash.
