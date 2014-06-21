**Metoda instalacji:** 
- [Kod źródłowy](#kod-źródłowy) 
- [Dystybucje Linuksa](#dystrybucje-linuksa)

# Kod źródłowy
### Instalacja
1. Rozpakuj plik ze źródłami
2. Wejdź do folderu: `napi-bash-[wersja]`
3. Uruchom polecenie: `sudo make PREFIX="/usr" install`

> **Notka** | opcja `PREFIX` jest opcjonalna, domyślna ścieżka to `/usr/local`.

### Odinstalowywanie
1. Wejdź do katalogu ze źródłami
2. Wykonaj polecenie: `sudo make PREFIX="/usr" uninstall`

> **Uwaga** | musisz pamiętać użytą przy instalacji wartość PREFIX.

# Dystrybucje Linuksa
**Dystrybucje:**
- [Arch Linux](#arch-linux)

## Arch Linux
### Instalacja
Pakiet źródłowy dostępny jest w [AUR](https://aur.archlinux.org/packages.php?ID=29368).
- Użyj programu typu yaourt: `yaourt -S napi-bash`
- Lub pobierz pakiet źródłowy, rozpakuj, wejdź do folderu i wykonaj: `makepkg -i -s`

### Odinstalowywanie
- Wykonaj polecenie: `sudo pacman -Rsc napi-bash`