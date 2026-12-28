---
title: Podział na podsieci
aliases:
  - Subnetting
  - Podsieci
  - VLSM
  - Sumaryzacja
tags:
  - ipv4
  - level/intermediate
draft: false
---
**Podział na podsieci** (*subnetting*) to dzielenie jednej sieci IP na kilka mniejszych, niezależnych sieci. Notatka zakłada znajomość budowy adresu, maski i obliczania adresu sieci - opisano je w [[IPv4]].

Po co dzieli się sieci:
- **organizacja** - osobna podsieć dla każdego działu, piętra lub rodzaju urządzeń (komputery, drukarki, kamery, goście),
- **bezpieczeństwo** - ruch między podsieciami przechodzi przez router lub zaporę, gdzie można go kontrolować,
- **mniej ruchu rozgłoszeniowego** - rozgłoszenia obejmują tylko własną podsieć,
- **oszczędność adresów** - każda sieć dostaje tyle adresów, ile potrzebuje.
 
W praktyce podsieci najczęściej idą w parze z [[VLAN|VLAN-ami]]: każdy VLAN to osobna podsieć.

## Zasada podziału
---
Podział polega na **pożyczeniu bitów z części hosta** i dołączeniu ich do części sieci. Maska staje się dłuższa, a każda kombinacja pożyczonych bitów oznacza inną podsieć.
 
```
Sieć 192.168.1.0/24:   sieć (24 bity)                     | host (8 bitów)
                       11000000.10101000.00000001.        | 00000000
 
Po podziale na /26:    sieć (24 bity)                     | podsieć | host
                       11000000.10101000.00000001.        | 00      | 000000
                                                            01        → 4 podsieci
                                                            10
                                                            11
```
 
Dwa wzory, na których opiera się każde zadanie:
 
$$\text{liczba podsieci} = 2^{n} \qquad \text{liczba hostów w podsieci} = 2^{h} - 2$$
 
gdzie $n$ to liczba pożyczonych bitów, a $h$ - liczba bitów, które zostały dla hosta.
 
| Pożyczone bity (n) | Podsieci | Maska     | Bity hosta (h) | Hostów w podsieci |
| ------------------ | -------- | --------- | -------------- | ----------------- |
| 1                  | 2        | `/25`     | 7              | 126               |
| 2                  | 4        | `/26`     | 6              | 62                |
| 3                  | 8        | `/27`     | 5              | 30                |
| 4                  | 16       | `/28`     | 4              | 14                |
| 5                  | 32       | `/29`     | 3              | 6                 |
| 6                  | 64       | `/30`     | 2              | 2                 |
 
Każdy pożyczony bit **podwaja liczbę podsieci** i **zmniejsza mniej więcej o połowę liczbę hostów** w każdej z nich.
 
Potęgi dwójki, które warto znać na pamięć:
 
| 2¹ | 2² | 2³ | 2⁴ | 2⁵ | 2⁶ | 2⁷  | 2⁸  | 2⁹  | 2¹⁰  | 2¹¹  | 2¹²  |
| -- | -- | -- | -- | -- | -- | --- | --- | --- | ---- | ---- | ---- |
| 2  | 4  | 8  | 16 | 32 | 64 | 128 | 256 | 512 | 1024 | 2048 | 4096 |
## Podział na równe podsieci
---
Metoda krok po kroku:
 
1. **Ile bitów potrzeba** - najmniejsze $n$, dla którego $2^n$ ≥ liczba potrzebnych podsieci, albo najmniejsze $h$, dla którego $2^h - 2$ ≥ liczba potrzebnych hostów.
2. **Nowa maska** - stary prefiks + $n$ (albo 32 − $h$).
3. **Rozmiar bloku** - 256 − wartość „interesującego” oktetu nowej maski (zobacz [[IPv4#Metoda szybka - rozmiar bloku|metodę rozmiaru bloku]]).
4. **Wypisanie podsieci** - kolejne adresy sieci rosną o rozmiar bloku. Dla każdej: adres sieci, pierwszy i ostatni host, adres rozgłoszeniowy (następny adres sieci − 1).

### Przykład 1 - podział na określoną liczbę podsieci
 
>[!example] Podziel sieć 192.168.1.0/24 na 4 równe podsieci.
>1. 2² = 4 → pożyczamy **2 bity**.
>2. Nowa maska: /24 + 2 = **/26** (255.255.255.192).
>3. Rozmiar bloku: 256 − 192 = **64**. Hostów w podsieci: 2⁶ − 2 = **62**.
>4. Podsieci:
>
>| Nr | Adres sieci       | Pierwszy host   | Ostatni host    | Adres rozgłoszeniowy |
>| -- | ----------------- | --------------- | --------------- | -------------------- |
>| 1  | 192.168.1.0/26    | 192.168.1.1     | 192.168.1.62    | 192.168.1.63         |
>| 2  | 192.168.1.64/26   | 192.168.1.65    | 192.168.1.126   | 192.168.1.127        |
>| 3  | 192.168.1.128/26  | 192.168.1.129   | 192.168.1.190   | 192.168.1.191        |
>| 4  | 192.168.1.192/26  | 192.168.1.193   | 192.168.1.254   | 192.168.1.255        |
 
### Przykład 2 - podział według liczby hostów
 
>[!example] Z sieci 192.168.10.0/24 utwórz podsieci, z których każda pomieści co najmniej 25 hostów. Ile ich powstanie?
>1. 2⁴ − 2 = 14 to za mało, 2⁵ − 2 = 30 wystarczy → zostawiamy **5 bitów hosta**.
>2. Nowa maska: 32 − 5 = **/27** (255.255.255.224). Pożyczone bity: 27 − 24 = 3.
>3. Liczba podsieci: 2³ = **8**. Rozmiar bloku: 256 − 224 = **32**.
>4. Podsieci: 192.168.10.**0**, .**32**, .**64**, .**96**, .**128**, .**160**, .**192**, .**224** (wszystkie /27).
>
>| Nr | Adres sieci        | Zakres hostów                     | Adres rozgłoszeniowy |
>| -- | ------------------ | --------------------------------- | -------------------- |
>| 1  | 192.168.10.0/27    | 192.168.10.1 - 192.168.10.30      | 192.168.10.31        |
>| 2  | 192.168.10.32/27   | 192.168.10.33 - 192.168.10.62     | 192.168.10.63        |
>| 3  | 192.168.10.64/27   | 192.168.10.65 - 192.168.10.94     | 192.168.10.95        |
>| …  | …                  | …                                 | …                    |
>| 8  | 192.168.10.224/27  | 192.168.10.225 - 192.168.10.254   | 192.168.10.255       |

### Przykład 3 - podział w trzecim oktecie
 
>[!example] Podziel sieć 172.16.0.0/16 na 50 podsieci. Podaj pierwszą, drugą, ostatnią i 15. podsieć.
>1. 2⁵ = 32 to za mało, 2⁶ = 64 wystarczy → pożyczamy **6 bitów**.
>2. Nowa maska: /16 + 6 = **/22** (255.255.**252**.0). Powstaje 64 podsieci - 14 zostanie w zapasie.
>3. Interesujący jest **trzeci** oktet: rozmiar bloku 256 − 252 = **4**. Bity hosta: 32 − 22 = 10 → 2¹⁰ − 2 = **1022** hosty.
>4. Adresy sieci rosną o 4 w trzecim oktecie: 172.16.**0**.0, 172.16.**4**.0, 172.16.**8**.0, ...
>
>| Podsieć | Adres sieci       | Zakres hostów                     | Adres rozgłoszeniowy |
>| ------- | ----------------- | --------------------------------- | -------------------- |
>| 1.      | 172.16.0.0/22     | 172.16.0.1 - 172.16.3.254         | 172.16.3.255         |
>| 2.      | 172.16.4.0/22     | 172.16.4.1 - 172.16.7.254         | 172.16.7.255         |
>| 15.     | 172.16.56.0/22    | 172.16.56.1 - 172.16.59.254       | 172.16.59.255        |
>| 64.     | 172.16.252.0/22   | 172.16.252.1 - 172.16.255.254     | 172.16.255.255       |
>
>**15. podsieć:** podsieci numeruje się od 0, więc 15. podsieć ma numer 14 → 14 × 4 = **56** w trzecim oktecie.
>
>Gdy blok przypada na trzeci oktet, adres rozgłoszeniowy kończy się na `.255`, a zakres hostów obejmuje kilka wartości trzeciego oktetu (np. od 172.16.0.1 do 172.16.3.254).

## VLSM - podsieci o różnych rozmiarach
---
Przy podziale na równe podsieci wszystkie mają ten sam rozmiar, dopasowany do największej potrzeby - mniejsze podsieci marnują adresy. **VLSM** (*Variable Length Subnet Mask* - maska o zmiennej długości) pozwala nadać każdej podsieci inną maskę, dopasowaną do jej rzeczywistych potrzeb.
 
Metoda:
1. **Uporządkuj** potrzeby od **największej** do najmniejszej.
2. Dla każdej potrzeby dobierz maskę (najmniejsze $h$, dla którego $2^h − 2$ ≥ liczba hostów).
3. Przydzielaj podsieci **kolejno od początku** wolnej przestrzeni - każda następna zaczyna się zaraz po adresie rozgłoszeniowym poprzedniej.
 
>[!attention] Dlaczego od największej
>Adres sieci musi być wielokrotnością rozmiaru jej bloku - np. podsieć /26 może zaczynać się tylko od .0, .64, .128 lub .192. Przydzielanie od największej podsieci gwarantuje, że każda kolejna zaczyna się w poprawnym miejscu i między podsieciami nie powstają dziury.

### Przykład 4 - VLSM
 
>[!example] Zaplanuj adresację z sieci 192.168.50.0/24 dla: działu A - 100 hostów, działu B - 50, działu C - 25, działu D - 10 oraz dwóch połączeń punkt-punkt między routerami.
>Podział na równe podsieci jest tu niemożliwy: dział A wymaga /25, a z /24 powstałyby tylko dwie takie podsieci - za mało dla czterech działów i dwóch łączy. VLSM:
>
>| Podsieć | Hostów potrzeba | Maska | Hostów w podsieci | Adres sieci        | Zakres hostów                    | Adres rozgłoszeniowy |
>| ------- | --------------- | ----- | ----------------- | ------------------ | -------------------------------- | -------------------- |
>| A       | 100             | /25   | 126               | 192.168.50.0       | .1 - .126                        | .127                 |
>| B       | 50              | /26   | 62                | 192.168.50.128     | .129 - .190                      | .191                 |
>| C       | 25              | /27   | 30                | 192.168.50.192     | .193 - .222                      | .223                 |
>| D       | 10              | /28   | 14                | 192.168.50.224     | .225 - .238                      | .239                 |
>| łącze 1 | 2               | /30   | 2                 | 192.168.50.240     | .241 - .242                      | .243                 |
>| łącze 2 | 2               | /30   | 2                 | 192.168.50.244     | .245 - .246                      | .247                 |
>
>Wolne pozostają adresy 192.168.50.248 - .255 - np. na kolejne łącza.
>
>```
>0          128        192   224  240 248 255
>|    A /25   |  B /26  |C/27|D/28|łł|wolne|
>```
 
## Połączenia punkt-punkt i podsieci specjalne
---
Łącze między dwoma routerami potrzebuje tylko dwóch adresów - po jednym na każdy koniec.
 
| Maska | Adresów | Hostów | Zastosowanie                                                                                                                               |
| ----- | ------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `/30` | 4       | 2      | tradycyjne łącze punkt-punkt: adres sieci, dwa adresy routerów, adres rozgłoszeniowy                                                       |
| `/31` | 2       | 2      | łącze punkt-punkt bez adresu sieci i rozgłoszeniowego (RFC 3021) - oba adresy przypisuje się routerom; połowa adresów w porównaniu z `/30` |
| `/32` | 1       | 1      | pojedynczy host: interfejs loopback routera (np. jako [[OSPF\|Router ID]]), trasa do jednego hosta                                         |
 
>[!example] Łącza punkt-punkt z /31
>Z jednej podsieci /29 (8 adresów) powstają dwa łącza /30 albo cztery łącza /31:
>- `/30`: 10.0.0.0/30 (routery .1 i .2), 10.0.0.4/30 (routery .5 i .6)
>- `/31`: 10.0.0.0/31 (routery .0 i .1), 10.0.0.2/31, 10.0.0.4/31, 10.0.0.6/31
>
>W `/31` adresy kończące się na .0 i .1 są zwykłymi adresami routerów - nie ma adresu sieci ani rozgłoszeniowego.
 
## Sumaryzacja
---
**Sumaryzacja** (agregacja tras, *supernetting*) to odwrotność podziału: kilka sąsiednich sieci zapisuje się jako jedną większą, ze **skróconą** maską. Router może wtedy ogłaszać jedną trasę zamiast kilku, co zmniejsza [[Routing|tablice routingu]].
 
Metoda: zapisz binarnie oktet, w którym sieci się różnią, i znajdź **wspólne bity od lewej**. Ich liczba (razem z poprzednimi oktetami) to nowa maska.
 
>[!example] Zsumaryzuj sieci 192.168.0.0/24, 192.168.1.0/24, 192.168.2.0/24 i 192.168.3.0/24.
>Sieci różnią się w trzecim oktecie:
>```
>0 = 000000|00
>1 = 000000|01
>2 = 000000|10
>3 = 000000|11
>    ^^^^^^ - 6 wspólnych bitów
>```
>Wspólne są pierwsze 2 oktety (16 bitów) i 6 bitów trzeciego: 16 + 6 = 22 → **192.168.0.0/22**.
 
Sumaryzacja daje dokładny wynik tylko wtedy, gdy sieci są **sąsiednie**, jest ich **potęga dwójki** (2, 4, 8...) i pierwsza zaczyna się od wielokrotności ich liczby. Sieci 192.168.1.0 - 192.168.4.0 (/24) nie dadzą się zapisać jedną trasą: najmniejsza obejmująca je wszystkie, 192.168.0.0/21, zawiera też sieci 192.168.0.0 oraz 192.168.5.0 - 192.168.7.0, które mogą znajdować się gdzie indziej.
 
## Zastosowania
---
 
| Zastosowanie                                         | Typowa maska     | Hostów      |
| ---------------------------------------------------- | ---------------- | ----------- |
| sieć biurowa, dział, VLAN użytkowników               | `/24`            | 254         |
| duża sieć Wi-Fi (np. szkoła, hotel)                  | `/22` - `/23`    | 1022 - 510  |
| mały dział, segment serwerów, strefa DMZ             | `/27` - `/28`    | 30 - 14     |
| urządzenia sieciowe w VLAN-ie zarządzania            | `/27` - `/29`    | 30 - 6      |
| łącze punkt-punkt między routerami                   | `/30` lub `/31`  | 2           |
| interfejs loopback routera                           | `/32`            | 1           |
 
Przy planowaniu warto zostawić **zapas** - podsieć dobraną „na styk” trzeba będzie zmieniać przy pierwszym nowym urządzeniu. Należy też pamiętać, że jeden adres w każdej podsieci zajmuje brama (router).
 
## Zadania
---
Rozwiązania są ukryte - kliknij, aby je rozwinąć.
 
**Zadanie 1.** Podziel sieć 192.168.5.0/24 na 8 równych podsieci. Podaj maskę, liczbę hostów w podsieci i dane trzeciej podsieci.
 
>[!success]- Rozwiązanie
>2³ = 8 → 3 bity → **/27** (255.255.255.224), **30** hostów, blok 32.
>Trzecia podsieć: **192.168.5.64/27**, hosty .65 - .94, adres rozgłoszeniowy .95.
 
**Zadanie 2.** Host ma adres 10.1.1.130/26. Podaj adres sieci, adres rozgłoszeniowy i zakres hostów.
 
>[!success]- Rozwiązanie
>/26 → blok 64 w czwartym oktecie: 0, 64, **128**, 192. 130 mieści się w 128 - 191.
>Sieć **10.1.1.128**, rozgłoszeniowy **10.1.1.191**, hosty **10.1.1.129 - 10.1.1.190**.
 
**Zadanie 3.** Z sieci 192.168.20.0/24 utwórz podsieci po co najmniej 60 hostów. Podaj maskę i liczbę podsieci.
 
>[!success]- Rozwiązanie
>2⁶ − 2 = 62 ≥ 60 → 6 bitów hosta → **/26** (255.255.255.192). Pożyczone bity: 2 → **4** podsieci.
 
**Zadanie 4.** Czy hosty 192.168.1.70/27 i 192.168.1.97/27 są w tej samej podsieci?
 
>[!success]- Rozwiązanie
>/27 → blok 32: podsieci .64 - .95 i .96 - .127. Host .70 należy do **192.168.1.64/27**, a .97 do **192.168.1.96/27** - **nie**, to różne podsieci. Do komunikacji potrzebują routera.
 
**Zadanie 5.** Sieć 172.16.0.0/16 trzeba podzielić na 100 podsieci. Podaj maskę, liczbę hostów i dane 5. podsieci.
 
>[!success]- Rozwiązanie
>2⁶ = 64 za mało, 2⁷ = 128 → 7 bitów → **/23** (255.255.254.0). Hostów: 2⁹ − 2 = **510**. Blok 2 w trzecim oktecie.
>5. podsieć (numer 4): 4 × 2 = 8 → **172.16.8.0/23**, hosty 172.16.8.1 - 172.16.9.254, rozgłoszeniowy **172.16.9.255**.
 
**Zadanie 6.** Host ma adres 172.20.45.200/21. Podaj adres sieci, adres rozgłoszeniowy, zakres i liczbę hostów.
 
>[!success]- Rozwiązanie
>/21 = 255.255.**248**.0 → blok 8 w trzecim oktecie: ..., 32, **40**, 48, ... 45 mieści się w 40 - 47.
>Sieć **172.20.40.0**, rozgłoszeniowy **172.20.47.255**, hosty **172.20.40.1 - 172.20.47.254**, czyli 2¹¹ − 2 = **2046**.
 
**Zadanie 7.** Host ma adres 192.168.100.77 i maskę 255.255.255.240. Która to podsieć sieci 192.168.100.0/24 (licząc od 1)?
 
>[!success]- Rozwiązanie
>255.255.255.240 = /28 → blok 16: 0, 16, 32, 48, **64**, 80... 77 mieści się w 64 - 79.
>64 / 16 = 4 → podsieć o numerze 4, czyli **piąta**: 192.168.100.64/28 (hosty .65 - .78, rozgłoszeniowy .79).
 
**Zadanie 8.** Ile łączy punkt-punkt można utworzyć z sieci 192.168.200.0/24, używając masek /30? A ile przy /31?
 
>[!success]- Rozwiązanie
>/30 to 4 adresy: 256 / 4 = **64** łącza. /31 to 2 adresy: 256 / 2 = **128** łączy.
 
**Zadanie 9.** Zaplanuj metodą VLSM adresację z sieci 10.0.0.0/24 dla: LAN1 - 60 hostów, LAN2 - 28, LAN3 - 12 oraz trzech łączy punkt-punkt (/30).
 
>[!success]- Rozwiązanie
>| Podsieć  | Maska | Adres sieci   | Zakres hostów           | Rozgłoszeniowy |
>| -------- | ----- | ------------- | ----------------------- | -------------- |
>| LAN1 (60) | /26  | 10.0.0.0      | 10.0.0.1 - 10.0.0.62    | 10.0.0.63      |
>| LAN2 (28) | /27  | 10.0.0.64     | 10.0.0.65 - 10.0.0.94   | 10.0.0.95      |
>| LAN3 (12) | /28  | 10.0.0.96     | 10.0.0.97 - 10.0.0.110  | 10.0.0.111     |
>| łącze 1  | /30   | 10.0.0.112    | 10.0.0.113 - 10.0.0.114 | 10.0.0.115     |
>| łącze 2  | /30   | 10.0.0.116    | 10.0.0.117 - 10.0.0.118 | 10.0.0.119     |
>| łącze 3  | /30   | 10.0.0.120    | 10.0.0.121 - 10.0.0.122 | 10.0.0.123     |
>
>LAN2 potrzebuje 28 hostów, a /27 daje 30 - mieści się, choć bez dużego zapasu.
 
**Zadanie 10.** Zsumaryzuj sieci 10.1.4.0/24, 10.1.5.0/24, 10.1.6.0/24 i 10.1.7.0/24 do jednej trasy.
 
>[!success]- Rozwiązanie
>Trzeci oktet: 4 = `000001|00`, 5 = `000001|01`, 6 = `000001|10`, 7 = `000001|11` → 6 wspólnych bitów.
>16 + 6 = 22 → **10.1.4.0/22**.
 
## Częste pomyłki
---
- **Pominięcie odjęcia 2** - podsieć /27 ma 32 adresy, ale 30 hostów, odejmujemy adres sieci i rozgłoszeniowy.
- **Zła kolejność w VLSM** - przydzielanie od najmniejszej podsieci prowadzi do podsieci zaczynających się w niedozwolonym miejscu (np. /26 od .16).
- **Adres sieci niebędący wielokrotnością bloku** - np. 192.168.1.40/27 nie jest adresem sieci (blok 32: sieci to .32 i .64), lecz adresem hosta w sieci .32.
- **Rozmiar bloku liczony w niewłaściwym oktecie** - przy masce /22 blok (4) dotyczy trzeciego oktetu, a nie czwartego.
- **Sumaryzacja niesąsiednich sieci** - trasa zbiorcza może objąć sieci, które znajdują się gdzie indziej.

## Zobacz też
---
- [[IPv4]] - adres, maska, obliczanie adresu sieci
- [[VLAN]] - każdy VLAN jako osobna podsieć
- [[Routing]] - trasowanie między podsieciami i sumaryzacja tras
 
## Źródła
---
- https://netbe.pl/adresowanie-ipv4-budowa-adresow-obliczenia-podzial-na-podsieci/
- RFC 950 - Internet Standard Subnetting Procedure: https://www.rfc-editor.org/rfc/rfc950
- RFC 3021 - Using 31-Bit Prefixes on IPv4 Point-to-Point Links: https://www.rfc-editor.org/rfc/rfc3021
- RFC 4632 - Classless Inter-domain Routing (CIDR): https://www.rfc-editor.org/rfc/rfc4632
