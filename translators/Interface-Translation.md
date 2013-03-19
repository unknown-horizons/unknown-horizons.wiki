This article explains how to see your translated po files ingame.
It assumes you use a git clone of UH.
All paths are, unless specified otherwise, relative to this clone's master directory.

### Input 
one or more `.po` files that contain translated strings 

Download from pootle: 
1. click on the speech in the overview 
2. click on the project (Unknown Horizons: Interface for example) 
3. click on Translate tab 
4. There is the download button 

### Output 
bytecode .mo files in `content/lang/` which can be selected in our settings as language 

1. Download all `.po` files you wish to test from our main UH project at pootle. 
2. Move all `.po` files into the directory `po/uh/`.
   The appropriate language code as filename needs to be preserved. 

Now choose one path:
### Unix / Mac 
In the main UH directory (where  setup.py is located) run 
  `python2 ./setup.py build_i18n`
On Debian: use `python` instead of `python2`

Repeat this step whenever you edited a .po file to update the interface translations.

### Windows
In the main UH directory (where  development/ is located) run 
  `python ./development/compile_translations_win.py`

That's it!
----------
Repeat these steps whenever you edited a .po file to update the interface translations.

Now the updated files `content/lang/{language}/LC_MESSAGES/unknown-horizons.mo`
should reside in `unknown-horizons/`.

If the language you compiled was not available before, you might need to edit
the `LANGUAGENAMES` dictionary in `horizons/constants.py` and add a description
for the new language there.
Please also report this or create a patch in case we forgot it.

Problems?
---------
Please report any error or warning output to a translation admin of this language,
ChrisOelmueller on IRC or the translation team at pootle!
