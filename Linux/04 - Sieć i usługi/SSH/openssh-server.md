---
title: openssh-server
tags:
  - linux
  - todo
draft:
---

# 1 - Teoria

`SSH (Secure Shell)` to protokół sieciowy umożliwiający bezpieczną komunikację między komputerami. W przeciwieństwie do starszych protokołów, jak `Telnet` czy `FTP`, `SSH` zapewnia szyfrowaną komunikację.

OpenSSH składa się z kilku kluczowych komponentów:

`sshd` - daemon serwera SSH nasłuchujący na połączenia przychodzące
`ssh` - klient umożliwiający łączenie się z serwerami SSH
`scp` - narzędzie do kopiowania plików między komputerami
`sftp` - bezpieczna alternatywa dla FTP
`ssh-keygen` - narzędzie do generowania i zarządzania kluczami SSH

SSH bazowo działa na porcie 22

---

# 2 - Instalacja 

Najpierw zaktualizuj listę pakietów, aby mieć pewność, że zainstalujesz najnowszą wersję:

```bash
sudo apt update && sudo apt upgrade -y
```

Zainstaluj serwer SSH i narzędzia klienckie:

```bash
sudo apt install openssh-server -y
```

Sprawdź czy usługa SSH działa:

```bash
sudo systemctl status ssh
```

Powinieneś zobaczyć informację o statusie "active (running)". Jeśli usługa nie jest uruchomiona, możesz ją aktywować:

```bash
sudo systemctl start ssh
sudo systemctl enable ssh
```

---
Od razu po instalacji SSH można się połączyć z serwerem z innej maszyny bez wcześniejszej konfiguracji przy pomocy polecenia:

```bash
ssh user@ip_serv
```

>[!example] 
>```bash
>ssh servuser@192.168.100.1
>```

By przerwać połączenie wystarczy polecenie:

```bash
exit
```

---
%%
[[openssh-server]]
[[01 - SSH - Konfiguracja debian]]
[[02 - SSH - Konfiguracja windows]]
%%