cp – kopiuje pliki i katalogi (copy)

---
```bash
cp [OPCJA]... ŹRÓDŁO... CEL
```

---
>[!Abstract] Parametry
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
>	# zachowuje jak najwięcej atrybutów (rozszerzone)
>```

---
%%[[Katalogi i pliki]]%%