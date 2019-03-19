## Distribution packages
[[Distribution Packages Status]]
Some distributions already have Unknown-Horizons in official or unofficial repositories. This includes:

* Arch Linux &mdash; Arch User Repository (AUR) has both a [`unknown-horizons`](https://aur.archlinux.org/packages/unknown-horizons) package and a [`unknown-horizons-git`](https://aur.archlinux.org/packages/unknown-horizons-git) package. 
* Gentoo Linux &mdash; the [`gamerlay`](https://gitweb.gentoo.org/proj/gamerlay.git/) overlay has a [`games-strategy/unknown-horizons`](https://gitweb.gentoo.org/proj/gamerlay.git/tree/games-strategy/unknown-horizons) package. 
* Ubuntu Linux &mdash; The universe repository has a [`unknown-horizons`](https://launchpad.net/ubuntu/+source/unknown-horizons) package.

## Install from source

Unknown Horizons depends on the Fife game engine, and the Fifechan gui library.
When installing unknown horizons from source you usually need to install these from source too.

### Installing fife and fifechan from source

Guide for installing fife and fifechan from source could be found here:

[Building Guide](https://fifengine.github.io/fifengine-docs/developer-manual/en/#_building_fifengine_on_linux)

#### Short Version:
For dependencies please look here:
[Dependencies](http://docs.fifengine.net/developer-manual/en/#_using_packaged_dependencies)

* Fifechan:

      git clone https://github.com/fifengine/fifechan.git
      cd fifechan
      mkdir _build
      cd _build
      cmake -DCMAKE_INSTALL_PREFIX:PATH=/usr ..
      make
      sudo make install

* Fifengine:

      git clone https://github.com/fifengine/fifengine.git
      cd fifengine
      mkdir _build 
      cd _build
      cmake -DCMAKE_INSTALL_PREFIX:PATH=/usr -DPYTHON_EXECUTABLE=/usr/bin/python3 ..
      make
      sudo make install

  If you get problems with cegui missing, you should add the `-Dcegui=OFF` flag to cmake.
  The cmake line would then be:

      cmake -Dcegui=OFF -DCMAKE_INSTALL_PREFIX:PATH=/usr -DPYTHON_EXECUTABLE=/usr/bin/python3 ..

### Installing pyenet

See [[Installing-PyEnet]]. Only necessary for multiplayer.

### Installing Unknown-Horizons from source

* First step get git version:

`git clone git://github.com/unknown-horizons/unknown-horizons.git `

* Second step build the translations:

`cd unknown-horizons && ./setup.py build_i18n`

* Third step create a default settings file

`mkdir ~/.config/unknown-horizons/ && cp content/settings-template.xml ~/.config/unknown-horizons/settings.xml`

* Now you can run Unknown-Horizons with:

`./run_uh.py`