ToDos:
* Auto-detect devices capable of discards (i.e., the "trim" operation) per udev rule, then call a unlocking unit with / without `allow-discards`
* Allow users to eject media, if the device (e.g., an optical drive attached via USB) is capable of that (or just always).<br />
  The same goes for powering off media and external usb devices.

Starting points for that: 
* `cat /sys/block/sda/removable`
* `cat /sys/block/sda/queue/rotational`
* `cat /sys/block/sda/device/power/control`
* `cat /sys/block/sda/queue/discard_granularity`