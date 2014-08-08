# Welcome to the Fluxbox Apps Menu wiki!
Fluxbox Apps Menu generate a file collecting all the applications installed in your Linux box providing a desktop file.
The file can be included in your main Fluxbox menu inserting a row like:

```
[include] (~/.fluxbox/menu-apps)
```

## Create the configuration's file
Fluxbox Apps Menu can be configured through its YAML file

The first step is create a copy of this file under our _.fluxbox_ folder:

```
$ fluxbox_apps_menu menuconfig
```

Then let's edit it!

## Configure commands
Some applications are called used other applications in order to start them in a console or after authentication.

This is the case of applications like YAST, which requires to be launched as super user, or Weechat which is an IRC client running in textual mode.

The two rows below can be used to configure the wanted application to switch the user and run an application in console mode.

The other options for **:switch_user** are: _kdesu_, _gnomesu_.

The other options for **:terminal** are: _urxvt_, _konsole_, _xterm_, ...

```
:switch_user: 'xdg-su'
:terminal: 'xdg-terminal'
```

## Paths and file exclusion
There are paths you can define to look into for icons, desktop files and also exclude certain desktop files using a regular expression as string.

The key **:banned_files** contains a list of regular expressions to match in order to exclude the related desktop files.

The key **:icon_paths** represents the list of folders where the icons are found, the folder in the top is the first to be analyzed

The key **:app_paths** represents the list of folders where the .desktop files are found, this application doesn't look in subfolders so they have to be specified manually.

```
:banned_files: 
- 'qmmp_.*'
- 'umplayer_.*'
:icon_paths:
- /usr/share/icons/gnome/16x16/apps
- /usr/share/icons/oxygen/16x16/apps
- /usr/share/icons/hicolor/16x16/apps
- /usr/share/pixmaps
- /usr/share/icons/hicolor/32x32/apps
- /usr/share/icons/oxygen/16x16/categories
- /usr/share/icons/hicolor/48x48/apps
- /usr/share/icons/hicolor/128x128/apps
:app_paths:
- /usr/share/applications
- /usr/share/applications/kde4
- /usr/share/applications/YaST2
```