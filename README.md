# PARCP (PARallel CoPy)
Software for transferring files between Atari, Apple, PC and other computers over parallel (printer) ports, and USB (with [PARCP-USB interface](https://joy.sophics.cz/parcp/parcp-usb.html)).

https://joy.sophics.cz/parcp/

## PARCP-USB on Linux
To use the PARCP-USB adapter without root privileges install the [udev rule](doc/60-parcp-usb.rules) (it is also in the Linux archive):
```
sudo cp 60-parcp-usb.rules /etc/udev/rules.d/
sudo udevadm control --reload
sudo udevadm trigger
```
