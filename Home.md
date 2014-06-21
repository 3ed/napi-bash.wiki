Mapa: [Strona projektu](http://3ed.github.io/napi-bash/) | [Pobierz](https://github.com/3ed/napi-bash/) | [[Instalacja]] | [[Integracja]] | [[Changelog]]
***

**Napi-bash** służy do pobierania napisów z [NapiProjektu](http://www.napiprojekt.pl/).. Założenia programu to prostota, lekkość, szybkość, jak najmniejsze **wymagania**:
- [bash](http://www.gnu.org/software/bash/bash.html) - interpretator skryptu
- [curl](http://curl.haxx.se) - pobieranie plików (chyba że użytkownik ustawi inny)
- [p7zip](http://p7zip.sourceforge.net/) - rozpakowywanie archiwum z napisami
- [coreutils](http://www.gnu.org/software/coreutils) - narzędzia: **md5sum**, **cp**, **dd**, **unlink**, **rm**, **realpath**
- [findutils](http://www.gnu.org/software/findutils) - narzędzia: **find** (przeszukiwanie folderów)

Opcjonalnie:
- [libnotify](https://developer.gnome.org/notification-spec/) - powiadomienia systemowe
- [sed](http://www.gnu.org/software/sed) - opcja `subeol_conv`, konwertowanie znaku końca linii między dos/unix
- [subotage](http://subotage.sourceforge.net/) - opcja `subfmt_conv`, konwertowanie formatu napisów
  - (przynajmniej jedno) [ffmpeg](http://www.ffmpeg.org/), [mediainfo](http://mediaarea.net/en/MediaInfo), [mplayer](http://www.mplayerhq.hu/), [mpv](http://mpv.io/) - wczytanie informacji o ilości klatek na sekundę dla konwersji pomiędzy formatami opartymi o czas a liczbę klatek...
- [glibc](http://www.gnu.org/software/libc) - narzędzia: **iconv** (opcja `subcp_conv`, konwertowanie kodowania znaków)
