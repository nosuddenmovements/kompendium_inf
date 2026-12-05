---
title: Operacje na plikach
tags:
  - linux
  - level/beginner
draft: false
---
Ta notatka opisuje polecenia do poruszania się po systemie plików oraz tworzenia, kopiowania, przenoszenia i usuwania plików. To fundament, bez którego nie da się skonfigurować żadnej usługi.

## Pojęcia
---
**Katalog roboczy** (_working directory_) - katalog, w którym aktualnie „jesteś”. Polecenia bez podanej ścieżki działają właśnie w nim. Zwykle jest widoczny w znaku zachęty, np. `user@serwer:~/projekty$`.

**Ścieżka bezwzględna** - zaczyna się od `/` (katalogu głównego) i działa niezależnie od tego, gdzie jesteś, np. `/etc/ssh/sshd_config`.

**Ścieżka względna** - liczona od katalogu roboczego, np. `projekty/notatki.txt`.

Symbole specjalne w ścieżkach:

| Symbol | Znaczenie                                     |
| ------ | --------------------------------------------- |
| `/`    | katalog główny (_root_) systemu plików        |
| `.`    | bieżący katalog                               |
| `..`   | katalog nadrzędny (jeden poziom wyżej)        |
| `~`    | katalog domowy użytkownika (np. `/home/user`) |
| `-`    | poprzedni katalog (tylko w `cd -`)            |

**Pliki ukryte** - nazwy zaczynające się od kropki, np. `.bashrc`, `.ssh/`. Nie są wyświetlane przez `ls` bez opcji `-a`.

> [!tip] Wielkość liter ma znaczenie `Plik.txt`, `plik.txt` i `PLIK.txt` to w Linuksie trzy różne pliki.

## Położenie w strukturze plików - `pwd`, `ls`
---

| Polecenie | Co robi                                                                |
| --------- | ---------------------------------------------------------------------- |
| `pwd`     | wyświetla pełną ścieżkę katalogu roboczego (_print working directory_) |
| `ls`      | wyświetla zawartość katalogu                                           |

Najważniejsze opcje `ls`:

|Opcja|Działanie|
|---|---|
|`-l`|format długi: uprawnienia, właściciel, rozmiar, data modyfikacji|
|`-a`|pokazuje również pliki ukryte|
|`-h`|rozmiary w czytelnej formie (K, M, G) — razem z `-l`|
|`-R`|wyświetla zawartość podkatalogów rekursywnie|
|`-t`|sortuje według daty modyfikacji (najnowsze pierwsze)|

```bash
ls -lah /etc        
	# wszystkie pliki w /etc, format długi, czytelne rozmiary
```

> [!info]- Jak czytać wynik `ls -l`
> 
> ```
> -rw-r--r-- 1 user user 2048 Dec  2 21:30 notatki.txt
> drwxr-xr-x 2 user user 4096 Dec  2 21:31 projekty
> ```
> 
> Pierwszy znak to typ: `-` plik, `d` katalog, `l` dowiązanie symboliczne. Kolejne 9 znaków to uprawnienia (opisane w [[Uprawnienia plików]]), dalej: liczba dowiązań, właściciel, grupa, rozmiar w bajtach, data modyfikacji i nazwa.

## Poruszanie się po katalogach - `cd`
---
`cd` (_change directory_) zmienia katalog roboczy.

```bash
cd /etc/ssh     # ścieżka bezwzględna
cd projekty     # ścieżka względna - podkatalog bieżącego katalogu
cd ..           # jeden poziom wyżej
cd ../..        # dwa poziomy wyżej
cd              # katalog domowy (to samo co cd ~)
cd ~/projekty   # katalog projekty w katalogu domowym
cd -            # powrót do poprzedniego katalogu
cd /            # katalog główny
```

> [!tip] `Tab` uzupełnia nazwy katalogów i plików. Dwukrotne `Tab` pokazuje wszystkie pasujące możliwości.

## Tworzenie plików i katalogów - `mkdir`, `touch`
---

| Polecenie | Co robi                                                                  |
| --------- | ------------------------------------------------------------------------ |
| `mkdir`   | tworzy katalog                                                           |
| `touch`   | tworzy pusty plik; jeśli plik istnieje aktualizuje jego datę modyfikacji |
 
 Najważniejsze opcje `mkdir`:

|Opcja|Działanie|
|---|---|
|`-p`|tworzy brakujące katalogi nadrzędne; nie zgłasza błędu, gdy katalog istnieje|
|`-m 750`|od razu nadaje uprawnienia (jak w `chmod`)|
|`-v`|wyświetla komunikat dla każdego utworzonego katalogu|

```bash
mkdir backup                    # jeden katalog
mkdir -p /srv/www/strona/img    # cała ścieżka naraz
mkdir -p /srv/samba/{public,private}   # kilka katalogów jednym poleceniem
touch index.html style.css      # dwa puste pliki
```

> [!info]- Nawiasy klamrowe {}
> Nawiasy klamrowe pozwalają podać kilka nazw w jednym poleceniu. Powłoka (bash) rozwija zapis {a,b,c}, zanim polecenie zostanie uruchomione. Dlatego wpisanie mkdir /srv/{a,b} daje dokładnie ten sam efekt, co wpisanie mkdir /srv/a /srv/b.

## Kopiowanie i przenoszenie - `cp`, `mv`
---

|Polecenie|Co robi|
|---|---|
|`cp`|kopiuje pliki i katalogi|
|`mv`|przenosi pliki i katalogi; w tym samym katalogu **zmienia nazwę**|

Składnia obu poleceń: `polecenie [OPCJE] ŹRÓDŁO... CEL`. Jeśli celem jest istniejący katalog, pliki trafiają do jego środka.

Najważniejsze opcje:

| Opcja | `cp`                                                                    | `mv`                       |
| ----- | ----------------------------------------------------------------------- | -------------------------- |
| `-r`  | kopiuje katalogi z zawartością (wymagane dla katalogów)                 | (niepotrzebne)             |
| `-a`  | kopia „archiwalna”: rekursywnie, z uprawnieniami, właścicielem i datami | -                          |
| `-i`  | pyta przed nadpisaniem                                                  | pyta przed nadpisaniem     |
| `-n`  | nigdy nie nadpisuje istniejących plików                                 | nigdy nie nadpisuje        |
| `-v`  | wyświetla, co jest robione                                              | wyświetla, co jest robione |

```bash
cp plik.txt /tmp/                       # kopia do innego katalogu
cp plik.txt plik.bak                    # kopia pod nową nazwą
cp -r projekty /backup/                 # kopia katalogu z zawartością
cp -a /etc/ssh /backup/ssh              # kopia z zachowaniem uprawnień i dat
mv raport.txt dokumenty/                # przeniesienie
mv stara_nazwa.txt nowa_nazwa.txt       # zmiana nazwy
```

> [!tip] Kopia zapasowa przed edycją konfiguracji. Zanim zmienisz plik konfiguracyjny, zrób jego kopię:
> 
> ```bash
> sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
> ```
> 
> Jeśli coś pójdzie nie tak, wystarczy przywrócić plik `.bak`.

## Usuwanie - `rm`, `rmdir`
---

|Polecenie|Co robi|
|---|---|
|`rmdir`|usuwa katalog, ale tylko pusty|
|`rm`|usuwa pliki; z `-r` również katalogi z zawartością|

Najważniejsze opcje `rm`:

|Opcja|Działanie|
|---|---|
|`-r`|usuwa katalogi rekursywnie, razem z zawartością|
|`-i`|pyta o potwierdzenie przy każdym pliku|
|`-I`|pyta raz — przy usuwaniu więcej niż 3 plików lub rekursywnie|
|`-f`|nie pyta i nie zgłasza błędu przy nieistniejących plikach|
|`-v`|wyświetla usuwane pliki|

```bash
rm plik.txt             # usuwa plik
rm -i *.log             # usuwa pliki .log, pytając o każdy
rm -r stary_projekt     # usuwa katalog z zawartością
rmdir pusty_katalog     # usuwa pusty katalog
```

> [!warning] Usunięte pliki znikają od razu i zwykle nie da się ich odzyskać. Szczególnie ostrożnie z `rm -rf` - zwłaszcza z `sudo`, ze zmiennymi w ścieżce i ze spacją w złym miejscu (`rm -rf / tmp/x` usuwa `/` oraz `tmp/x`).

## Dowiązania - `ln`

Dowiązanie (_link_) to wskaźnik na inny plik, coś jak skrót w Windowsie.

|Rodzaj|Polecenie|Cechy|
|---|---|---|
|symboliczne (_symlink_, miękkie)|`ln -s CEL NAZWA_DOWIĄZANIA`|wskazuje ścieżkę; może wskazywać katalog i inny dysk; przestaje działać po usunięciu celu|
|twarde (_hard link_)|`ln CEL NAZWA_DOWIĄZANIA`|druga nazwa tych samych danych; tylko pliki i tylko w obrębie jednego systemu plików|

```bash
ln -s /etc/apache2/sites-available/strona.conf /etc/apache2/sites-enabled/strona.conf
ls -l /etc/apache2/sites-enabled/   # strzałka -> pokazuje, dokąd prowadzi dowiązanie
```
## Symbole wieloznaczne
---
Powłoka rozwija poniższe wzorce na pasujące nazwy plików (_globbing_). Działają z każdym poleceniem z tej notatki.

|Wzorzec|Pasuje do|Przykład|
|---|---|---|
|`*`|dowolnego ciągu znaków (także pustego)|`ls *.conf` — wszystkie pliki `.conf`|
|`?`|dokładnie jednego znaku|`ls plik?.txt` — `plik1.txt`, `plikA.txt`|
|`[abc]`|jednego znaku z podanych|`ls log[12].txt` — `log1.txt`, `log2.txt`|

## Typowe błędy
---

| Komunikat / sytuacja                               | Przyczyna i rozwiązanie                                                                           |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `No such file or directory`                        | literówka, zła wielkość liter albo ścieżka względna z innego katalogu; sprawdź `pwd` i użyj `Tab` |
| `cp: -r not specified; omitting directory`         | kopiowanie katalogu bez opcji `-r`                                                                |
| `rm: cannot remove 'x': Is a directory`            | `rm` bez `-r` nie usuwa katalogów                                                                 |
| `rmdir: failed to remove 'x': Directory not empty` | `rmdir` usuwa tylko puste katalogi; użyj `rm -r`                                                  |
| `Permission denied`                                | brak uprawnień; sprawdź uprawnienia `ls -l` lub użyj `sudo` (patrz [[sudo i root]])               |
| nazwa ze spacją dzieli się na dwa argumenty        | ujmij nazwę w cudzysłów: `cd "Moje pliki"` albo użyj `\`: `cd Moje\ pliki`                        |

---

← [[System plików]] | [[Praca z tekstem]] →