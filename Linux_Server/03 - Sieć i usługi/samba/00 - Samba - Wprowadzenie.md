# Samba - Wprowadzenie teoretyczne
---

Samba to serwer plików i drukarek kompatybilny z Windowsem. Umożliwia udostępnianie plików i folderów z Linuksa do komputerów z Windowsem (i na odwrót).
# Samba - Instalacja 
---

Najpierw zaktualizuj listę pakietów, aby mieć pewność, że zainstalujesz najnowszą wersję:

```bash
sudo apt update && sudo apt upgrade -y
```

Zainstaluj serwer Samba i narzędzia klienckie:

```bash
sudo apt install samba
```

Sprawdź czy usługa Samba (`smbd`) działa:

```bash
sudo systemctl status smbd
```

Po instalacji usługa powinna zostać uruchomiona (`active (running)`). Jeśli nie, uruchom i włącz uruchamianie przy starcie serwera:

```bash
sudo systemctl start smbd
sudo systemctl enable smbd
```

Głównym plikiem konfiguracyjnym jest `/etc/samba/smb.conf`.

---
%%
[[00 - Samba - Wprowadzenie]]
[[01 - Samba - Konfiguracja serwera]]
%%