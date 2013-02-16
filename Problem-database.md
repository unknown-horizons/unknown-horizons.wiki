On this page, we try to collect several problems players or devs came across while trying to run UH in various environments and the solutions we found.

#### The game won't start because there is something wrong with the settings
* Remove your settings file ([[#Settings|Where is it?]])
* Command line users can alternatively do: `unknown-horizons --restore-settings`

#### The editor crashes when I try to launch it: Libertine file not existing
Remove your **FIFedit** settings file ([[#Settings_FIFE|Where is it?]])

#### I keep getting "No handlers could be found for logger ..."
This is a warning that you get when logging is turned off, just disregard it.

#### I keep getting "AL lib: pulseaudio.c:612: Context did not connect: Access denied"
Your OpenAL configuration tries to load pulse before the sound driver you actually use.
Edit the `drivers=` line in the config file (usually found in `/etc/openal`) and put your sound system on pole position in the list.

## Multiplayer/Networking

#### I can't join a LAN multiplayer game
* Currently, a master server is used to set up games.
  Your router might not support 2 players joining from the same network. 
* You can circumvent this by using your own master server and then connecting to it
  (a more convenient GUI-only version of this is planned but not implemented yet):
`./server.py -h <your-ip> -p <any-port>` - now start UH as `unknown-horizons --mp-master=<server-ip:server-port>`

## 2013
```pytb
NameError: global name 'InitializationError' is not defined
```
Update FIFE to current svn revision (unless you are currently following our source install guide) and remove older FIFE versions from your system.
Make sure you also remove the ones installed through your package manager!

## 2012.1
#### YamlCache problems related to special characters in paths on windows
Please replace your file `Unknown Horizons/horizons/util/yamlcache.py` with the contents of this
[patched yamlcache.py] (https://raw.github.com/gist/2630130/4f236a3ae0ec7f5d9d6a7e97df9886c83d0197d1/horizonsutilya)

#### Mac OS X: Locale crash at startup
```pytb
File "/Library/Frameworks/Python.framework/Versions/2.x/lib/python2.x/locale.py", line 435, in _parse_localename
 raise ValueError, 'unknown locale: %s' % localename
ValueError: unknown locale: UTF-8
```
In the "advanced" tab in Terminal's preferences,
uncheck "Set LANG environment variable on startup"

## 2012
#### Crash on startup
```pytb
File "/usr/lib/python2.6/dist-packages/fife/fife.py", line 3531, in createFont
  return _fife.GUIChanManager_createFont(self, *args)
RuntimeError: _[SDLException]_ , SDL reported something bad :: Fatal Error when
loading image into a SDL_Surface: Unsupported image format
```
This is caused by an old FIFE somewhere in your system.
If you compiled the recent FIFE sources from svn,
try removing the package fife-python from your system.
If you use the latest FIFE release:
Sorry, that's not compatible with current UH HEAD anymore.
Please check our homepage for a guide on how to compile the svn sources.

## 2011.3
#### Problems startup on windows
To fix it, please install [cPython] (http://python.org/ftp/python/2.7.2/python-2.7.2.msi) to `C:\python2`
and copy the contents of it to your unknown horizons installdir into the python folder `Python27/`

#### Black screen and ATI card
This is a known bug with some older ATI drivers and newest FIFE. To solve, locate `<Module name="FIFE">` in your settings file ([[#Settings|Where is it?]]) and add these two new entries:
```xml
<Module name="FIFE">
  <Setting name="GLUseFramebuffer" type="bool"> False </Setting>
  <Setting name="GLUseNPOT" type="bool"> False </Setting>
</Module>
```
##### Use SDL instead of OpenGL
If that fails, find the following line near the top of the settings file:
```xml
  <Setting name="RenderBackend" type="str">OpenGL</Setting>
```
Change it to:
```xml
  <Setting name="RenderBackend" type="str">SDL</Setting>
```

=== Graphical glitches on windows ===
If you have graphical glitches like [http://6g6.eu/sih-graphical-glitches-windows this].
Please install the last offical driver for your graphic card from the manufacturer's website.
=== I am using the 1024x600 resolution and the game crashes while opening the settings dialogue ===
Quite annoying, but there's a commit missing in the last FIFE release.

To fix it, add 1024x600 to the list of valid resolutions; see [http://fife.trac.cvsdude.com/engine/changeset/3800 this commit] for the details. No rebuild of FIFE is required!
Alternatively, do not open the settings dialogue and directly edit [[#Settings|your settings file]] ;)

=== Game Doesn't Start: ValueError: plural forms expression could be dangerous ===
This is probably a bug in the translation you are using (we currently know of the danish translation that has this bug). To solve this, please play in english. You have to edit the settings.xml file manually to fix it.

* Open your settings.xml (Where is it: [[#Settings]])
* Change the line
<source lang=xml>
<Setting name="Language" type="unicode">YOURLANGUAGE/System Default</Setting>
</source>
To
<source lang=xml>
<Setting name="Language" type="unicode">English</Setting>
</source>
* Save the file
* Retry starting the game

== 2011.2 ==
=== UH won't start ===
There is a bug related to updating old settings file. This is the most likely cause for UH 2011.2 not starting. The command line output contains sth like this:
 Updating settings.xml to the default, it is missing the entry: ($entry) for module unknownhorizons
 [...]
 AttributeError: 'NoneType' object has no attribute 'show_popup'
The fix is explained in detail here:
* [http://forum.unknown-horizons.org/viewtopic.php?f=7&t=197 Fix in the forums]
==== Fix for Windows ====
Remove your old settings file:
 C:\Users\USERNAME\.unknown-horizons\settings
a new settings file with default values will be generated by the next start of Unknown Horizons.

== 2011.1 ==
=== required lib pyenet not found ===
'''Problem''':
 AttributeError: 'module' object has no attribute 'enet'
'''Solution''':
* Download the missing file {{file|enet.so}} (depends on your architecture and OS) from our repository: [https://github.com/unknown-horizons/unknown-horizons/tree/2011.1a/horizons/network select file]
* Copy it (with root permissions) to the proper path: {{folder|/usr/lib/python2.6/dist-packages/horizons/network/***/enet.so}}

=== The tutorial doesn't advance ===
'''Problem''':

If you saved the game during the tutorial, quit and then loaded it again the tutorial will not advance any further. This has been fixed in the development version and will be fixed with the next release.

'''Solution''':

* Play the tutorial in one try :)

== Settings ==
The settings file for Unknown Horizons is located here:
* Windows:  {{file|%HomePath%\Documents\My Games\unknown-horizons\settings.xml}}
* Linux:  {{file|~/.unknown-horizons/settings.xml}}
=== Settings FIFEdit ===
The FIFEdit settings file for our editor is located here:
* Windows: {{span:purple|???}}
* Linux:  {{file|~/.fife/editor/settings.xml}}

== Savegames ==
The savegame files for Unknown Horizons are located here:
* Windows:  {{file|%HomePath%\Documents\My Games\unknown-horizons\save}}
* Linux:  {{file|~/.unknown-horizons/save}}
* Mac:  {{file|~/.unknown-horizons/save}} 
** by default you will not be able to see this directory as it is hidden (due to the '.' before unknown-horizons).
** If you need to change this you can use <source lang=bash>defaults write com.apple.Finder AppleShowAllFiles TRUE</source> followed by <source lang=bash>killall Finder</source> so that the changes take effect, you should then be able to find the folder and files in your Finder view.
** To reverse the changes, use <source lang=bash>defaults write com.apple.Finder AppleShowAllFiles FALSE</source> again, followed by <source lang=bash>killall Finder</source>

== Logs ==
The log files for Unknown Horizons are located here:
* Windows:  {{file|%HomePath%\Documents\My Games\unknown-horizons\log}}
* Linux:  {{file|~/.unknown-horizons/log}}

== FIFE ==
===  Required lib SDL_ttf not found! ===
* Check out {{ticket|865}} including comments for the latest information

=== sh: o: command not found ===
* (This line can appear during the build process, resulting in an error shortly thereafter.)
* This usually means swig is missing, installing it should fix the issue.

= Developer Questions =
== YAML cache crash ==
This is the last part of a crash caused by our YAML cache being in a messed up state. Delete {{file|yamldata.cache}} in the same folder as your [[#Settings|settings]] to fix it.
<source lang="text">
 File "horizons/savegamemanager.py", line 409, in get_campaigns
    campaign = YamlCache.get_file(f)
 File "horizons/savegamemanager.py", line 51, in get_file
    cls._read_bin_file()
 File "horizons/savegamemanager.py", line 92, in _read_bin_file
    s = shelve.open(cls.yaml_cache)
 File "/usr/lib/python2.7/shelve.py", line 239, in open
    return DbfilenameShelf(filename, flag, protocol, writeback)
 File "/usr/lib/python2.7/shelve.py", line 223, in __init__
    Shelf.__init__(self, anydbm.open(filename, flag), protocol, writeback)
 File "/usr/lib/python2.7/anydbm.py", line 85, in open
    return mod.open(file, flag, mode)
 error: (22, 'Invalid argument')</source>
