# Setup memo

## Windows side

1. Install WSL2 and an Ubuntu distribution.
2. Install usbipd-win.
3. Connect the KL-E11 and locate its BUSID with `usbipd list`.
4. Share/attach that USB device to WSL according to the current usbipd-win/WSL documentation.

The tested KL-E11 appeared as VID:PID `07cf:4001`. Verify your own hardware rather than assuming the ID.

## Ubuntu side

```bash
sudo apt update
sudo apt install build-essential git libusb-dev imagemagick fontconfig fonts-noto-cjk usbutils

git clone https://github.com/ec1oud/pegg.git ~/pegg
cd ~/pegg/pegg
make
```

Apply the optional WSL2 no-reset patch from this repository, rebuild, and install pegg.

Confirm communication:

```bash
sudo pegg -t
```

If non-root access is desired, configure an appropriate udev rule for the actual USB VID/PID and permissions used by your system.
