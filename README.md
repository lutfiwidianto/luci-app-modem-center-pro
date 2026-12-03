# Modem Center Pro untuk OpenWrt (`aarch64_generic`)

Paket LuCI untuk manajemen modem seluler lengkap di OpenWrt (Detail Modem, Diagnostics, Tower Hunter, Watchdog, APN & MTU, GPS Tracker, AT Commands, SMS/USSD, IMEI Manager).

## Cara Install Langsung dari Terminal OpenWrt (1 Baris)

```sh
wget -qO /tmp/modem-pro.ipk "https://github.com/lutfiwidianto/luci-app-modem-center-pro/raw/main/luci-app-modem-center-pro_1.0.0_aarch64_generic.ipk" && opkg install --force-reinstall --force-overwrite /tmp/modem-pro.ipk && rm -f /tmp/modem-pro.ipk
```
