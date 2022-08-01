## Setup

Single-touch is supported out-of-the-box.
For multi-touch and pen support, you will have to install [IPTSd](https://github.com/linux-surface/iptsd).
For Arch Linux, refer to the instructions below.
For other distributions, see the README.md file of IPTSd.

For the pen, you might need to set `dft_button_min_mag = 4000` in `src/daemon/config.hpp` if you experience any issues with spurious button presses being detected.

### Arch Linux

On Arch Linux, you can build and install `IPTSd` as package via
```
git clone https://github.com/linux-surface/iptsd
cd iptsd
makepkg -fsi
```