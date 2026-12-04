Lanruj vine ca **Flatpak**, din [depozitul Flatpak ThinkOpen](https://flatpak.thinkopen.ro/), semnat, și ca **AppImage**, pe [pagina versiunilor](https://github.com/ThinkRoot99/Lanruj/releases). Amândouă merg pe Debian 13, Ubuntu 24.04, Linux Mint 22, Fedora, openSUSE Leap 16, Arch și pe distribuțiile mai noi.

## Flatpak (recomandat)

Îți trebuie Flatpak, cu Flathub adăugat: de acolo vine mediul GNOME pe care rulează Lanruj. Cele mai multe distribuții le au pe amândouă; pe Debian, rulezi `sudo apt install flatpak` și urmezi pașii de pe [flathub.org/setup](https://flathub.org/setup).

Doar pentru tine, fără parolă:

```
flatpak install --user https://flatpak.thinkopen.ro/io.github.ThinkRoot99.Lanruj.flatpakref
```

Pentru toți utilizatorii calculatorului, cu parola de administrator:

```
flatpak install https://flatpak.thinkopen.ro/io.github.ThinkRoot99.Lanruj.flatpakref
```

Depozitul se adaugă singur, sub numele `thinkopen`. În GNOME Software sau Discover, poți și să deschizi [fișierul de instalare](https://flatpak.thinkopen.ro/io.github.ThinkRoot99.Lanruj.flatpakref) și să apeși „Instalează”.

### Actualizări

Versiunile noi vin singure: în GNOME Software, Discover, Managerul de actualizări din Linux Mint sau cu `flatpak update`. Jurnalul tău din `~/.lanruj` nu se atinge niciodată.

### Ai instalat Lanruj din fișierul `lanruj.flatpak`, înainte de depozit?

Instalările făcute din fișier, până la versiunea 0.5.0, nu primesc actualizări. Le muți o singură dată: dezinstalezi aplicația **fără** `--delete-data`, apoi o instalezi din depozit.

```
flatpak uninstall io.github.ThinkRoot99.Lanruj
flatpak install https://flatpak.thinkopen.ro/io.github.ThinkRoot99.Lanruj.flatpakref
```

Dacă ai instalat-o doar pentru tine, adaugi `--user` la amândouă comenzile. Fișierul `lanruj.flatpak` de pe pagina versiunilor se leagă singur de depozit începând cu versiunea 0.5.0.

### Semnătura

Depozitul e semnat cu cheia „ThinkOpen Flatpak”, care e deja inclusă în fișierele de instalare. Amprenta ei:

```
53B6 167D BD79 B812 2F37  B488 6B01 D464 E5B9 BC0B
```

## AppImage

1. Descarci `Lanruj-<versiune>-x86_64.AppImage` de pe [pagina versiunilor](https://github.com/ThinkRoot99/Lanruj/releases).
2. Îi dai drept de rulare: clic dreapta pe el, Proprietăți, Permisiuni, și bifezi că poate fi rulat ca program; sau `chmod +x Lanruj-<versiune>-x86_64.AppImage`.
3. Îl deschizi cu dublu clic. Se adaugă singur în meniul de aplicații.

**Actualizări.** La prima pornire, Lanruj te întreabă dacă poate verifica o dată pe zi, pe GitHub, dacă a apărut o versiune nouă. Dacă accepți, te anunță când apare una și, la cererea ta, o descarcă, o verifică și înlocuiește fișierul. Poți schimba răspunsul oricând din Setări. Fișierul poate fi actualizat și cu Gear Lever sau AppImageUpdate.

Până la versiunea 0.5.0 inclusiv, AppImage-ul nu are această verificare: descarci versiunea nouă, o pornești o dată și ștergi fișierul vechi.

## Dezinstalare

**Flatpak:**

```
flatpak uninstall io.github.ThinkRoot99.Lanruj
flatpak remote-delete thinkopen
```

Adaugă `--delete-data` la prima comandă ca să ștergi și setările versiunii Flatpak, și `--user` la amândouă dacă ai instalat doar pentru tine.

**AppImage:** ștergi fișierul, apoi lansatorul din meniu și iconițele:

```
rm ~/.local/share/applications/io.github.ThinkRoot99.Lanruj.desktop
rm ~/.local/share/icons/hicolor/scalable/apps/io.github.ThinkRoot99.Lanruj.svg
rm ~/.local/share/icons/hicolor/symbolic/apps/io.github.ThinkRoot99.Lanruj-symbolic.svg
```

Jurnalul rămâne în `~/.lanruj`, iar copiile de siguranță în `~/Documente/Lanruj - copii`, până le ștergi tu.

Mai multe: [depozitul Flatpak, pe larg](https://lanruj.thinkopen.ro/lang/ro/stiri/depozitul-flatpak.html).
