
# Samba - Instalacja 

Najpierw zaktualizuj listę pakietów, aby mieć pewność, że zainstalujesz najnowszą wersję:

```bash
sudo apt update && sudo apt upgrade -y
```

Zainstaluj serwer apache2 i narzędzia klienckie:

```bash
sudo apt install apache2
```

Sprawdź czy usługa Samba (`smbd`) działa:

```bash
sudo systemctl status apache2
```

Po instalacji usługa powinna zostać uruchomiona (`active (running)`). Jeśli nie, uruchom i włącz uruchamianie przy starcie serwera:

```bash
sudo systemctl start apache2
sudo systemctl enable apache2
```

Można sprawdzić działanie serwera też poprzez wpisanie adresu serwera w przeglądarkę, powinna się wyświetlić strona bazowa. 

%%[[01 - apache - Konfiguracja serwera]]%%