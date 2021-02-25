ToDos:
* Check sense of `MODE="0660"` in [96-cryptosd.rules](https://github.com/Olf0/crypto-sdcard/blob/master/udev/rules.d/96-cryptosd.rules):
  1. Apparently superfluous in the "unlocking" rules.
  1. Can it be user mounted per `udisksctl mount`, when not setting it (or using `MODE="0666"`) in the "mounting rules" and a "non-`system`" POLKIT rule?
* Check sense of `GROUP="disk"` in [96-cryptosd.rules](https://github.com/Olf0/crypto-sdcard/blob/master/udev/rules.d/96-cryptosd.rules):<br />
  Apparently superfluous?!?