## Email & Namen konfigurieren:
```PowerShell
git config --global user.name "Erika Musterfrau" 
git config --global user.email e.musterfrau@oth-aw.de
```

### Überprüfung, ob Email & Name richtig konfiguriert sind:

Folgenden Befehl in die PowerShell/Bash eingeben:
```PowerShell
<Pfad>\BCN-2024SS-TeamWeiss-InfluenzaConnect> git log
```

Die Ausgabe sollte in etwa so aussehen:
```PowerShell
commit e695ef2388db04296b3b8400f16bef640814b159 (HEAD -> main, origin/main, origin/HEAD)
Author: Sebastian Weidner <s.weidner@oth-aw.de>
Date:   Mon Jun 3 19:27:39 2024 +0200
```

Hier kann man die hinterlegte Email, sowie den Namen rauslesen.


# Troubleshooting
[Oh Shit Git](https://ohshitgit.com/en)

