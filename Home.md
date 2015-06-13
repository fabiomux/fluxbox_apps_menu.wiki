# Welcome to the Fluxbox Apps Menu wiki!
Fluxbox Apps Menu generate a file collecting all the applications installed in your Linux box providing a desktop file.
The file can be included in your main Fluxbox menu inserting a row like:

```
[include] (~/.fluxbox/menu-apps)
```

## Create the configuration's file
Fluxbox Apps Menu has default settings which can be configured through a YAML file

The first step is create a copy of this file under our _.fluxbox_ folder:

```
$ fluxbox_apps_menu menuconfig
```

Then let's edit it!

## Commands configuration
Some applications are called using other applications in order to start them in a console or after authentication.

This is the case of applications like YAST, which requires to be launched as super user, or Weechat which is an IRC client running in textual mode.

The two rows below can be used to configure the wanted application to switch the user and run an application in console mode.

The other options for **:switch_user** are: _kdesu_, _gnomesu_.

The other options for **:terminal** are: _urxvt_, _konsole_, _xterm_, ...

```
:switch_user: 'xdg-su'
:terminal: 'xdg-terminal'
```

## Paths and files exclusion
There are paths you can define to look into for icons, desktop files and also exclude certain desktop files using a regular expression as string.

The key **:banned_files** contains a list of regular expressions to match in order to exclude the related desktop files.

The key **:icon_paths** represents the list of folders where the icons are found, the folder in the top is the first to be analyzed

The key **:app_paths** represents the list of folders where the .desktop files are found, the searching is not recursive so the subfolders have to be specified manually.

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

## Menu folders and categories
The application's menu is structured in several _folders_ and _subfolders_ each one having a custom icon and a list of related categories usually found within the _.desktop_ files.

Sometimes we want to assign manually a folder for a specific application to prevent a wrong placement within the menu, this is achieved simply writing the name of the application (watch key _Name_ within the _.desktop_ file associated) with an empty string as value, like the _Libreoffice Draw_ item in the below example.

I want to remark a couple of fields for each folder: 
* **:icon**: this is the name of the icon showing beside the category folder
* **:categories**: this is the list of categories mapped to associate an application to the folder, they are listed as an array of values weighty by their index (the smaller has the precedence)
* **:mandatory_categories**: these one are the mandatory categories, this field allows to put in a certain folder only the applications which have all the categories listed here. (**new since 1.2.0**)

```
:menu:
  Development:
    :icon: applications-development
    :categories:
    - Development
  Educational:
    :icon: applications-education-science
    :categories:
    - Science
    - Astronomy
    - Education
    - Geography
  Games:
    :icon: applications-games
    :categories:
    - Game
    - CardGame
  Graphic:
    :icon: applications-graphics
    :categories:
    - Graphics
    - VectorGraphics
  Internet:
    :icon: applications-internet
    :categories:
    - Network
  Multimedia:
    :icon: applications-multimedia
    :categories:
    - Audio
    - Video
    - Player
    - AudioVideoEditing
    - Mixer
    - Recorder
    - DiscBurning
  Office:
    :icon: applications-office
    :categories:
    - Office
    LibreOffice Draw: ''
  System:
    :icon: applications-system
    :categories:
    - Settings
    - System
    - DesktopSettings
    - Documentation
    '. / Yast /':
      :icon: yast-mascot
      :categories:
      - Yast
      Hardware:
        :icon: package_yast_hardware
        :categories:
        - X-SuSE-YaST-Hardware
      Miscellaneous:
        :icon: package_yast_misc
        :categories:
        - X-SuSE-YaST-Misc
      Network Devices:
        :icon: yast-network_devices
        :categories:
        - X-SuSE-YaST-Network
      Network Services:
        :icon: yast-network_services
        :categories:
        - X-SuSE-YaST-Net_advanced
      Security and Users:
        :icon: yast-security
        :categories:
        - X-SuSE-YaST-Security
      System:
        :icon: package_yast_system
        :categories:
        - X-SuSE-YaST-System
      Software:
        :icon: yast-software
        :categories:
        - X-SuSE-YaST-Software
      Support:
        :icon: yast-support
        :categories:
        - X-SuSE-YaST-Support
  Utility:
    :icon: applications-utilities
    :categories:
    - Archiving
    - Utility
    '. / Text Files /':
      :icon: accessories-text-editor
      :categories:
        - TextEditor
    '. / File Managers /':
      :icon: system-file-manager
      :categories:
      - FileManager
    '. / Terminal Emulators /':
      :icon: utilities-terminal
      :categories:
      - TerminalEmulator
```

