# Menadżery plików
[[Nautilus|Integracja#nautilus]] | [[Nemo|Integracja#nemo]] | [[Thunar|Integracja#thunar]] | [[Midnight Commander|Integracja#midnight-commander]]

## Nautilus
### Akcja
Zainstaluj pakiet [nautilus-actions](http://www.nautilus-actions.org/), uruchom aplikację `Nautilus-Actions Configuration Tool` i zaimportuj [ten plik](http://napi-bash.googlecode.com/files/62b2e80c-ea3c-4d22-bf7d-eed51851caa4.desktop)...

### Skrypt
Zrób link, np. poleceniem:
```bash
ln -s "$(which napi-bash)" ~/.local/share/nautilus/scripts/
```
Gotowe..

## Nemo
### Akcja
Utwórz plik
```bash
$HOME/.local/share/nemo/actions/napi-bash.nemo_action
```
o następującej treści:
```ini
[Nemo Action]
Name=Pobierz napisy
Comment=Pobierz napisy z NapiProjektu

Exec=napi-bash -s=1 -- "%F"
Selection=Any

Mimetypes=inode/directory;video/*;
```

## Thunar
### Czynność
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