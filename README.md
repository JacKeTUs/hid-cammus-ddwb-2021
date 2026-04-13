# hid-cammus-ddwb-2021
Flip gamepad byte in the descriptor to joystick

## Installation

### DKMS
DKMS will install module into system, and will update it every time you update your kernel. Module will persist after reboots. It's the preferrable way to install it on the most distros.

1. Install `dkms` package from your distro package manager
2. Clone repository to `/usr/src/hid-cammus-ddwb-2021`
3. Install the module:
`sudo dkms install /usr/src/hid-cammus-ddwb-2021`
4. Update initramfs:
`sudo update-initramfs -u`
5. Reboot

To remove module:
`sudo dkms remove hid-cammus-ddwb-2021/<version> --all`
