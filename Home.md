# Welcome to the Fluxbox Apps Menu wiki!
Fluxbox Apps Menu builds a menu collecting all the applications installed in your Linux box which provide a _.desktop_  file (which are the only meant to be shown in some KDE, Gnome or whatever DE menu), with all the relevant info about name, command to run, icon and category.

All this only running:

```
$ fluxbox_apps_menu build
```

Then the generated file can be included in your main Fluxbox menu inserting a row like:

```
[include] (~/.fluxbox/menu-apps)
```

It's highly recommended to don't edit manually this file because will be overwrite with the next building, customizations are allowed though ... 

## Customizations
Fluxbox Apps Menu has default settings which can be configured through a YAML file

The first step is create a copy of this file under our _.fluxbox_ folder:

```
$ fluxbox_apps_menu config
```

Then let's edit it!

### Privileges and terminal commands
Some applications are called using other applications in order to start them in a console or after authentication.

This is the case of applications like YAST, which requires to be launched as super user, or Weechat which is an IRC client running in textual mode.

The two rows below can be used to configure the wanted application to switch the user and run an application in console mode.

```
:switch_user: 'xdg-su'
:terminal: 'xdg-terminal'
```

Other values for **:switch_user** are: _kdesu_, _gnomesu_.

Other values for **:terminal** are: _urxvt_, _konsole_, _xterm_, ...

### Paths and inclusion/exclusion exceptions
There are paths you can define to look into for other icons or applications, desktop files to hide because uselessly repetitive or some other hidden you want to show, when it's time to break the rules, there are the keys to do it:

* **:banned_files** contains a list of regular expressions to match in order to exclude the related desktop files;
* **:unhide_files** like the previous but instead here the applications are forced to show;
* **:icon_paths** contains the list of folders where look for icons, the folder in the top is the first to be chosen;
* **:app_paths** contains the list of folders where the _.desktop_ files are found, recursion is not provided so  subfolders have to be specified manually.

```
:banned_files: 
- 'qmmp_.*'
- 'umplayer_.*'
:unhide_files:
- 'kde5-nm-connection-editor.*'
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

### Folders and categories
The application's menu is structured in several _folders_ and _subfolders_ each one having a custom icon and a list of related categories usually found within the _.desktop_ files.

Sometimes we want to assign manually a folder for a specific application to prevent a wrong placement within the menu, this is achieved simply writing the name of the application (watch key _Name_ within the _.desktop_ file associated) with an empty string as value, like the _Libreoffice Draw_ item in the example below.

```
...
:menu:
  ...
  Office:
    :icon: applications-office
    :categories:
    - Office
    LibreOffice Draw: ''
   ...
```

### Other options
The syntax in the YAML file is pretty self-explainatory so i will just hilight some fields:
* **:icon**: this is the name of the icon associated to the category folder, be sure to have the related icon under one of the path discussed above or update the list;
* **:categories**: this is the list of categories which allows to associate an application to the folder, can find the categories related to an application watching its _.desktop_ file;
* **:mandatory_categories**: this field allows restrict the folder to the applications belonging to all the listed categories (_mandatory_).

```
...
:menu:
  ...
  System:
    :icon: applications-system
    :categories:
    - Settings
    - System
    - DesktopSettings
    - Documentation
    '. / Gnome /':
      :icon:
      :mandatory_categories:
      - X-GNOME-Settings-Panel
      :categories:
      - X-GNOME-Settings-Panel
  ...
```

