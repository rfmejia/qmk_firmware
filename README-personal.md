# Personal notes

## Inland mk47

**Building and flashing**

```bash
# To build the keyboard/keymap firmware
util/docker_build.sh inland/mk47:default

# To flash
util/docker_build.sh inland/mk47:default:flash
```

## Ferris Sweep

**Building and flashing**

```bash
# To build the keyboard/keymap firmware
util/docker_build.sh ferris/sweep:default

# To flash
util/docker_build.sh ferris/sweep:default:dfu-split-left
util/docker_build.sh ferris/sweep:default:dfu-split-right
```

## Troubleshooting

- "Cannot open DFU device xxxx:yyyy found on devnum zz (LIBUSB_ERROR_ACCESS)"

Create the file `/etc/udev/rules.d/70-ttyusb.rules` and replug the USB in bootloader mode:

```
SUBSYSTEM=="usb", ATTRS{idVendor}=="28e9", ATTRS{idProduct}=="0189", MODE="0666"
SUBSYSTEM=="usb_device", ATTRS{idVendor}=="28e9", ATTRS{idProduct}=="0189", MODE="0666"
```
