
[Russian](#Russian) / [English](./README_EN.md)

## Russian
----------

**Mericlebeef** - Таймер сна для музыкального проигрывателя DeaDBeeF.

* v1.0 - Остановка воспроизведения по заданному времени
* v1.1 - Приостановка воспроизведения по заданному времени (пауза)
  Идеально для прослушивания аудиокниг!

## Оглавление
-------------

* [Содержимое](#Содержимое)
* [Установка/Удаление плагина с помощью пакетного менеджера](#УстановкаУдаление-плагина-с-помощью-пакетного-менеджера)
* [Установка/Удаление плагина вручную](#УстановкаУдаление-плагина-вручную)
* [Компиляция плагина из исходного кода](#Компиляция-плагина-из-исходного-кода)
* [Скриншоты](#Скриншоты)
* [Дополнительная информация](#Дополнительная-информация)

## Содержимое:
--------------

* `mericlebeef_eng_original_1.0` - исходный код оригинальной версии 1.0
* `mericlebeef_eng_playbackmenu_1.0` - исходный код форка (английский) v1.0
* `mericlebeef_rus_playbackmenu_1.0` - исходный код форка (русский) v1.0
---
* `mericlebeef_eng_playbackmenu_1.1` - исходный код форка (английский) v1.1
* `mericlebeef_rus_playbackmenu_1.1` - исходный код форка (русский) v1.1
---
* `ChangeLog` - история изменений
---
* `mericlebeef_eng_original.webp` - скриншот
* `mericlebeef_eng_playbackmenu.webp` - скриншот
* `mericlebeef_rus_playbackmenu.webp` - скриншот
---
* `README.md` - данный файл описания
* `README_EN.md` - английский файл описания

## Linux
--------

## Установка/Удаление плагина с помощью пакетного менеджера:
------------------------------------------------------------

**Внимание! Установочные бинарные пакеты плагинов собраны для стабильного DeaDBeeF-static установленного из deb-пакета с [официального сайта](https://deadbeef.sourceforge.io/download.html). Если вы собрали DeaDBeeF-devel из [исходников](https://github.com/DeaDBeeF-Player/deadbeef), то путь к папке с плагинами будет другим. В таком случае, скопируйте .so файлы плагинов в соответстветствующую папку.**

### 1.Загрузите пакет из релизов GitHub репозитория:
```
https://github.com/Konstantin-Kuney/DeaDBeeF-Sleep-Timer/releases
```

### 2.Установите пакет с помощью пакетного менеджера:

Debian/Ubuntu:
```
sudo dpkg -i mericlebeef-rus-playbackmenu-1.1_1.1.20261217-1_amd64.deb
```

RedHat/Fedora:
```
sudo dnf install mericlebeef-rus-playbackmenu-1.1-1.1.20261217-2.x86_64.rpm
```

### 3.Удаление плагина с помощью пакетного менеджера:

Debian/Ubuntu:
```
$ sudo apt-get purge mericlebeef-rus-playbackmenu-1.1
```

RedHat/Fedora:
```
$ sudo dnf remove mericlebeef-rus-playbackmenu-1.1
```

## Установка/Удаление плагина вручную:
---------------------------------------

### 1.Клонируйте GitHub репозиторий плагина:
```
$ cd /tmp/
$ git clone https://github.com/Konstantin-Kuney/DeaDBeeF-Sleep-Timer.git
```

### 2.Перейдите в папку с исходным кодом:
```
$ cd DeaDBeeF-Sleep-Timer/mericlebeef_rus_playbackmenu_1.1/
```

### 3.Скопируйте скомпилированный .so файл в папку плагинов:
```
$ sudo cp ddb_mericlebeef.so /opt/deadbeef/lib/deadbeef/
```

### 4.Удаление плагина вручную:
```
$ sudo rm /opt/deadbeef/lib/deadbeef/ddb_mericlebeef.so
```

## Компиляция плагина из исходного кода:
----------------------------------------

### 1.Клонируйте GitHub репозиторий плагина, и перейдите в папку с исходным кодом. (см.выше).

### 2.Компиляция .so файла:
```
$ make DEADBEEF_INC=/opt/deadbeef/include/
```

## Скриншоты:
-------------

<div align="center">

**Оригинальная версия:**
<img width=100% alt="mericlebeef_eng_original" src="./mericlebeef_eng_original.webp">

**Данный форк (Английская версия):**
<img width=100% alt="mericlebeef_eng_playbackmenu" src="./mericlebeef_eng_playbackmenu.webp">

**Данный форк (Русская версия):**
<img width=100% alt="mericlebeef_rus_playbackmenu" src="./mericlebeef_rus_playbackmenu.webp">
</div>

## Дополнительная информация:
-----------------------------

[Официальный сайт проигрывателя DeadBeef](https://deadbeef.sourceforge.io/)

[GitHub репозиторий проекта](https://github.com/DeaDBeeF-Player/deadbeef)

[Старые версии DeadBeef](https://sourceforge.net/projects/deadbeef/files/)

[Плагины для проигрывателя DeadBeef](https://deadbeef.sourceforge.io/plugins.html)

[Оригинальная версия плагина Mericlebeef](https://github.com/mochidaz/mericlebeef)

[Данный GitHub репозиторий](https://github.com/Konstantin-Kuney/DeaDBeeF-Sleep-Timer)

---

[Go up / Вверх](#Russian)

