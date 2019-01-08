[PyEnet](https://github.com/aresch/pyenet) is the python wrapper for the Enet library.
Unknown-Horizons requires this in order to play multiplayer.
For singleplayer this is not required.

**Warning**: Do not use the pyenet package from pip. It is incompatible.

## Packages

Several linux package managers have a python-enet package:

- Debian and Ubuntu users can use `sudo apt-get install python3-enet`
- Arch Linux users can install [python-pyenet-git](https://aur.archlinux.org/packages/python-pyenet-git/) from the AUR

## Manual Installation

See also the README in [github.com/aresch/pyenet](https://github.com/aresch/pyenet) for instructions.

- Clone or download the pyenet source from [github.com/aresch/pyenet](https://github.com/aresch/pyenet).
- Download the latest version of the Enet source from [enet.bespin.org/Downloads.html](http://enet.bespin.org/Downloads.html)
- Copy the Enet source folder into the pyenet source folder and rename it to `enet`.
- Run `python3 setup.py build`
- Run `sudo python3 setup.py install` or `python3 setup.py install --user`