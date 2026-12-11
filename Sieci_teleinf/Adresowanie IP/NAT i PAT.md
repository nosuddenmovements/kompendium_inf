---
title: NAT i PAT
aliases:
  - NAT
  - PAT
tags:
  - level/intermediate
  - ipv4
draft: false
---
NAT (*Network Address Translation*) - translacja adresów sieciowych - to zmiana adresów IP w nagłówkach pakietów podczas ich przechodzenia przez urządzenie pośredniczące, najczęściej router lub zaporę sieciową na granicy sieci lokalnej i Internetu. Dzięki NAT hosty z [[IPv4#Adresy publiczne i prywatne|adresami prywatnymi]], które nie są przekazywane w Internecie, mogą korzystać z Internetu za pośrednictwem adresu publicznego routera.

NAT wprowadzono przede wszystkim z powodu **wyczerpania puli publicznych adresów IPv4** - zamiast adresu publicznego dla każdego urządzenia, cała sieć domowa lub firmowa może korzystać z jednego. Docelowym rozwiązaniem problemu braku adresów jest [[IPv6]], w którym NAT nie jest potrzebny.

## Działanie
---
Router NAT ma interfejs **wewnętrzny** (*inside*), od strony sieci lokalnej, i **zewnętrzny** (*outside*), od strony Internetu. Gdy pakiet z sieci lokalnej wychodzi do Internetu, router zamienia jego prywatny adres źródłowy na swój adres publiczny i zapisuje to w **tablicy translacji**. Gdy przychodzi odpowiedź, router odnajduje wpis w tablicy i zamienia adres docelowy z powrotem na adres prywatny hosta.
 
Które adresy podlegają translacji, określa administrator - zwykle listą dopasowania (np. listą kontroli dostępu, ACL), która wskazuje sieci lub hosty wewnętrzne, np. tylko `192.168.1.0/24`. Ruch z adresów spoza listy nie jest tłumaczony.

### srcNAT i dstNAT
 
| Rodzaj      | Co zmienia            | Kierunek i zastosowanie                                                       |
| ----------- | --------------------- | ----------------------------------------------------------------------------- |
| **srcNAT** (*source NAT*) | adres (i port) **źródłowy** | ruch wychodzący - hosty z sieci lokalnej łączą się z Internetem (PAT, maskarada) |
| **dstNAT** (*destination NAT*) | adres (i port) **docelowy** | ruch przychodzący - połączenia z Internetu kierowane do serwera w sieci lokalnej (przekierowanie portów) |
 
Nazwy srcNAT i dstNAT pochodzą z zapór Linux i routerów MikroTik; w dokumentacji Cisco te same mechanizmy opisuje się terminologią *inside/outside* (zobacz [[#Terminologia]]).

## Rodzaje NAT
---
### Statyczny NAT (*Static NAT*)
 
Stałe przypisanie **jednego** adresu prywatnego do **jednego** adresu publicznego (1:1). Translacja działa w obu kierunkach, więc host jest dostępny z Internetu pod przypisanym adresem publicznym - stosuje się ją dla serwerów w sieci lokalnej, które muszą być osiągalne z zewnątrz. Wymaga osobnego adresu publicznego dla każdego takiego hosta.
 
### Dynamiczny NAT (*Dynamic NAT*)
 
Router ma **pulę** adresów publicznych. Gdy host rozpoczyna połączenie z Internetem, router przydziela mu wolny adres z puli na czas jego używania, a potem zwalnia go dla innych. To wciąż translacja 1:1 - jednocześnie z Internetu może korzystać tylko tyle hostów, ile adresów jest w puli. Gdy pula się wyczerpie, kolejne hosty nie połączą się z Internetem.
 
### PAT - translacja z portami (*NAT overload*, NAPT)
 
Najczęściej stosowany rodzaj NAT:  **wiele** hostów korzysta z **jednego** adresu publicznego. Router rozróżnia połączenia po [[Porty TCP i UDP|numerach portów]] - każdemu połączeniu przypisuje w tablicy translacji osobny port źródłowy po stronie zewnętrznej. Jeśli port źródłowy hosta jest już zajęty przez inne połączenie, router zamienia go na inny wolny.
 
```mermaid
graph LR
    PC1[PC1<br>192.168.1.10] --> R[Router <br>wewn. 192.168.1.1<br>zewn. 203.0.113.5]
    PC2[PC2<br>192.168.1.11] --> R
    R --> S[Serwer WWW<br>93.184.215.14:443]
```
 
| Wewnątrz (adres:port)  | Na zewnątrz (adres:port) | Cel                    |
| ---------------------- | ------------------------ | ---------------------- |
| 192.168.1.10:51000     | 203.0.113.5:51000        | 93.184.215.14:443      |
| 192.168.1.11:51000     | 203.0.113.5:51001        | 93.184.215.14:443      |
| 192.168.1.11:51002     | 203.0.113.5:51002        | 93.184.215.14:443      |
 
Oba komputery wybrały ten sam port źródłowy 51000, więc router zmienił port drugiego na 51001. Serwer widzi wszystkie połączenia jako pochodzące z `203.0.113.5` - odpowiedź na port 51001 router przekaże do PC2.
 
Jeden adres publiczny ma około 65 000 portów na każdy protokół (TCP, UDP), co wystarcza nawet dla dużej sieci.

### Maskarada (*masquerade*)
 
Odmiana srcNAT (PAT), w której router **sam używa bieżącego adresu interfejsu zewnętrznego** - administrator nie podaje adresu publicznego. Przydaje się, gdy dostawca Internetu przydziela routerowi adres dynamicznie (przez [[DHCP]] lub PPPoE) i adres może się zmienić. Maskaradę konfiguruje się m.in. na routerach MikroTik i w zaporach Linux.

### Przekierowanie portów (*port forwarding*)
 
Odmiana dstNAT, nazywana też statycznym PAT: połączenia przychodzące na określony port adresu publicznego router kieruje do konkretnego hosta i portu w sieci lokalnej.
 
| Z Internetu na         | Przekierowane do         | Zastosowanie                         |
| ---------------------- | ------------------------ | ------------------------------------ |
| 203.0.113.5:80         | 192.168.1.20:80          | serwer WWW w sieci lokalnej          |
| 203.0.113.5:2222       | 192.168.1.30:22          | dostęp SSH do serwera na niestandardowym porcie |
 
Przy PAT połączenia z Internetu do sieci lokalnej nie mają wpisu w tablicy translacji i są odrzucane - przekierowanie portów jest jedynym sposobem, by serwer za PAT był osiągalny z zewnątrz. Host docelowy powinien mieć stały adres (statyczny lub rezerwację DHCP), inaczej przekierowanie przestanie działać po zmianie jego adresu.
 
>[!info] Hairpin NAT
>Gdy komputer z sieci lokalnej łączy się z serwerem z tej samej sieci przez **publiczny** adres routera (np. `203.0.113.5:80`), połączenie działa tylko wtedy, gdy router obsługuje *hairpin NAT* (NAT loopback). W przeciwnym razie z Internetu serwer działa, a z sieci lokalnej - nie. Rozwiązaniem jest hairpin NAT lub wewnętrzny serwer DNS zwracający adres prywatny serwera.

## Terminologia
---
Cisco opisuje adresy w NAT czterema pojęciami. **Inside/outside** określa, czyj to adres (hosta w sieci lokalnej czy hosta zewnętrznego), a **local/global** - z której strony routera jest widoczny.
 
| Pojęcie                              | Znaczenie                                                                       | Przykład z PAT |
| ------------------------------------ | ------------------------------------------------------------------------------- | -------------- |
| **wewnętrzny lokalny** (*inside local*)   | adres hosta wewnętrznego widoczny w sieci lokalnej - zwykle prywatny, nadany ręcznie lub przez DHCP | 192.168.1.10 |
| **wewnętrzny globalny** (*inside global*) | adres, pod którym host wewnętrzny jest widoczny na zewnątrz - publiczny adres routera lub adres z puli | 203.0.113.5 |
| **zewnętrzny lokalny** (*outside local*)  | adres hosta zewnętrznego widoczny w sieci lokalnej                          | 93.184.215.14 |
| **zewnętrzny globalny** (*outside global*) | rzeczywisty adres hosta zewnętrznego, nadany przez jego właściciela        | 93.184.215.14 |
 
W typowym NAT adres hosta zewnętrznego nie jest zmieniany, więc zewnętrzny lokalny i zewnętrzny globalny są takie same. Różnią się tylko w [[#Twice NAT]].

## Twice NAT
---
Zwykły NAT zmienia adres źródłowy albo docelowy. **Twice NAT** zmienia **oba** adresy w tym samym pakiecie - działa jak połączenie srcNAT i dstNAT.
 
Stosuje się go, gdy dwie sieci używają **tej samej przestrzeni adresowej** (np. obie `192.168.1.0/24`), a muszą się ze sobą komunikować - np. po połączeniu dwóch firm. Host z jednej sieci nie może wysłać pakietu na adres, który w jego sieci oznacza kogoś innego. Dlatego hosty drugiej sieci są widoczne pod zastępczymi adresami (zewnętrznymi lokalnymi), a router zamienia je na prawdziwe.
 
>[!example] Przykład
>Host `192.168.38.56` łączy się z serwerem, który w sieci lokalnej jest widoczny pod adresem zastępczym `10.10.10.18` (zewnętrzny lokalny). Rzeczywisty adres serwera to `18.0.0.18` (zewnętrzny globalny), a host jest widoczny na zewnątrz jako `65.187.90.4` (wewnętrzny globalny).
>```mermaid
>graph LR
>	A[HOST <br> 192.168.38.56] -- src: 192.168.38.56 <br> dst: 10.10.10.18 --> B[Router NAT]
>	B -- src: 65.187.90.4 <br> dst: 18.0.0.18 --> C[Serwer <br> 18.0.0.18]
>	C -- src: 18.0.0.18 <br> dst: 65.187.90.4 --> B
>	B -- src: 10.10.10.18 <br> dst: 192.168.38.56 --> A
>```
>1. Host wysyła pakiet: źródło - **wewnętrzny lokalny** (`192.168.38.56`), cel - **zewnętrzny lokalny** (`10.10.10.18`).
>2. Router zmienia oba adresy: źródło na **wewnętrzny globalny** (`65.187.90.4`), cel na **zewnętrzny globalny** (`18.0.0.18`).
>3. Serwer odpowiada: źródło - zewnętrzny globalny, cel - wewnętrzny globalny.
>4. Router zmienia oba adresy z powrotem: źródło na zewnętrzny lokalny (`10.10.10.18`), cel na wewnętrzny lokalny (`192.168.38.56`). Host widzi odpowiedź od adresu, z którym się łączył.

## Wady NAT
---
- **Brak bezpośredniej łączności** - hosty za NAT nie są osiągalne z Internetu bez przekierowania portów. Utrudnia to uruchamianie serwerów, połączenia bezpośrednie między użytkownikami (*peer-to-peer*) i zdalny dostęp.
- **Problemy z częścią protokołów** - niektóre protokoły przesyłają adresy IP i porty wewnątrz danych, a NAT zmienia je tylko w nagłówkach. Dotyczy to m.in. FTP w trybie aktywnym oraz **SIP i VoIP**: centrala lub telefon podaje w danych swój prywatny adres, przez co połączenie zostaje zestawione, ale nie ma dźwięku w jedną lub obie strony. Routery stosują do tego moduły ALG (*Application Layer Gateway*), które poprawiają adresy w danych - choć przy SIP same bywają źródłem problemów.
- **Trudniejsza diagnostyka i identyfikacja** - wiele hostów występuje w Internecie pod jednym adresem, więc z zewnątrz nie da się ich rozróżnić.
- **Obciążenie routera** - router musi śledzić i przechowywać stan wszystkich połączeń.
 
>[!warning] NAT to nie zapora
>Przy PAT połączenia z Internetu bez wpisu w tablicy translacji są odrzucane, co przypomina działanie zapory. Jest to jednak skutek uboczny, a nie mechanizm bezpieczeństwa - NAT nie filtruje ruchu wychodzącego, nie chroni przed złośliwym oprogramowaniem w sieci lokalnej, a przekierowane porty są w pełni dostępne z Internetu. Ochronę zapewnia zapora sieciowa.

## NAT Traversal
---
**NAT traversal** to techniki pozwalające nawiązać połączenie z hostem za NAT - przede wszystkim między dwoma hostami, z których **każdy** jest za NAT. Korzystają z nich rozmowy głosowe i wideo, VoIP, gry sieciowe, aplikacje peer-to-peer i VPN.
 
| Technika                     | Działanie                                                                              |
| ---------------------------- | -------------------------------------------------------------------------------------- |
| **STUN**                     | host pyta serwer w Internecie, pod jakim publicznym adresem i portem go widzi - może podać go drugiej stronie |
| **hole punching**            | oba hosty jednocześnie wysyłają do siebie pakiety; każdy router tworzy wpis w tablicy translacji, przez który mogą przejść pakiety drugiej strony |
| **TURN**                     | gdy połączenie bezpośrednie się nie udaje, ruch przechodzi przez serwer pośredniczący (*relay*) - zawsze działa, ale obciąża serwer i zwiększa opóźnienia |
| **ICE**                      | procedura, która próbuje kolejno połączenia bezpośredniego, przez STUN i przez TURN, i wybiera najlepsze działające |
| **UPnP, NAT-PMP, PCP**       | aplikacja w sieci lokalnej prosi router o automatyczne utworzenie przekierowania portu |
 
>[!attention] UPnP
>UPnP pozwala każdemu programowi w sieci lokalnej - także złośliwemu - otworzyć port do Internetu bez wiedzy administratora. W sieciach firmowych zwykle się je wyłącza.


## NAT64
---
**NAT64** pozwala hostom mającym **tylko adresy IPv6** łączyć się z serwerami dostępnymi **tylko przez IPv4**. Router NAT64 tłumaczy pakiety IPv6 na IPv4 i z powrotem.
 
Współpracuje z **DNS64**: gdy host pyta o serwer, który ma tylko adres IPv4, DNS64 tworzy dla niego zastępczy adres IPv6 z prefiksem `64:ff9b::/96` i ostatnimi 32 bitami równymi adresowi IPv4. Host łączy się z tym adresem IPv6, a router NAT64 wyciąga z niego adres IPv4 i nawiązuje połączenie w jego imieniu.
 
NAT64 stosują m.in. operatorzy sieci komórkowych, którzy przydzielają telefonom wyłącznie adresy IPv6. Zobacz [[IPv6]].

## Carrier-Grade NAT (CGNAT)
---
**CGNAT** (nazywany też LSN - *Large Scale NAT*) to NAT po stronie dostawcy Internetu: wielu klientów korzysta z jednego adresu publicznego dostawcy. Router klienta dostaje od dostawcy adres z puli współdzielonej **`100.64.0.0/10`** (RFC 6598) lub inny niepubliczny adres, a translację na adres publiczny wykonuje dopiero urządzenie operatora.
 
Jeśli router klienta też wykonuje NAT (jak niemal zawsze), ruch przechodzi przez **dwie** translacje - z sieci domowej na adres od dostawcy i z niego na adres publiczny (tzw. NAT444).
 
Skutki dla klienta:
- **brak możliwości przekierowania portów** - klient nie ma dostępu do routera operatora, więc serwer, kamera czy zdalny dostęp do domu nie będą osiągalne z Internetu,
- **współdzielony adres** - blokada adresu przez serwis internetowy (np. za spam) dotyka wszystkich klientów korzystających z tego samego adresu; częstsze są też dodatkowe weryfikacje typu CAPTCHA.
 
>[!tip] Jak rozpoznać CGNAT
>Porównaj adres interfejsu WAN w panelu routera z adresem, który pokazują strony typu „jaki jest mój adres IP”. Jeśli są różne albo adres WAN należy do `100.64.0.0/10` lub do zakresu prywatnego - połączenie jest za CGNAT.
 
## Częste pomyłki
---
- **NAT jako zabezpieczenie sieci** - NAT nie zastępuje zapory (zobacz [[#Wady NAT]]).
- **Dynamiczny NAT a PAT** - dynamiczny NAT przydziela każdemu hostowi osobny adres z puli (1:1); wielu hostów na jednym adresie to PAT.
- **Przekierowanie portu na hosta z adresem z DHCP** - po zmianie adresu hosta przekierowanie wskazuje pusty adres. Host docelowy potrzebuje adresu statycznego lub rezerwacji.
- **Przekierowanie portów przy CGNAT** - nie zadziała, bo translację na adres publiczny wykonuje router operatora.
- **Inside global a outside local** - *inside/outside* mówi, czyj to adres, a *local/global* - skąd jest widoczny. Adres publiczny własnego routera to *inside global*.

## Zobacz też
---
- [[IPv4]] - adresy prywatne, publiczne i CGNAT
- [[Porty TCP i UDP]] - porty, na których opiera się PAT
- [[IPv6]] - rozwiązanie braku adresów bez NAT
 
## Źródła
---
- https://www.youtube.com/watch?v=_MS2sG03Q-E
- https://www.youtube.com/watch?v=2TZCfTgopeg
- https://piestrzynski.pl/carrier-grade-nat-cgnat-co-to-jest-i-jak-dziala/
- https://www.cisco.com/c/en/us/support/docs/ip/network-address-translation-nat/4606-8.html
- http://www.tcpipguide.com/free/t_IPNATOverlappingTwiceNATOperation-3.htm
- RFC 2663 - IP Network Address Translator Terminology: https://www.rfc-editor.org/rfc/rfc2663
- RFC 6598 - Shared Address Space (100.64.0.0/10): https://www.rfc-editor.org/rfc/rfc6598
- RFC 6146 - Stateful NAT64: https://www.rfc-editor.org/rfc/rfc6146
