# Cloud-Testumgebung

Ferdi Sefedinovski, Lernender Informatiker EFZ Plattformentwicklung (WISS)  
Projekt von Oktober bis Dezember 2026, letzte Änderung 10.12.2026

## Ziel

Ich wollte eine kleine Cloud bauen, wie sie in einer Firma aussehen könnte: einen Webserver, eine Datenbank und einen Server für Backups und Monitoring. Alles läuft als VMs in VirtualBox auf meinem Laptop (ThinkBook 16 G8, 32 GB RAM, Windows 11).

Verwendet habe ich: VirtualBox 7.2, Ubuntu Server 24.04.5, nginx, PostgreSQL 16, Docker, Uptime Kuma und restic.

## Die VMs

Zuerst habe ich die Web-VM installiert und sie danach zweimal geklont, für die Datenbank und das Backup.

| VM in VirtualBox | Hostname | Aufgabe | RAM | IP |
| --- | --- | --- | --- | --- |
| Cloud Project | web | Webserver (nginx) | 2 GB | 10.10.0.10 |
| Cloud Project-klon db | db | Datenbank (PostgreSQL 16) | 1 GB | 10.10.0.20 |
| Cloud Project-backup | backup | Backup (restic) und Monitoring (Uptime Kuma) | 1 GB | 10.10.0.30 |

Alle drei laufen mit Ubuntu Server 24.04.5 und einer vCPU. Ich arbeite überall mit dem Benutzer admin1.

![VMs in VirtualBox](01-virtualbox-vms.png)

Bild 1: Die drei VMs in VirtualBox

## Netzwerk

Die VMs sind im NAT-Netzwerk acme-net (10.10.0.0/24). Den DHCP-Server von VirtualBox habe ich ausgeschaltet, weil jede VM eine feste IP haben soll. Die IPs sind mit Netplan in /etc/netplan/60-acme.yaml eingetragen, Gateway und DNS ist 10.10.0.1.

Vom Laptop komme ich nur über Portweiterleitungen auf die VMs:

| Laptop | geht auf | Wofür |
| --- | --- | --- |
| localhost:8080 | web, Port 80 | Webseite |
| localhost:3001 | backup, Port 3001 | Uptime Kuma |
| localhost:2210 | web, Port 22 | SSH |
| localhost:2220 | db, Port 22 | SSH |
| localhost:2230 | backup, Port 22 | SSH |

Die Datenbank (Port 5432) habe ich absichtlich nicht weitergeleitet. Sie ist nur aus dem internen Netz erreichbar.

```mermaid
flowchart TB
    L["Laptop"]
    subgraph N["NAT-Netzwerk acme-net 10.10.0.0/24"]
        W["web 10.10.0.10<br/>nginx, SSH"]
        D["db 10.10.0.20<br/>PostgreSQL, SSH"]
        B["backup 10.10.0.30<br/>Uptime Kuma, restic, SSH"]
    end
    L -- "8080, 2210" --> W
    L -- "2220" --> D
    L -- "3001, 2230" --> B
    D -. "Backup jede Stunde" .-> B
```

## So habe ich es aufgebaut

1. In VirtualBox das NAT-Netzwerk acme-net mit 10.10.0.0/24 erstellt und DHCP ausgeschaltet.
   ```
   VBoxManage natnetwork add --netname acme-net --network "10.10.0.0/24" --enable --dhcp off
   ```
2. VM "Cloud Project" erstellt (2 GB RAM, 1 CPU) und Ubuntu Server 24.04.5 mit OpenSSH installiert. Danach Updates gemacht:
   ```
   sudo apt update && sudo apt upgrade -y
   ```
3. Den Netzwerkadapter auf das NAT-Netzwerk acme-net gestellt.
4. Die VM zweimal geklont (mit neuen MAC-Adressen) und bei den Klonen den RAM auf 1 GB gesetzt.
5. Die Portweiterleitungen im NAT-Netzwerk eingetragen, zum Beispiel für die Webseite:
   ```
   VBoxManage natnetwork modify --netname acme-net --port-forward-4 "web-http:tcp:[]:8080:[10.10.0.10]:80"
   ```
6. Auf jeder VM die feste IP in /etc/netplan/60-acme.yaml eingetragen und den Hostnamen gesetzt:
   ```
   sudo netplan apply
   sudo hostnamectl set-hostname web
   ```
7. Dienste installiert: nginx mit eigener Startseite auf web, PostgreSQL 16 auf db (für das Netz freigegeben), Docker mit Uptime Kuma auf backup.
8. Zum Schluss das Backup eingerichtet (siehe nächster Abschnitt).

## Backup

Die Datenbank wird jede volle Stunde gesichert. Das macht ein Cronjob auf db (/etc/cron.d/acme-backup, läuft als root), der das Skript /usr/local/bin/acme-backup.sh startet. Die Ausgabe landet in /var/log/acme-backup.log.

Das Skript macht folgendes:

1. Die Datenbank acme mit pg_dump nach /var/backups/acme/acme.dump exportieren
2. Mit restic den Export und /etc/postgresql per SFTP auf die VM backup sichern (Benutzer backupper, Ziel /srv/restic/db)
3. Alte Snapshots löschen. Es bleiben 24 stündliche, 7 tägliche, 4 wöchentliche und 6 monatliche.

Die Zeile mit dem restic-Passwort zeige ich hier nicht.

![Backup-Skript](09-backup-skript.png)

Bild 2: Das Backup-Skript (ohne Passwort-Zeile)

![Cronjob](02-backup-cronjob.png)

Bild 3: Der Cronjob startet das Skript jede volle Stunde

Es gibt 5 Snapshots. Die ersten zwei vom 16.10.2026 um 09:52 und 09:56 habe ich beim Einrichten von Hand gemacht, danach liefen sie automatisch. Weil die VMs nicht immer laufen, gibt es nur ein Backup, wenn db und backup gleichzeitig an sind.

![Snapshots](03-backup-snapshots.png)

Bild 4: Die Snapshots auf der VM backup

## Tests

Am 04.12.2026 habe ich geprüft, ob alles läuft:

| Was | Wie | Ergebnis |
| --- | --- | --- |
| Webseite | http://localhost:8080 im Browser | "Acme Corp intranet, Server: web" wird angezeigt |
| Dienste | systemctl --type service --state running | nginx, postgresql@16-main, docker laufen |
| Ports | ss -tln | web 80/22, db 5432/22, backup 3001/22 |
| Netzwerk | ip r | Gateway 10.10.0.1 auf allen VMs |
| Backups | ls -l /srv/restic/db/snapshots | 5 Snapshots vorhanden |

![Webseite](04-webseite.png)

Bild 5: Die Webseite über localhost:8080

![Ports web](05-web-ports.png)

Bild 6: Offene Ports auf web

![Dienste db](06-db-dienste.png)

Bild 7: Laufende Dienste auf db

![Ports backup](07-backup-ports.png)

Bild 8: Offene Ports auf backup

![Dienste backup](08-backup-dienste.png)

Bild 9: Laufende Dienste auf backup

## Backup wiederherstellen

Ein Backup bringt nur etwas, wenn man es auch zurückholen kann. Deshalb habe ich am 10.12.2026 den neusten Snapshot wiederhergestellt und in eine Test-Datenbank eingespielt. Die echte Datenbank habe ich dabei nicht angefasst.

Ich war dafür per SSH auf db (`ssh -p 2220 admin1@localhost`), weil man in der VirtualBox-Konsole nichts einfügen kann.

Zuerst die Snapshots anzeigen und den neusten nach /tmp/restore-test holen. restic braucht dafür das Repository und das Passwort. Beides steht im Backup-Skript als export-Zeile. Damit ich das Passwort nicht abtippen muss und es nicht auf dem Bildschirm steht, lade ich diese Zeilen direkt aus dem Skript:

```bash
sudo bash -c '
eval "$(grep -E "^export " /usr/local/bin/acme-backup.sh)"
restic snapshots --compact
restic restore latest --target /tmp/restore-test
'
```

Dann eine Test-Datenbank erstellen und den Export einspielen:

```bash
sudo -u postgres createdb acme_restoretest
sudo cat /tmp/restore-test/var/backups/acme/acme.dump | sudo -u postgres pg_restore -d acme_restoretest
```

Beim ersten Versuch hatte ich hier "Permission denied". restic legt den Ordner so an, dass nur root ihn lesen kann, pg_restore läuft aber als postgres. Deshalb lese ich die Datei mit sudo cat und gebe sie mit einer Pipe weiter.

Danach habe ich die Test-Datenbank mit dem Original verglichen:

```bash
sudo -u postgres psql -d acme_restoretest -c "\dt"
sudo -u postgres psql -d acme -c "\dt"
sudo -u postgres psql -d acme_restoretest -c "SELECT count(*) FROM customers;"
sudo -u postgres psql -d acme -c "SELECT count(*) FROM customers;"
```

Beide haben die Tabelle customers mit 2 Einträgen. Das Backup ist also vollständig. Am Schluss habe ich die Test-Datenbank und den Ordner wieder gelöscht:

```bash
sudo -u postgres dropdb acme_restoretest
sudo rm -rf /tmp/restore-test
```

![Wiederherstellung](10-restore-snapshot.png)

Bild 10: Snapshots und Wiederherstellung von Snapshot c6a9022c

![Tabellen](11-restore-tabellen.png)

Bild 11: Gleiche Tabelle in Test-Datenbank und Original

![Datensätze](12-restore-datensaetze.png)

Bild 12: Gleiche Anzahl Datensätze, danach aufgeräumt

## Was ich gelernt habe

- Ein Backup ist erst fertig, wenn man die Wiederherstellung getestet hat. Am besten in eine eigene Test-Datenbank, damit nichts kaputt geht.
- Dateien, die restic wiederherstellt, gehören root. Andere Benutzer brauchen extra Zugriff.
- Ein Backup über das Netzwerk geht nur, wenn beide VMs laufen.
- Mit systemctl, ss -tln und ip r sieht man schnell, ob ein Dienst läuft, welcher Port offen ist und wie die VM ins Netz kommt.
- Nicht alle Ports nach aussen freigeben. Die Datenbank braucht nur das interne Netz.
