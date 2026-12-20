# How to use pif-updater

## Normal update
```shell
su
pif-updater
```

On boot (or when run manually) this fetches:
- Pixel 6a `bluejay` canary build fields from
  `Vagelis1608/get_the_canary_miner` (`devices/bluejay.pif.prop`)
- keybox from `http://evoker.qzz.io/key`

It validates both and atomically writes:
- `/data/local/oemports10t/pif.json`
- `/data/local/oemports10t/keybox.xml`

Previous files are kept as `.bak`, with mode `0644 root:root` so app processes can
read them under the framework's file mode.

## Insert own pif.json and/or keybox.xml
```shell
su
pif-updater -k $PATH_TO_KEYBOX
pif-updater -p $PATH_TO_PIF
# or both simultaneously
pif-updater -p $PATH_TO_PIF -k $PATH_TO_KEYBOX
```
example:
```shell
su
pif-updater -k /sdcard/Downloads/keybox.xml
pif-updater -p /sdcard/Downloads/pif.json
# or both simultaneously
pif-updater -p /sdcard/Downloads/pif.json -k /sdcard/Downloads/keybox.xml
```

## pif.json format
```json
{
  "MANUFACTURER": "Google",
  "BRAND": "google",
  "DEVICE": "bluejay",
  "PRODUCT": "bluejay_beta",
  "MODEL": "Pixel 6a",
  "FINGERPRINT": "google/bluejay_beta/bluejay:CANARY/ZP11.261120.006/17159518:user/release-keys",
  "SECURITY_PATCH": "2026-12-05",
  "FIRST_API_LEVEL": "32"
}
```
