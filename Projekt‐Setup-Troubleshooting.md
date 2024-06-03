Das Setup kann entweder mit **WSL** oder mittels **PowerShell** ausgeführt werden. Mit WSL kann man Bash-Dateien (Dateiendung: `.sh`), ausführen und mit der PowerShell Dateien mit der Dateiendung `.ps1`

# PowerShell
## Probleme
Falls eine Fehlermeldung in einer Form kommt "Python-Skript konnte unter <Pfad> nicht gelesen werden / Fehlende Berechtigungen", dann kann es helfen, ein neues PowerShell-Fenster in VS-Code zu öffnen.

# WSL
## WSL installieren

1. `wsl --install` in Powershell ausgeführt\
Fehler der Form: _Failing command: /mnt/c/Users/sebas/Documents/Projekte/BCN-2024SS-TeamWeiss-InfluenzaConnect/backend/bin/python3_ - können wie folgt in der WSL-Shell (also direkt die Bash-Shell von Ubuntu) behoben werden:
1. phyton installiert 
1. pip installiert `sudo apt install python3-pip`
1. venv von Python installiert `apt install python3.10-venv` 
1. Befehl zur Kontrolle: `python3 -m venv --help`

## Mögliche auftretende Fehler:
1. Damit der Befehl `wsl bash setup_devenv.sh` überhaupt funktioniert: [Mounting File System: Windows - WSL](https://superuser.com/questions/1682777/win-wsl-2-an-error-occurred-mounting-one-of-your-file-systems-dmesg-er)

1. Die Line-Endings der Bash-Datei könnten auch schuld sein. Bash Dateien brauchen die Line-Endings `LF` anstatt `CRLF` Diese kann im Editor oder mittels [Change Line-Endings](https://stackoverflow.com/questions/14219092/bash-script-bin-bashm-bad-interpreter-no-such-file-or-directory) geändert werden
![image](https://github.com/sweidner2001/BCN-2024SS-TeamWeiss-InfluenzaConnect/assets/67543723/8525064a-dc25-4931-adee-5353dd90aefa)


1. Shebang in der Bash-Datei muss evtl. anpasst werden (erste Zeile ganz oben) von der .sh-Datei: von `#!/bin/bash` zu `#!/usr/bin/env bash`

1. weitere Fehler, weil Fehlende Abhängigkeiten
![image](https://github.com/sweidner2001/BCN-2024SS-TeamWeiss-InfluenzaConnect/assets/67543723/1e737563-13d2-4da5-9747-e5b21eb75555)

# Docker
1. Docker Desktop muss evtl. gestartet sein, damit das Projekt-Setup funktioniert
1. In Docker Desktop muss WSL aktiviert sein / auf Ubuntu gesetzt sein
![image](https://github.com/sweidner2001/BCN-2024SS-TeamWeiss-InfluenzaConnect/assets/67543723/e80cd17f-16de-4c32-941e-f2e84d89ed5c)
1. evtl. kann man noch bei den Fehler _permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Get "http://%2Fvar%2Frun%2Fdocker.sock/v1.45/containers/json? ..._ `sudo groupadd docker` probieren - haben wie aber nicht gemacht.

# keine Fehler
solche Einträge mit der Mongo-DB sind normal:
![image](https://github.com/sweidner2001/BCN-2024SS-TeamWeiss-InfluenzaConnect/assets/67543723/9bc44919-60a1-46f0-83c9-89208b8cb390)
