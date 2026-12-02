mount - dołącza system plików znaleziony na urządzeniu do drzewa katalogów. Bez argumentów wyświetla aktualnie zamontowane systemy plików. Typ systemu plików może być w większości przypadków wykryty automatycznie.

Większość operacji montowania wymaga uprawnień administratora. Aby montować dyski na stałe, niezależnie od restartów systemu, należy używać pliku /etc/mstab.

---
```bash
mount [-t typ] [-o opcje] [urządzenie] [katlog]
```
---
>[!abstract] Parametry
>```bash
>-t , --types type
>	# Określ typ systemu plików (ext4, ntfs, iso9660, vfat itp.).
>-o , --options options
>	# Opcje montowania (ro, rw, noexec, nosuid, uid, gid itp.)
>-a , --all
>	# Zamontuj wszystkie systemy plików w /etc/fstab
>-B , --bind
>	# Montowanie wiązane (montowanie katalogu w innej lokalizacji)
>-m , --mkdir
>	# Utwórz katalog punktu montowania, jeśli nie istnieje.
>-r , --read-only
>	# Montuj tylko do odczytu (odpowiednik -o ro)
>-w , --rw
>	# Montuj do odczytu i zapisu (domyślnie)
>-v , --verbose
>	# Tryb szczegółowy
>-n
>	# Zamontuj bez zapisywania do /etc/mtab
>-L label
>	# Podłącz partycję według etykiety
>-U uuid
>	# Podłącz partycję według identyfikatora UUID
>```

### -o \[opcje]
`ro`: read-only
`rw`: read-write
`noexec`:
`nosuid`:
`noatime`:
`uid/gid`:

---
%%[[Katalogi i pliki]]%%