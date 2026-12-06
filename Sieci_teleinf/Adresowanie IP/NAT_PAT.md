---
title: NAT_PAT
aliases:
tags:
  - todo
  - level/intermediate
  - ipv4
draft: false
---
srcNAT
static/dynamic NAT
ACL
Masquerade (pominąć, to do firewalla???)
PAT (NAT overload)
Port mapping, port forwarding
inside/outside local/global

# NAT
---
NAT (*Network Address Translation*) translacja adresów sieciowych to technika polegająca na modyfikacji adresów IP (mapowanie) w nagłówkach pakietów sieciowych podczas ich tranzytu przez urządzenie pośredniczące, takie jak router lub zapora sieciowa.

Wdrożenie technologii NAT wynika z: 

- Oszczędność adresów IPv4 - pula unikalnych [[publicznych adresów IPv4]] została wyczerpana.
- Podniesienie poziomu bezpieczeństwa - ukrycie rzeczywistej topologii adresowej sieci lokalnej utrudnia przeprowadzenie atakowanie

## Warianty translacji
---
W zależności od architektury i wymagań sieciowych, translacja adresów realizowana jest w jednym z trzech podstawowych trybów :

### Statyczny NAT (Static NAT)

Polega na trwałym, jednorazowym przypisaniu jednego prywatnego adresu IP do jednego publicznego adresu IP. Używany głównie przez usługodawców do udostępniania zasobów serwerów wewnętrznych.

### Dynamiczny NAT (Dynamic NAT)

Router posiada zdefiniowaną pulę adresów publicznych. Gdy host inicjuje połączenie na zewnątrz z serwerem jakiegoś serwisu, router zmienia adres prywatny na adres publiczny z puli na czas połączenia
### Translacja portów - PAT, NAPT

Najpopularniejsze rozwiązanie, które umożliwia wielu hostom jednej sieci na korzystanie z jednego adresu publicznego. Wraz z adresem publicznym, router dodaje [[Porty TCP_IP|numer portu]] źródłowego przypisanego do konkretnego użytkownika. Często zmieniany jest przez router aby uniknąć konfliktu.

# Terminologia
---
**Wewnętrzny adres lokalny (*Inside Local*)** -  adres IP przypisany do hosta w sieci wewnętrznej. Jest to adres skonfigurowany jako parametr systemu operacyjnego komputera lub otrzymany za pośrednictwem protokołów dynamicznego przydzielania adresów, takich jak DHCP. Adres ten prawdopodobnie nie jest legalnym adresem IP przypisanym przez kartę sieciową lub dostawcę usług.

**Wewnętrzny adres globalny (*Inside Global*)** - legalny adres IP przypisany przez kartę sieciową lub dostawcę usług, który reprezentuje jeden lub więcej wewnętrznych lokalnych adresów IP na zewnątrz.

**Zewnętrzny adres lokalny (*Outside Local*)** - adres IP hosta zewnętrznego, taki jaki jest widoczny w sieci wewnętrznej. Niekoniecznie jest to adres prawidłowy, jest on przydzielany z przestrzeni adresowej, którą można routować wewnątrz sieci.

**Zewnętrzny adres globalny (*Outside Global*)** - adres IP przypisany hostowi w sieci zewnętrznej przez właściciela hosta. Adres jest przydzielany z globalnie routowalnego adresu lub przestrzeni sieciowej.

# Twice NAT
---
W przeciwieństwie do zwykłego NAT, który modyfikuje adres źródłowy lub docelowy, to Twice NAT modyfikuje oba adresy w nagłówku sieciowym pakietu. Działa jak połączenie srcNAT i dstNAT

Jest to istotne gdy w prywatnych i publicznych zachodzi kolizja adresów, czyli gdy dwie niezależne sieci lokalne używają tej samej przestrzeni adresowej (192.168.1.0/24). Aby takie sieci mogły się ze sobą komunikować adresy źródłowe jednej z sieci muszą zostać zamienione na unikalne adresy gdy dotrą do drugiej sieci, a adresy docelowe muszą zostać przetłumaczone na odpowiedniki drugiej sieci.

Kolejnym zastosowaniem jest dostęp do serwerów za pomocą ukrytego IP, co pozwala na ukrycie wewnętrznego lokalnego adresu hosta. Gdy host inicjuje połączenie z serwerem, nagłówek sieciowy zawiera adres *źródłowy wewnętrzny lokalny* i *docelowy zewnętrzny lokalny*, jest on później modyfikowany przez Twice NAT, który mapuje adresy na *źródłowy wewnętrzny globalny* i *docelowy wewnętrzny globalny*. Podobnie gdy serwer odpowiada hostowi, serwer wysyła datagram z nagłówkiem sieciowym z adresem *źródłowym zewnętrznym globalnym* i *docelowym wewnętrznym globalnym*, a Twice NAT zamienia te adresy z powrotem na *źródłowy zewnętrzny lokalny* (czyli z perspektywy hosta adres docelowy, ale to serwer odpowiada) i *docelowy wewnętrzny lokalny* (czyli adres hosta w sieci lokalnej)


>[!example] Przykład
>**Host**  
>```mermaid
>graph LR
>	A[HOST <br> 192.168.38.56] -- src: 192.168.38.56 <br> dst: 173.16.44.55 --> B[Router NAT] 
>	B -- src: 65.187.90.4 <br> dst: 18.0.0.18  --> C[Serwer <br> 18.0.0.18] 
>	C -- src: 18.0.0.18 <br> dst: 65.187.90.4 --> B
>	B -- src: 173.16.44.55 <br> dst: 192.168.38.56 --> A
>```


# NAT Traversal
---


# NAT 64
---
# Carrier-Grade NAT, CGNAT
---
Carrier-grade NAT (CGNAT) to technika wykorzystywana przez operatorów internetowych ([[ISP]]), która jeszcze bardziej optymalizuje użycie adresów publicznych. Jest to kolejna warstwa translacji adresów która umożliwia przypisanie wielu klientom jednocześnie przypisanie jednego adresu publicznego.

---
## Sources NAT_PAT:

	https://www.youtube.com/watch?v=2TZCfTgopeg
CCNA (200-301) Topics: NAT, NTP, & DHCP - Kevin Wallace Training, LLC
	https://www.youtube.com/watch?v=_MS2sG03Q-E&t=104s
Carrier-Grade NAT (CGNAT) – co to jest i jak działa? - Dominik Piestrzyński
	https://piestrzynski.pl/carrier-grade-nat-cgnat-co-to-jest-i-jak-dziala/
Use Local and Global NAT Terms
	https://www.cisco.com/c/en/us/support/docs/ip/network-address-translation-nat/4606-8.html
RFC 2663
	https://www.rfc-editor.org/info/rfc2663/
IP NAT "Overlapping" / "Twice NAT" Operation
	http://www.tcpipguide.com/free/t_IPNATOverlappingTwiceNATOperation-3.htm
	