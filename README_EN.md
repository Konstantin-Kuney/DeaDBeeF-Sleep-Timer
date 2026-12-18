
[Russian](./README.md) / [English](#English)

## English
----------

**Mericlebeef** - A sleep timer for the DeaDBeeF music player.

* v1.0 - Stops playback after set time
* v1.1 - Pauses playback after set time
  Perfect for listening to audiobooks!

## Table of contents
--------------------

* [Content](#Content)
* [Installing/Uninstalling a plugin using a package manager](#InstallingUninstalling-a-plugin-using-a-package-manager)
* [Installing/Uninstalling a plugin manually](#InstallingUninstalling-a-plugin-manually)
* [Compiling the plugin from source code](#Compiling-the-plugin-from-source-code)
* [Screenshots](#Screenshots)
* [Additional information](#Additional-information)

## Content:
-----------

* `mericlebeef_eng_original_1.0` - source code of the original version 1.0
* `mericlebeef_eng_playbackmenu_1.0` - fork source code (english) v1.0
* `mericlebeef_rus_playbackmenu_1.0` - fork source code (russian) v1.0
---
* `mericlebeef_eng_playbackmenu_1.1` - fork source code (english) v1.1
* `mericlebeef_rus_playbackmenu_1.1` - fork source code (russian) v1.1
---
* `ChangeLog` - change history
---
* `mericlebeef_eng_original.webp` - screenshot
* `mericlebeef_eng_playbackmenu.webp` - screenshot
* `mericlebeef_rus_playbackmenu.webp` - screenshot
---
* `README.md` - russian description file
* `README_EN.md` - this description file

## Linux
--------

## Installing/Uninstalling a plugin using a package manager:
------------------------------------------------------------

**Attention! The binary plugin packages are built for the stable DeaDBeeF-static version, installed via a deb package from the [official website](https://deadbeef.sourceforge.io/download.html). If you have built DeaDBeeF-devel from [source](https://github.com/DeaDBeeF-Player/deadbeef), the path to the plugins folder will be different. In that case, please copy the plugin .so files to the appropriate folder.**

### 1.Download the package from the GitHub repository's releases:
```
https://github.com/Konstantin-Kuney/DeaDBeeF-Sleep-Timer/releases
```

### 2.Install the package using package manager:

Debian/Ubuntu:
```
sudo dpkg -i mericlebeef-eng-playbackmenu-1.1_1.1.20261217-1_amd64.deb
```

RedHat/Fedora:
```
sudo dnf install mericlebeef-eng-playbackmenu-1.1-1.1.20261217-2.x86_64.rpm
```

### 3.Uninstalling a plugin using package manager:

Debian/Ubuntu:
```
$ sudo apt-get purge mericlebeef-eng-playbackmenu-1.1
```

RedHat/Fedora:
```
$ sudo dnf remove mericlebeef-eng-playbackmenu-1.1
```

## Installing/Uninstalling a plugin manually:
---------------------------------------------

### 1.Clone the plugin's GitHub repository:
```
$ cd /tmp/
$ git clone https://github.com/Konstantin-Kuney/DeaDBeeF-Sleep-Timer.git
```

### 2.Navigate to the folder with the source code:
```
$ cd DeaDBeeF-Sleep-Timer/mericlebeef_eng_playbackmenu_1.1/
```

### 3.Copy the compiled .so file to the plugins folder:
```
$ sudo cp ddb_mericlebeef.so /opt/deadbeef/lib/deadbeef/
```

### 4.Manually removing the plugin:
```
$ sudo rm /opt/deadbeef/lib/deadbeef/ddb_mericlebeef.so
```

## Compiling the plugin from source code:
-----------------------------------------

### 1.Clone the plugin's GitHub repository and navigate to the folder with the source code. (see above).

### 2.Compiling the .so file:
```
$ make DEADBEEF_INC=/opt/deadbeef/include/
```

## Screenshots:
-------------

<div align="center">

**Original version:**
<img width=100% alt="mericlebeef_eng_original" src="./mericlebeef_eng_original.webp">

**This fork (English version):**
<img width=100% alt="mericlebeef_eng_playbackmenu" src="./mericlebeef_eng_playbackmenu.webp">

**This fork (Russian version):**
<img width=100% alt="mericlebeef_rus_playbackmenu" src="./mericlebeef_rus_playbackmenu.webp">
</div>

## Additional information:
--------------------------

[Official website of the DeadBeef player](https://deadbeef.sourceforge.io/)

[GitHub repository of the project](https://github.com/DeaDBeeF-Player/deadbeef)

[Old versions of DeadBeef](https://sourceforge.net/projects/deadbeef/files/)

[Plugins for the DeadBeef player](https://deadbeef.sourceforge.io/plugins.html)

[Original version of the Mericlebeef plugin](https://github.com/mochidaz/mericlebeef)

[This GitHub repository](https://github.com/Konstantin-Kuney/DeaDBeeF-Sleep-Timer)

---

[Go up / Вверх](#English)

