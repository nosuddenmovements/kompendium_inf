---
title: Konfiguracja karty sieciowej
tags:
  - dhcp
  - ipv4
  - linux
  - todo
draft:
---

Ustawienia kart sieciowych w systemie linux ubuntu server znajdują się w pliku: `/etc/netplan/50-cloud-init.yaml`. Konfiguracja IP z pliku `.yaml` może się okazać kłopotliwa. 

Plik jest bardzo wrażliwy na składnię i każdy niepotrzebny znak, tabulator czy brak odpowiedniego odstępu może spowodować, że zmiany nie zostaną zapisane i wyświetlone zostaną komunikaty błędów przy próbie wykonania polecenia `netplan apply`.

# Przykładowa konfiguracja pliku `50-cloud-init.yaml`
---

>[!example] 
>```yaml
>network:
>	version: 2
>	ethernets:
>		enp0s3:
>			dhcp4: true
>		enp0s8:
>			addresses:
>				- 192.168.100.128/24
>			gateway4: 192.168.100.1
>			nameservers:
>				addresses: [8.8.8.8, 8.8.4.4]
>```

Po wprowadzeniu zmian do pliku należy wydać polecenie:

```bash
netplan apply
```

---

```bash
ifconfig -a
```

```bash
ip a
```

Oba polecenia **wyświetlą nam nazwy kart** sieciowych oraz ustawienia IP jeśli takie karty już posiadają. W niektórych systemach `ifconfig` może nie działać, wówczas należy stosować polecenia z grupy `ip`.

Znając już nazwy kart możemy wykonać jedno z dwóch poleceń ustawiających IP (każde należy wykonać na prawach roota:

```bash
ifconfig enp0s3 192.168.100.128 netmask 255.255.255.0 up
```

---

