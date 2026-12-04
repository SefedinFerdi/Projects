# Cloud-Testumgebung mit Webserver, Datenbank, Backup und Monitoring

Eigenprojekt: eine kleine Cloud aus drei virtuellen Linux-Servern in Oracle VirtualBox 7.2.20 auf meinem Laptop, aufgebaut von Oktober bis November 2026.

Autor: Ferdi Sefedinovski, Lernender Informatiker EFZ, Fachrichtung Plattformentwicklung (WISS)  
Stand der Dokumentation: 04.12.2026

**Host-System:** Lenovo ThinkBook 16 G8 mit Intel Core Ultra 7 255H (16 logische Kerne), 32 GB RAM, Windows 11

**Technologien:** VirtualBox (NAT-Netzwerk, Portweiterleitung, Klonen), Ubuntu Server 24.04.5 LTS, Netplan, systemd, cron, OpenSSH, nginx, PostgreSQL 16, Docker, Uptime Kuma, restic

## Inhalt

- [Netzwerk](#netzwerk)
- [Dienste und Zugriff](#dienste-und-zugriff)
- [Backup der Datenbank](#backup-der-datenbank)
- [Aufbau Schritt für Schritt](#aufbau-schritt-für-schritt)
- [Tests](#tests)
- [Erkenntnisse](#erkenntnisse)

## Übersicht

Drei Linux-Server teilen sich die Aufgaben einer kleinen Cloud: ein Webserver, ein Datenbankserver und ein Backup-Server mit Monitoring. Zuerst habe ich die Web-VM installiert, die anderen zwei VMs habe ich danach daraus geklont.

| VM-Name in VirtualBox | Hostname | Rolle | Betriebssystem | RAM | vCPU | IP-Adresse |
| --- | --- | --- | --- | --- | --- | --- |
| Cloud Project | web | Webserver | Ubuntu Server 24.04.5 LTS | 2048 MB | 1 | 10.10.0.10 |
| Cloud Project-klon db | db | Datenbank | Ubuntu Server 24.04.5 LTS | 1024 MB | 1 | 10.10.0.20 |
| Cloud Project-backup | backup | Backup + Monitoring | Ubuntu Server 24.04.5 LTS | 1024 MB | 1 | 10.10.0.30 |

Auf allen drei VMs arbeite ich mit dem Benutzer `admin1`. Jede VM hat eine feste IP mit dem Gateway 10.10.0.1, eingestellt über Netplan (`/etc/netplan/60-acme.yaml`).

![Die drei Cloud-VMs im VirtualBox Manager](01-virtualbox-vms.png)

*Die drei VMs der Cloud im VirtualBox Manager.*

## Netzwerk

Die drei VMs hängen im selben VirtualBox-NAT-Netzwerk «acme-net» (10.10.0.0/24). Der DHCP-Server des Netzwerks ist ausgeschaltet, jede VM hat eine feste Adresse. So können die VMs untereinander kommunizieren und ins Internet. Von aussen sind sie nur über Portweiterleitungen erreichbar.

```mermaid
flowchart TB
    L["Laptop (Windows 11, VirtualBox-Host)<br/>Aufruf über localhost:PORT"]
    subgraph N["NAT-Netzwerk acme-net · 10.10.0.0/24 · feste IPs"]
        W["web · 10.10.0.10<br/>nginx :80 · SSH :22"]
        D["db · 10.10.0.20<br/>PostgreSQL 16 :5432 · SSH :22"]
        B["backup · 10.10.0.30<br/>Uptime Kuma :3001 · restic · SSH :22"]
    end
    L -- "8080 → 80, 2210 → 22" --> W
    L -- "2220 → 22" --> D
    L -- "3001 → 3001, 2230 → 22" --> B
    D -. "restic-Backup jede Stunde" .-> B
```

## Dienste und Zugriff

Jede VM hat genau eine Aufgabe. Vom Laptop erreiche ich die Dienste über `localhost` und die weitergeleiteten Ports.

| Dienst | Software | VM | Port in der VM | Aufruf vom Laptop |
| --- | --- | --- | --- | --- |
| Webseite «Acme Corp intranet» | nginx | web | 80 | `http://localhost:8080` |
| Datenbank | PostgreSQL 16 (Cluster 16-main) | db | 5432 | keine Weiterleitung, nur im Netzwerk acme-net |
| Monitoring | Uptime Kuma unter Docker | backup | 3001 | `http://localhost:3001` |
| Backup-Ziel | restic-Repository `/srv/restic/db` | backup | – | – |
| SSH | OpenSSH-Server | alle drei | 22 | `ssh -p 2210` / `2220` / `2230` `admin1@localhost` |

Die Datenbank ist bewusst nicht vom Laptop aus erreichbar. Nur die anderen VMs im Netzwerk können auf Port 5432 zugreifen. Uptime Kuma ist ein Monitoring-Tool mit Weboberfläche, das prüft, ob Server und Dienste erreichbar sind.

## Backup der Datenbank

Die Datenbank-VM sichert sich jede volle Stunde automatisch mit restic auf die Backup-VM.

| Punkt | Wert |
| --- | --- |
| Backup-Programm | restic |
| Zeitplan | Cronjob `/etc/cron.d/acme-backup`: `0 * * * *` (jede volle Stunde), läuft als root |
| Skript | `/usr/local/bin/acme-backup.sh` auf der VM db |
| Logdatei | `/var/log/acme-backup.log` auf der VM db |
| Ziel | restic-Repository `/srv/restic/db` auf der VM backup, Besitzer ist der Benutzer `backupper` |
| Snapshots | 5 Stück, vom 16.10.2026 bis 04.12.2026 |

Die ersten zwei Snapshots (16.10.2026 um 09:52 und 09:56 UTC) entstanden ausserhalb des Zeitplans beim Einrichten, danach lief das Backup automatisch zur vollen Stunde. Ein Backup läuft nur, wenn die DB- und die Backup-VM gleichzeitig eingeschaltet sind.

![Cronjob des Backups auf der VM db](02-backup-cronjob.png)

*Der Cronjob auf der VM db startet das Backup jede volle Stunde.*

![Snapshots im restic-Repository](03-backup-snapshots.png)

*Die fünf Snapshots im restic-Repository auf der VM backup.*

## Aufbau Schritt für Schritt

1. **NAT-Netzwerk anlegen:** In VirtualBox unter Datei → Werkzeuge → Netzwerk → NAT-Netzwerke das Netzwerk «acme-net» mit dem Bereich 10.10.0.0/24 erstellt und DHCP ausgeschaltet.
   ```
   VBoxManage natnetwork add --netname acme-net --network "10.10.0.0/24" --enable --dhcp off
   ```
2. **Erste VM erstellen:** VM «Cloud Project» mit 2048 MB RAM, 1 CPU und einer virtuellen Festplatte im VDI-Format. Als Installationsmedium `ubuntu-24.04.5-live-server-amd64.iso`.
3. **Ubuntu Server installieren:** Ubuntu Server 24.04.5 LTS mit OpenSSH-Server installiert, Benutzer angelegt und das System aktualisiert.
   ```
   sudo apt update && sudo apt upgrade -y
   ```
4. **Netzwerk einstellen:** Netzwerkadapter 1 auf «NAT-Netzwerk» mit «acme-net» gestellt.
5. **VMs klonen:** Die fertige VM zweimal geklont (mit neuen MAC-Adressen): «Cloud Project-klon db» und «Cloud Project-backup», beide mit 1024 MB RAM.
6. **Portweiterleitungen einrichten:** Im NAT-Netzwerk die Weiterleitungen aus der Tabelle oben angelegt, zum Beispiel:
   ```
   VBoxManage natnetwork modify --netname acme-net --port-forward-4 "web-http:tcp:[]:8080:[10.10.0.10]:80"
   ```
7. **Feste IP und Hostname je VM setzen:** In `/etc/netplan/60-acme.yaml` Adresse, Standardroute über 10.10.0.1 und Nameserver 10.10.0.1 eingetragen, dann übernommen und den Hostnamen gesetzt (web, db, backup).
   ```
   sudo netplan apply
   sudo hostnamectl set-hostname web
   ```
8. **Dienste installieren:** Auf web nginx mit eigener Startseite in `/var/www/html/index.html`, auf db PostgreSQL 16 mit Freigabe für das Netzwerk, auf backup Docker mit Uptime Kuma als Container auf Port 3001. Zum Schluss das restic-Backup mit Cronjob eingerichtet.

## Tests

Am 04.12.2026 habe ich in allen drei VMs geprüft, ob die Dienste laufen und erreichbar sind.

| Test | Befehl / Vorgehen | Ergebnis |
| --- | --- | --- |
| Webseite vom Laptop erreichbar | `http://localhost:8080` im Browser | Seite «Acme Corp intranet, Server: web» wird angezeigt |
| Dienste laufen | `systemctl --type service --state running` | web: nginx · db: postgresql@16-main · backup: docker, containerd |
| Ports offen | `ss -tln` | web: 80, 22 · db: 5432, 22 · backup: 3001, 22 |
| Feste IP und Gateway | `ip r` | Standardroute über 10.10.0.1, Adressen .10, .20, .30 |
| Backups vorhanden | `ls -l /srv/restic/db/snapshots` | 5 Snapshots, der neueste vom 04.12.2026 |

![Webseite Acme Corp intranet](04-webseite.png)

*Die Webseite unter localhost:8080, geliefert von nginx auf der VM web.*

![Offene Ports auf der VM web](05-web-ports.png)

*Auf der VM web lauschen Port 80 (nginx) und Port 22 (SSH).*

![Laufende Dienste auf der VM db](06-db-dienste.png)

*Laufende Dienste auf der VM db, darunter PostgreSQL Cluster 16-main.*

![Ports auf der VM backup](07-backup-ports.png)

*Auf der VM backup lauschen Port 3001 (Uptime Kuma) und Port 22.*

![Laufende Dienste auf der VM backup](08-backup-dienste.png)

*Laufende Dienste auf der VM backup, darunter Docker und containerd.*

## Erkenntnisse

- **Trennung der Dienste:** Jeder Dienst auf einer eigenen VM, nur die nötigen Ports nach aussen weitergeleitet, die Datenbank gar nicht.
- **Backup zwischen VMs:** Ein automatisches Backup über das Netzwerk funktioniert nur, wenn Quelle und Ziel gleichzeitig laufen.
- **Netzwerk-Fehlersuche:** Mit `systemctl`, `ss -tln` und `ip r` lässt sich schnell prüfen, ob ein Dienst läuft, auf welchem Port er lauscht und wie die VM ins Netz kommt.
