---
title: Linux
tags:
  - linux
draft: false
---
Notatki o administracji serwerem Linux na przykładzie **Ubuntu Server** i **Debiana**. Różnice między tymi systemami są opisane na bieżąco w notatkach, a ich podsumowanie znajduje się w [[System plików#Ubuntu Server a Debian]].

Notatki najlepiej czytać w podanej kolejności - kolejne korzystają z poleceń i pojęć z wcześniejszych.

>[!info] Oznaczenia
>`*` - zagadnienie dodatkowe, wykraczające poza zakres egzaminu INF.07. Podstawowe polecenia z tych notatek (np. `systemctl status`, `journalctl -u`) pojawiają się jednak także w notatkach o usługach.

## 01 - Podstawy
---
1. [[Terminal i powłoka]] - budowa polecenia, pomoc, skróty klawiszowe
2. [[System plików]] - struktura katalogów, pliki konfiguracyjne, różnice Ubuntu i Debiana
3. [[Operacje na plikach]] - poruszanie się po katalogach, kopiowanie, usuwanie
4. [[Praca z tekstem]] - przeglądanie plików, edytor nano
5. [[Wyszukiwanie i potoki]] - `grep`, `find`, potoki i przekierowania
6. [[Zarządzanie pakietami]] - instalacja programów przez `apt`

## 02 - Użytkownicy i uprawnienia
---
1. [[Użytkownicy i grupy]] - zakładanie kont, grupy, hasła
2. [[Uprawnienia plików]] - `rwx`, `chmod`, `chown`
3. [[sudo i root]]* - uprawnienia administratora
4. [[Uprawnienia specjalne]]* - SUID, SGID, sticky bit, ACL

## 03 - Procesy i dyski
---
1. [[Procesy]] - przeglądanie i kończenie procesów, praca w tle
2. [[Usługi i systemd]]* - zarządzanie usługami, logi usług
3. [[Dyski i partycje]] - partycjonowanie, systemy plików
4. [[Montowanie]] - `mount`, `/etc/fstab`, udziały sieciowe
5. [[Logi i harmonogram]]* - pliki logów, zadania cron

## 04 - Sieć i usługi
---
1. [[Konfiguracja sieci]] - adresacja IP, netplan, diagnostyka
2. [[Firewall UFW]]* - zapora ufw
3. [[Serwer SSH]] - zdalny dostęp, logowanie kluczem
4. [[Serwer DHCP]] - automatyczne przydzielanie adresów
5. [[Serwer DNS]] - BIND9, strefy i rekordy
6. [[Serwer FTP]] - vsftpd, dostęp anonimowy i lokalny
7. [[Serwer NFS]] - udostępnianie katalogów między systemami Linux
8. [[Serwer Samba]] - udostępnianie plików dla Windows
9. [[Serwer WWW]] - Apache, wiele stron na jednym serwerze

## Źródła
---
- https://linuxize.com/
- https://zse.rzeszow.pl/
- https://ubuntu.com/server/docs/