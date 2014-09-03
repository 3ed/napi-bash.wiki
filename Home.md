Mapa: [Strona projektu](http://3ed.github.io/napi-bash/) | [Pobierz](https://github.com/3ed/napi-bash/) | [[Instalacja]] | [[Integracja]] | [[Changelog]]

## Napi-bash
...służy do pobierania napisów z [NapiProjektu](http://www.napiprojekt.pl/). Założenia programu to prostota, lekkość, szybkość, przenośność, jak najmniejsze wymagania, a przy tym możliwość wpływania i rozszerzania...

## Rozwiązywanie zależności
czyli **instalacja brakujących programów**:
- GNU/Linux - *Twój menadżer pakietów*,
- MacOSX - [homebrew](http://brew.sh/index_pl.html),
- Windows - [cygwin](https://www.cygwin.com/)

## Zależności wymagane
- interpretator skryptu:
  - [bash](http://www.gnu.org/software/bash/bash.html) >= 4.1
- pobieranie plików:
  - [curl](http://curl.haxx.se) ***(można zmienić)***
- rozpakowywanie archiwum z napisami:
  - [p7zip](http://p7zip.sourceforge.net/)
- reszta:
  - [coreutils](http://www.gnu.org/software/coreutils) - narzędzia: **md5sum**, **cp**, **dd**, **unlink**, **rm**, **realpath**
  - [findutils](http://www.gnu.org/software/findutils) - narzędzia: **find** (przeszukiwanie folderów)

## Zależności opcjonalnie
- powiadomienia systemowe: ***(wystarczy tylko jeden)***
  - [libnotify](https://developer.gnome.org/notification-spec/) - Linux / BSD / Unix
  - [terminal-notifier](https://github.com/alloy/terminal-notifier) - MacOSX
  - Growl - [MacOS X](http://growl.info/) i [Windows](http://www.growlforwindows.com/)
- opcja `subeol_conv`, konwertowanie znaku końca linii między dos/unix:
  - [dos2unix](http://dos2unix.sourceforge.net/)
- opcja `subfmt_conv`, konwertowanie formatu napisów:
  - [subotage](http://subotage.sourceforge.net/)
- wczytanie informacji o ilości klatek na sekundę dla konwersji pomiędzy formatami opartymi o czas a liczbę klatek: ***(wystarczy tylko jeden)***
  - [ffmpeg](http://www.ffmpeg.org/) + [bc](http://www.gnu.org/software/bc/)
  - [mediainfo](http://mediaarea.net/en/MediaInfo)
  - [mplayer](http://www.mplayerhq.hu/)
  - [mpv](http://mpv.io/)
- opcja `subcp_conv`, konwertowanie kodowania znaków
  - [glibc](http://www.gnu.org/software/libc) - narzędzia: **iconv**