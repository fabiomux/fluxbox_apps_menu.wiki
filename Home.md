# Welcome to the FluxboxAppsMenu wiki!
FluxboxAppsMenu builds the application's menu for your favorite window manager _Fluxbox_ providing some customization feature which helps to automatize easily the whole process.

## Building
To build the menu just run this command in a terminal:
```
$ fluxbox_apps_menu build
```
All the installed applications providing a _.desktop_ file will be parsed and the created file `~/.fluxbox/menu-apps` can be included in your main menu `~/.fluxbox/menu` adding the following line:
```
[include] (~/.fluxbox/menu-apps)
```

### Other building options
To have more info about the building process just use the switch:
```
$ fluxbox_apps_menu build --verbose
```
To create the menu with a different filename (still under the _~/.fluxbox_ folder):
```
$ fluxbox_apps_menu build -f "just_another_file.mnu"
```
To overwrite automatically the generated file:
```
$ fluxbox_apps_menu build -o
```
All these additional options can be combined together to fit your purpose.

## Customizations
FluxboxAppsMenu can be configured through a YAML file, create the skeleton file is the first step:
```
$ fluxbox_apps_menu config
```
Thus the file `~/.fluxbox/fluxbox_apps_menu.yaml` will be ready to be edited.

### Terminal mode
Some applications like _mc_ and _Weechat_ only start in a terminal emulator, with this key we can explicit which one to use. The default _xdg-terminal_ opens the user's preferred terminal emulator application.
```
:terminal: 'xdg-terminal'
```
Other values for **:terminal** are: _urxvt_, _konsole_, _xterm_, ...

### Icon override
Override the icon to show beside any item is easy as writing the couple _App Name: icon_name_ :

```
:icons:
  "App Name": icon-name
  "App Name 2": icon-name-2
```

### Paths to include/exclude
There are paths you can define to look into for other icons or applications, applications to hide because uselessly repetitive or some other hidden by default that would be useful to show:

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
* **:banned_files** contains a list of regular expressions to match in order to exclude the related desktop files;
* **:unhide_files** unlike the previous key the applications mentioned here are forced to show;
* **:icon_paths** contains the list of folders where to look for icons, the folder in the top is the first to be chosen;
* **:app_paths** contains the list of folders to look for _.desktop_ files, recursion is not provided so subfolders have to be specified manually.

### Menu assignment and overriding
The application's menu is structured in several _menus_ and _submenus_ each one having a label, a custom icon and a list of related categories which have to match the ones found within the _.desktop_ file in order to assign an application to the folder itself.
```
...
:menu:
  ...
  Office:
    :icon: applications-office
    :categories:
    - Office
   ...
```
Sometimes we want to assign manually a folder for a specific application because the categories don't match as we would, that's why simply writing the name of the application with an empty string as a value we can override its position.
```
...
:menu:
  ...
  Office:
    :icon: applications-office
    :categories:
    - Office
    # "LibreOffice Draw" will be assigned to "Office" menu instead of "Graphic"
    LibreOffice Draw: ''
   ...
```
Sometimes we want only applications belonging to a certain set of categories be included in a menu, _mandatory_categories_ is the key to exclude those applications having categories in _categories_ but not in _mandatory_categories_.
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
