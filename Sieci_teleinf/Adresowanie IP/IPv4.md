---
title: IPv4
aliases:
tags:
  - level/beginner
  - ipv4
draft: false
---

# Wstęp do IPv4
---
Aby była możliwa komunikacja w protokole IP, każdy host lub interfejs (fizyczny lub logiczny) musi mieć unikalny identyfikator, który pozwoli na poprawną identyfikacje i przesyłanie pakietów w sieci tak by dotarły do odpowiedniego hosta. 

Adres IP w wersji 4 (IPv4) to 32-bitowa liczba, która zapisywana jest przy pomocy czterech liczb dziesiętnych o długości 8-bitów (**Oktetów**) oddzielonych kropkami. Jego zapis dziesiętny służy wyłącznie do lepszej interpretacji przez człowieka, komputer operuje na zapisie binarnym takiego adresu
#### Przykład adresu IP

$$
{\Large
\begin{gathered}
\text{Zapis binarny:} \quad 11000000.10101000.01100100.00000001 \\
\text{Zapis dziesiętny:} \quad 192.168.100.1
\end{gathered}
}
$$

Maksymalna wartość w zapisie dziesiętnym jednego oktetu to 255, w zapisie binarnym jest to osiem jedynek.
# Adresy i maski, CIDR
---
Typy adresów:
- adres sieciowy (*network address*) - adres, który określa całą sieć
- adres rozgłoszeniowy *(broadcast address*) - specjalny adres używany w celu wysyłania danych do wszystkich hostów w określonej sieci
- adres hosta (interfejsu urządzenia końcowego) - adres przyporządkowany urządzeniu końcowemu pracującemu w sieci

W każdym adresie IP, pewna część bitów (liczona od lewej strony), reprezentuje adres sieci, reszta natomiast stanowi adres konkretnego hosta. Jest to logiczne ponieważ pakiet najpierw musi trafić do właściwej sieci, dopiero potem trafia do konkretnego hosta.

Aby móc poprawnie rozróżniać adresy sieci od hostów wykorzystywana jest **maska podsieci**. Maska określa adres podsieci oraz możliwą ilość adresów hostów.  

Tak jak zwykły adres IPv4 jest zapisana jako liczba 32-bitowa podzielona na cztery oktety. W postaci binarnej ma postać ciągu jedynek i zer (od lewej do prawej). 

#### Przykład maski podsieci
$$
{\Large
\begin{gathered}
\text{Zapis binarny:} \quad 11111111.11111111.11111111.00000000 \\
\text{Zapis dziesiętny:} \quad 255.255.255.0
\end{gathered}
}
$$

Maska może też być zapisana w formacie CIDR (*Classless Inter-Domain Routing*), gdzie liczba po ukośniku (slashu) `/` wskazuje na ilość jedynek. Dla powyższego przykładu zapis w formacie CIDR: `/24`. Wskazuje to, że pierwsze 24 bity (od lewej strony) są zarezerwowane dla adresu podsieci.

## Dlaczego ciąg jedynek i zer?

Dla adresu IP: 192.168.1.100 załóżmy, że maska będzie nieciągła w postaci:
$$\large \begin{gathered}
11111111.11111111.00000000.11111111 \\
255.255.0.255 \end{gathered}
$$

Aby otrzymać adres sieci wykonujemy operację logiczną AND na adresie hosta i maski w zapisie binarnym:
$${\Large
\begin{aligned}
\text{Adres hosta:} \quad 11000000.10101000.00000001.01100100 \\
\text{Maska:} \quad 11111111.11111111.00000000.11111111 \\
\text{AND:} \quad 11000000.10101000.00000000.01100100 \\
\Uparrow 192.168.0.100
\end{aligned}
}$$

W takim przypadku nie da się jednoznacznie stwierdzić gdzie znajduje się część hosta, a gdzie sieci. Dodatkowo taki zapis nie pozwala na CIDR.

# Obliczanie adresów 
---
Zadaniem będzie obliczenie adresu podsieci, broadcast i zakres adresów hostów na podstawie adresu hosta i maski.


# Klasy adresów
---
Adresy IPv4 dzielą się na pięć klas

| Klasa | Zakres adresów              | Domyślna maska       |
| ----- | --------------------------- | -------------------- |
| A     | 1.0.0.0 - 127.255.255.255   | 255.0.0.0 (/8)       |
| B     | 128.0.0.0 - 191.255.255.255 | 255.255.0.0 (/16)    |
| C     | 192.0.0.0 - 223.255.255.255 | 255.255.255.0 (/24)  |
| D     | 224.0.0.0 - 239.255.255.255 | brak (muticast)      |
| E     | 240.0.0.0 - 255.255.255.255 | brak (zarezerwowane) |
Podział na sztywne klasy wyszedł z użycia już w latach 90. wraz z wprowadzeniem mechanizmów [[IPv4#Adresy i maski, CIDR|CIDR (Classless Inter-Domain Routing)]] oraz [[IPv4_Subnetting|VLSM]]. Dzisiaj adresy IPv4 nie są już restrykcyjnie przypisane do konkretnych klas - maskę podsieci można dobierać elastycznie niezależnie od wartości pierwszego oktetu.

## Przydział adresów



# Wildcard mask
---
# Sources IPv4:
---
https://netbe.pl/adresowanie-ipv4-budowa-adresow-obliczenia-podzial-na-podsieci/
https://pl.wikipedia.org/wiki/Protok%C3%B3%C5%82_internetowy
https://pl.wikipedia.org/wiki/IPv4#Adres_IP
https://www.youtube.com/watch?v=2TZCfTgopeg