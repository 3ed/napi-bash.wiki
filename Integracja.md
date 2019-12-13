**Menadżery plików:**
- [Caja (Mate)](#caja-mate)
- [Dolphin (KDE/Plasma)](#dolphin-kdeplasma)
- [Nautilus (Gnome)](#nautilus-gnome)
- [Nemo (Cinnamon)](#nemo-cinnamon)
- [Pcmanfm (LXDE)](#pcmanfm-lxde)
- [Thunar (XFCE)](#thunar-xfce)
- [Midnight Commander](#midnight-commander)
- [FileManager-Actions](#filemanager-actions)

## Caja (Mate)
### Jako akcja
Przejdz do [FileManager-Actions](#filemanager-actions).

### Jako skrypt
Zrób link, np. poleceniem:
```bash
ln -s "$(which napi-bash)" ~/.config/caja/scripts/
```
Gotowe..

## Dolphin (KDE/Plasma)
Utwórz plik `~/.local/share/kservices5/ServiceMenus/napi-bash.desktop` z taką zawartością:

``` ini
[Desktop Entry]
Type=Service
Icon=document
X-KDE-ServiceTypes=KonqPopupMenu/Plugin
MimeType=inode/directory;video/*;
Actions=napiBash;
Encoding=UTF-8

[Desktop Action napiBash]
Name=Pobierz napisy (napi-bash)
Icon=document
Exec=napi-bash -s=1 -- "%F"
```

## Nautilus (Gnome)
### Jako akcja
Przejdz do [FileManager-Actions](#filemanager-actions).

### Jako skrypt
Zrób link, np. poleceniem:
```bash
ln -s "$(which napi-bash)" ~/.local/share/nautilus/scripts/
```
Gotowe..

## Nemo (Cinnamon)
### Jako akcja FileManager-Actions
Przejdz do [FileManager-Actions](#filemanager-actions).

### Jako akcja Nemo
Utwórz plik `~/.local/share/nemo/actions/napi-bash.nemo_action` o treści:
```ini
[Nemo Action]
Name=Pobierz napisy
Comment=Pobierz napisy z NapiProjektu

Exec=napi-bash -s=1 -- "%F"
Selection=Any

Mimetypes=inode/directory;video/*;
```

## Pcmanfm (LXDE)
Przejdz do [FileManager-Actions](#filemanager-actions).

## Thunar
### Jako czynność
Z menu wybierz **Edycja** i **Czynność**. W nowym oknie przyciśnij ikonę z plusem, zobaczysz okno o nazwie ***Nowa czynność***. Wystarczy że wstawisz:
- Karta: ***Ogólne***
  - **Nazwa:** `Pobierz napisy`
  - **Opis:** `Pobierz napisy z NapiProjektu`
  - **Polecenie:** `napi-bash -s=1 -- %F`
  - **Ikona:** *(Wedle uznania)*
- Karta: ***Wyświetlanie***
  - **Wzór pliku:** `*`
  - **Typy elementów:** *zaznacz:* **Katalogi, Pliki nagrań wideo**

Wiadomo.. **OK**, **Zamknij** i gotowe..

## Midnight Commander
### Menu użytkownika
Z głównego menu wybierz **Polecenia** i **Zmodyfikuj plik menu**. Konfiguracja menu zostanie wyświetlona w edytorze, doklej to gdzieś:
```bash
s       Pobierz napisy
        DISPLAY= napi-bash -s=1 -- %s
        printf "\n%%s" "Przyciśnij [Enter] aby kontynuować..."; read
```
> **Uwaga** | Pamiętaj by zrobić linię odstępu między pozycjami.

Gotowe, teraz wystarczy że wciśniesz `F2` i literę `s`...


## FileManager-Actions
Zainstaluj pakiet [filemanager-actions](https://github.com/GNOME/filemanager-actions), uruchom aplikację `FileManager-Actions Configuration Tool` i zaimportuj [ten plik](https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/napi-bash/62b2e80c-ea3c-4d22-bf7d-eed51851caa4.desktop)...