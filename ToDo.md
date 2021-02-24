ToDos:
* Revert commit #2bf46d9<br />
Revert [commit \#2bf46d9](https://github.com/Olf0/crypto-sdcard/commit/2bf46d9d620bab2d7eb8d8b973c6450d90a3f057), because `OPTIONS+="string_escape=none"` should only affect "*strings used for device naming*" [per **udev** documentation](https://www.freedesktop.org/software/systemd/man/udev.html#OPTIONS), e.g. strings used for setting `NAME` and `SYMLINK`.<br />
Rationale:
  1. The strings *crypto-sdcard* generates and uses in [96-cryptosd.rules](https://github.com/Olf0/crypto-sdcard/blob/master/udev/rules.d/96-cryptosd.rules) for device naming should always be free of escape sequences and other "potentially dangerous" characters.  If some flaw causes this not to be true anymore (e.g., see issue #115), it is good, that *udev* might filter device strings (although this mechanism makes debugging such flaws harder).
  1. It did not alleviate the breakage SFOS 4.0.1. brought (issue #115).
* Check sense of `MODE="0660"` in [96-cryptosd.rules](https://github.com/Olf0/crypto-sdcard/blob/master/udev/rules.d/96-cryptosd.rules):
  1. Apparently superfluous in the "unlocking" rules.
  1. Can it be user mounted per `udisksctl mount`, when not setting it (or using `MODE="0666"`) in the "mounting rules" and a "non-`system`" POLKIT rule?
* Check sense of `GROUP="disk"` in [96-cryptosd.rules](https://github.com/Olf0/crypto-sdcard/blob/master/udev/rules.d/96-cryptosd.rules):<br />
  Apparently superfluous?!?