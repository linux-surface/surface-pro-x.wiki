## Setup

Single-touch is supported out-of-the-box.
For multi-touch, you will have to install [IPTSd](https://github.com/linux-surface/iptsd).
For Arch Linux, refer to the instructions below.
For other distributions, see the README.md file of IPTSd.

Experimental support for pen/stylus can be found in the `dft` branch.
You might need to set `IPTS_DFT_BUTTON_MIN_MAG = 4000` in `src/daemon/dft.cpp` if you experience any issues with spurious button presses being detected.

### Arch Linux

On Arch Linux, you can build and install `IPTSd` as package via
```
git clone https://github.com/linux-surface/iptsd
cd iptsd
makepkg -fsi
```