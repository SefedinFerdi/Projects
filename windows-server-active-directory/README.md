# Windows Server 2025 mit Active Directory

Eigenprojekt: ein Windows Server 2025 als Domänencontroller mit Active Directory, DNS und DHCP, als virtuelle Maschine in Microsoft Hyper-V auf meinem Laptop, aufgebaut ab Oktober 2026.

Autor: Ferdi Sefedinovski, Lernender Informatiker EFZ, Fachrichtung Plattformentwicklung (WISS)  
Stand der Dokumentation: 04.12.2026

**Host-System:** Lenovo ThinkBook 16 G8 mit Intel Core Ultra 7 255H (16 logische Kerne), 32 GB RAM, Windows 11

**Technologien:** Hyper-V (Default Switch), Windows Server 2025, Active Directory Domain Services, DNS, DHCP, PowerShell

## Inhalt

- [Übersicht](#übersicht)
- [Aufbau Schritt für Schritt](#aufbau-schritt-für-schritt)
- [Problem und Lösung: Server ohne Netzwerk](#problem-und-lösung-server-ohne-netzwerk)
- [Erkenntnisse](#erkenntnisse)

## Übersicht


Der Server «ferdilocal» ist Domänencontroller der Domäne `ferdi.local` und hat zusätzlich die Rollen DNS, DHCP, Druckserver sowie Datei- und Speicherdienste. Er läuft als VM in Hyper-V auf demselben Laptop.

| Punkt | Wert |
| --- | --- |
| VM-Name in Hyper-V | Windows Server |
| Betriebssystem | Windows Server 2025 Datacenter Evaluation (Build 26100), Desktopdarstellung |
| Computername | ferdilocal |
| Domäne | ferdi.local (neue Gesamtstruktur) |
| Hardware | Generation 2 (UEFI mit sicherem Start), 8 virtuelle Prozessoren, dynamischer Arbeitsspeicher (Start 8092 MB) |
| Netzwerk | Hyper-V Default Switch, IP per DHCP vom Default Switch |
| DNS | Server zeigt auf sich selbst (127.0.0.1), Weiterleitungen an 8.8.8.8 und 1.1.1.1 |
| Installierte Rollen | AD DS, DNS, DHCP, Druckserver, Datei- und Speicherdienste |
| Active Directory | OU «Acme» mit den Unter-OUs Benutzer, Gruppen und Computer · Gruppe GG_Mitarbeiter · Test-Benutzer Max Muster und Anna Beispiel |
| Remotedesktop | aktiviert |

![Server Manager mit den Rollen](01-server-manager.png)

*Server Manager auf ferdilocal mit den Rollen AD DS, DHCP, DNS sowie Datei- und Speicherdienste.*

## Aufbau Schritt für Schritt

1. **VM in Hyper-V erstellen:** Im Hyper-V-Manager → Neu → Virtueller Computer: Generation 2, 8 virtuelle Prozessoren, dynamischer Arbeitsspeicher, verbunden mit dem Default Switch, ISO von Windows Server 2025 als Installationsmedium.
2. **Windows Server installieren:** Windows Server 2025 Datacenter Evaluation mit Desktopdarstellung installiert und das Administrator-Passwort gesetzt.
3. **Grundeinstellungen:** Computername «ferdilocal», Netzwerk eingerichtet, Remotedesktop aktiviert.
4. **Rollen installieren:** Im Server-Manager → Verwalten → Rollen und Features hinzufügen.
   ```powershell
   Install-WindowsFeature AD-Domain-Services, DNS, DHCP, Print-Services -IncludeManagementTools
   ```
5. **Zum Domänencontroller heraufstufen:** «Neue Gesamtstruktur hinzufügen» mit dem Stammdomänennamen `ferdi.local`, DSRM-Kennwort gesetzt, Neustart.
   ```powershell
   Install-ADDSForest -DomainName "ferdi.local" -InstallDns
   ```
6. **AD-Struktur anlegen:** OUs, eine globale Sicherheitsgruppe und zwei Test-Benutzer erstellt und die Benutzer der Gruppe hinzugefügt.
   ```powershell
   $d = "DC=ferdi,DC=local"
   New-ADOrganizationalUnit -Name Acme -Path $d
   "Benutzer","Gruppen","Computer" | ForEach-Object { New-ADOrganizationalUnit -Name $_ -Path "OU=Acme,$d" }
   New-ADGroup -Name GG_Mitarbeiter -GroupScope Global -GroupCategory Security -Path "OU=Gruppen,OU=Acme,$d"
   New-ADUser -Name "Max Muster" -GivenName Max -Surname Muster -SamAccountName mmuster -UserPrincipalName mmuster@ferdi.local -Path "OU=Benutzer,OU=Acme,$d"
   New-ADUser -Name "Anna Beispiel" -GivenName Anna -Surname Beispiel -SamAccountName abeispiel -UserPrincipalName abeispiel@ferdi.local -Path "OU=Benutzer,OU=Acme,$d"
   Add-ADGroupMember GG_Mitarbeiter -Members mmuster,abeispiel
   ```

![OU-Struktur in Active Directory](02-active-directory.png)

*Die OU «Acme» mit den Unter-OUs und den Test-Benutzern in «Active Directory-Benutzer und -Computer».*

## Problem und Lösung: Server ohne Netzwerk

**Problem:** Der Server zeigte «Kein Netzwerkzugriff». Er erreichte weder das Gateway noch das Internet, und die Ereignisanzeige meldete Fehler vom DHCP-Server (ID 1046, 1059) und vom Kerberos-KDC (ID 7).

**Ursache:** Die VM hängt am Default Switch von Hyper-V. Dieser Switch bekommt nach einem Neustart des Laptops ein neues Netz. Die fest eingetragene IP 172.20.225.111 mit dem Gateway 172.20.224.1 passte deshalb nicht mehr zum aktuellen Netz.

![IPv4-Einstellungen vor der Korrektur](03-ipv4-vorher.png)

*Die IPv4-Einstellungen vorher: Das Gateway 172.20.224.1 liegt nicht im Netz 172.20.225.0/24.*

**Lösung:**

1. Zuerst die Subnetzmaske auf 255.255.240.0 korrigiert, damit das Gateway im Netz liegt. Das reichte nicht, weil der Default Switch inzwischen ein ganz anderes Netz (172.31.112.0/20) verwendet.
2. Deshalb die IP-Einstellung auf DHCP umgestellt, damit der Server immer eine passende Adresse vom Default Switch bekommt. Der DNS bleibt auf 127.0.0.1, damit die Domäne funktioniert.
3. DNS-Weiterleitungen an 8.8.8.8 und 1.1.1.1 eingetragen, damit auch Internet-Namen aufgelöst werden.

```powershell
Remove-NetIPAddress -InterfaceAlias Ethernet -AddressFamily IPv4 -Confirm:$false
Remove-NetRoute -InterfaceAlias Ethernet -DestinationPrefix 0.0.0.0/0 -Confirm:$false
Set-NetIPInterface -InterfaceAlias Ethernet -Dhcp Enabled
Set-DnsServerForwarder -IPAddress 8.8.8.8,1.1.1.1
```

**Test:** Ping auf Gateway und 8.8.8.8 erfolgreich, `microsoft.com` wird aufgelöst, und `ferdilocal.ferdi.local` zeigt auf die neue IP.

![Netzwerktest nach der Umstellung auf DHCP](04-netztest-nachher.png)

*Nach der Umstellung antworten Gateway und 8.8.8.8, und der eigene Name wird aufgelöst. Externe Namen wurden in diesem Schritt nicht aufgelöst.*

![DNS-Auflösung nach dem Eintragen der Weiterleitungen](05-dns-weiterleitung.png)

*Mit den Weiterleitungen 8.8.8.8 und 1.1.1.1 wird auch microsoft.com aufgelöst.*

## Erkenntnisse

- **Hyper-V Default Switch:** Das Netz des Default Switch ändert sich nach einem Neustart des Hosts. Eine feste IP aus diesem Netz funktioniert deshalb nur bis zum nächsten Neustart. Für einen Domänencontroller mit dauerhaft fester IP ist ein eigener interner Switch mit NAT die saubere Lösung.
- **DNS auf dem Domänencontroller:** Ein Domänencontroller zeigt als DNS-Server auf sich selbst. Für Namen ausserhalb der Domäne braucht er Weiterleitungen.
- **Netzwerk-Fehlersuche:** Schrittweise prüfen, erst das Gateway, dann eine externe IP, dann die Namensauflösung. So lässt sich eingrenzen, wo das Problem liegt.
