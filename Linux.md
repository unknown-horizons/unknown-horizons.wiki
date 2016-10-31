### Installing fife and fifechan from source

Guide for installing fife and fifechan from source could be found here:

[Building Guide](https://fifengine.github.io/fifengine-docs/developer-manual/en/#_building_fifengine_on_linux)

### Installing Unknown-Horizons from source

* First step get git version (master branch):

`git clone --depth 1 git://github.com/unknown-horizons/unknown-horizons.git `

* Second step build the translations:

`cd unknown-horizons && ./setup.py build_i18n`

* Now you can run Unknown-Horizons with:

`./run_uh.py`