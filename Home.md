
# Known Working Configurations

If you have been successful in updating a device that's not on the list, it please take a few seconds to update the list below so others know what does and does not work.

| Device | Working Sonoff Firmware Version | Reported By |
|---------|-----------------------|---------------|
|Sonoff Basic | v1.5.2, v1.5.5  (v1.6.0 does *not* work [#70](https://github.com/mirko/SonOTA/issues/70) [#58](https://github.com/mirko/SonOTA/issues/58))| sillyfrog |
|Sonoff Dual | v1.1.0 | sillyfrog |
|Sonoff Dual R2 | v2.0.1 | arendst |
|Sonoff S20 | v1.5.5 (v1.5.2 did *not* work) | simonszu |
|Sonoff TH / TH16 | v2.0.4 (v2.0.1 requires running with `sudo` and `--legacy` option) | sillyfrog |
|Sonoff Touch | v1.6.2 | krokce |
|Sonoff 4CH / 4CH Pro | v2.0.1 (v2.0.0 did *not* work) | krokce, iMarkus (wiktorschmidt) |
|Sonoff B1 & BN-SZ01 | v2.0.2 requires DNS spoofing and `--legacy` with `--no-prov`, see [#20](https://github.com/mirko/SonOTA/issues/20) |  rajil  |
|Sonoff POW | v2.0.4 (v2.0.2 requires --legacy & --slowstream) | echox,  Xeroxxx |
|Sonoff 1 Channel Inching | v1.6.1 |  boraygowda |
|Sonoff Slampher | v1.6.2 DNS spoof (dnsmasq MAC OSX)+ Pair with eWelink app and --legacy --no-prov --serving-host 192.168.X.X |  kconfesor |

If you didn't connect using the EWeLink app (which you don't need to do most of the time), the version will be shown as `romVersion` in amongst the output printed to screen after a successful run.

# Getting the ITEAD-###### SSID

On various devices it appears that a 2nd 7 second button press is required sometimes to put the Sonoff into Configuration mode so it will broadcast the ITEAD-###### SSID. If after pressing the button for 7 seconds you have a pattern such as blink-blink-blink-**pause**-blink-blink-blink-**pause**, press the button again for another 7 seconds until you have a steady blink-blink-blink...
