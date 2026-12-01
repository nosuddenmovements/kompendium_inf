cp – kopiuje pliki i katalogi

---
```bash
cp [OPCJA]... [ŹRÓDŁO]... [CEL]
```

---

>[!abstract] Parametry
>```bash
>-r , -R
>	# rekursywnie – kopiuje katalogi wraz z zawartością
>-a
>	# archive – zachowuje uprawnienia, czasy, linki symboliczne, itp.app 
>-v , --verbose
>	# pokazuje co jest kopiowane
>-i , --interactive
>	# pyta przed nadpisywaniem plików
>-n , --no-clobber
>	# nie nadpisuje istniejących plików (bezpieczniejsze)
>-p
>	# zachowuje atrybuty pliku (uprawnienia, właściciel, timestamp)
>-f , --force
>	# nadpisuje bez pytania (jeśli brak -i/-n)
>--preserve=all
>	#zachowuje jak najwięcej atrybutów (rozszerzone)
>```


---

>[!example]- Przykłady
>```bash
>cp plik.txt /tmp
>	# kopiowanie pliku
>cp plik.txt nowy_nazwa.txt
>	# kopiowanie i zmiana nazwy
>cp -r katalog /backup
>	# kopiowanie katalogu rekursywnie
>cp -a katalog /backup/katalog
>	# kopiowanie z zachowaniem wszystkich atrybutów
>cp -av . ../kopia_projektu
>	# szybkie zrobienie kopii obecnego katalogu
>cp -n *.jpg obrazy/
>	# kopiuj tylko jeśli nie istnieją w celu
>cp -i important.txt /mnt/usb/
>	# z potwierdzeniem przed nadpisaniem
>```

---
%%[[Katalogi i pliki]]%%