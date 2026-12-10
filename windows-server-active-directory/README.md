# Windows Server mit Active Directory

Ferdi Sefedinovski, Lernender Informatiker EFZ Plattformentwicklung (WISS)  
Projekt ab Oktober 2026, letzte Änderung 10.12.2026

## Ziel

Ich wollte ein kleines Firmennetz mit Windows aufbauen: einen Domänencontroller mit Active Directory, DNS und DHCP und einen Client, der der Domäne beitritt. Beides läuft als VM in Hyper-V auf meinem Laptop (ThinkBook 16 G8, 32 GB RAM, Windows 11).

## Übersicht

| | Server | Client |
| --- | --- | --- |
| Name | ferdilocal | CLIENT01 |
| System | Windows Server 2025 Datacenter (Evaluation) | Windows 11 Enterprise (Evaluation) |
| IP | 192.168.100.10 (fest) | 192.168.100.101 (per DHCP) |
| VM | Generation 2, 8 vCPU, dynamischer RAM | Generation 2, 2 vCPU, 4 GB RAM, TPM |

- Domäne: ferdi.local
- Rollen auf dem Server: AD DS, DNS, DHCP, Druckserver, Datei- und Speicherdienste
- Netzwerk: eigener Hyper-V-Switch LabNAT mit 192.168.100.0/24, der Laptop ist das Gateway (192.168.100.1)
- AD: OU Acme mit den Unter-OUs Benutzer, Gruppen und Computer, Gruppe GG_Mitarbeiter, Testbenutzer Max Muster und Anna Beispiel

![Server Manager](01-server-manager.png)

Bild 1: Server Manager mit den installierten Rollen

## Server und Domäne einrichten

1. In Hyper-V eine VM erstellt (Generation 2) und Windows Server 2025 mit Desktop installiert.
2. Computername auf ferdilocal geändert und Remotedesktop eingeschaltet.
3. Die Rollen installiert:
   ```powershell
   Install-WindowsFeature AD-Domain-Services, DNS, DHCP, Print-Services -IncludeManagementTools
   ```
4. Den Server zum Domänencontroller für eine neue Domäne ferdi.local gemacht:
   ```powershell
   Install-ADDSForest -DomainName "ferdi.local" -InstallDns
   ```
5. OUs, eine Gruppe und zwei Testbenutzer angelegt:
   ```powershell
   New-ADOrganizationalUnit -Name Acme -Path "DC=ferdi,DC=local"
   New-ADOrganizationalUnit -Name Benutzer -Path "OU=Acme,DC=ferdi,DC=local"
   New-ADOrganizationalUnit -Name Gruppen -Path "OU=Acme,DC=ferdi,DC=local"
   New-ADOrganizationalUnit -Name Computer -Path "OU=Acme,DC=ferdi,DC=local"
   New-ADGroup -Name GG_Mitarbeiter -GroupScope Global -Path "OU=Gruppen,OU=Acme,DC=ferdi,DC=local"
   New-ADUser -Name "Max Muster" -SamAccountName mmuster -Path "OU=Benutzer,OU=Acme,DC=ferdi,DC=local"
   New-ADUser -Name "Anna Beispiel" -SamAccountName abeispiel -Path "OU=Benutzer,OU=Acme,DC=ferdi,DC=local"
   Add-ADGroupMember GG_Mitarbeiter -Members mmuster,abeispiel
   ```
6. Den beiden Benutzern in "Active Directory Users and Computers" ein Passwort gegeben und die Konten aktiviert.

![AD Struktur](02-active-directory.png)

Bild 2: Die OU Acme in Active Directory

![Benutzer](06-ad-benutzer.png)

Bild 3: Die Testbenutzer in Acme/Benutzer

![Gruppe](07-ad-gruppe.png)

Bild 4: Max Muster ist in der Gruppe GG_Mitarbeiter

## Problem: Server hatte kein Netzwerk

Am Anfang hing der Server am Default Switch von Hyper-V und hatte die feste IP 172.20.225.111. Irgendwann zeigte er "Kein Netzwerkzugriff". In der Ereignisanzeige gab es Fehler vom DHCP-Server (1046, 1059) und von Kerberos (7).

Das Gateway 172.20.224.1 lag nicht im Netz 172.20.225.0/24. Ich habe zuerst die Subnetzmaske auf 255.255.240.0 geändert, aber das hat nicht gereicht. Der Grund: Der Default Switch bekommt nach jedem Neustart des Laptops ein neues Netz. Er war inzwischen auf 172.31.112.0/20.

![IP vorher](03-ipv4-vorher.png)

Bild 5: Die alten IP-Einstellungen, Gateway passt nicht zum Netz

Als schnelle Lösung habe ich die alte IP gelöscht und den Server auf DHCP gestellt. Damit er auch Internet-Adressen auflösen kann, habe ich im DNS noch Weiterleitungen eingetragen:

```powershell
Set-NetIPInterface -InterfaceAlias Ethernet -Dhcp Enabled
Set-DnsServerForwarder -IPAddress 8.8.8.8,1.1.1.1
```

Danach ging das Netzwerk wieder.

![Test DHCP](04-netztest-nachher.png)

Bild 6: Gateway und Internet erreichbar, externe Namen noch nicht

![DNS Weiterleitung](05-dns-weiterleitung.png)

Bild 7: Mit den Weiterleitungen geht auch microsoft.com

Ein Domänencontroller sollte aber eine feste IP haben. Deshalb habe ich das danach richtig gelöst.

## Feste IP mit eigenem Switch

Ich habe einen eigenen Switch LabNAT erstellt, der immer das Netz 192.168.100.0/24 hat. Der Laptop ist darin 192.168.100.1 und leitet per NAT ins Internet weiter.

Auf dem Laptop (PowerShell als Admin):

```powershell
New-VMSwitch -SwitchName "LabNAT" -SwitchType Internal
New-NetIPAddress -IPAddress 192.168.100.1 -PrefixLength 24 -InterfaceAlias "vEthernet (LabNAT)"
New-NetNat -Name "LabNAT" -InternalIPInterfaceAddressPrefix 192.168.100.0/24
```

Beim ersten Mal habe ich diese Befehle aus Versehen im Server statt auf dem Laptop eingegeben. Dort gibt es New-VMSwitch nicht, weil der Server selbst kein Hyper-V hat.

![Switch](08-host-switch.png)

Bild 8: Switch LabNAT mit 192.168.100.1 auf dem Laptop

![NAT](09-host-nat.png)

Bild 9: NAT für 192.168.100.0/24 ist aktiv

Dann in den Einstellungen der VM die Netzwerkkarte auf LabNAT umgestellt.

![VM Switch](10-vm-switch.png)

Bild 10: Die VM hängt am Switch LabNAT

Im Server habe ich DHCP wieder ausgeschaltet, die alte Adresse entfernt und die feste IP gesetzt:

```powershell
Set-NetIPInterface -InterfaceAlias Ethernet -Dhcp Disabled
New-NetIPAddress -InterfaceAlias Ethernet -IPAddress 192.168.100.10 -PrefixLength 24 -DefaultGateway 192.168.100.1
Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 127.0.0.1
```

Gateway, 8.8.8.8 und microsoft.com gehen, und im Server Manager steht jetzt 192.168.100.10.

![Test feste IP](11-netztest-feste-ip.png)

Bild 11: Test mit der festen IP

![Server Manager IP](12-local-server-feste-ip.png)

Bild 12: Server Manager zeigt 192.168.100.10

## DHCP

Damit Clients automatisch eine IP bekommen, habe ich DHCP eingerichtet. Der DHCP-Server muss im AD autorisiert sein, sonst verteilt er nichts.

```powershell
Add-DhcpServerInDC -DnsName ferdilocal.ferdi.local -IPAddress 192.168.100.10
Restart-Service DHCPServer
Add-DhcpServerv4Scope -Name "LabNAT Clients" -StartRange 192.168.100.100 -EndRange 192.168.100.200 -SubnetMask 255.255.255.0
Set-DhcpServerv4OptionValue -ScopeId 192.168.100.0 -Router 192.168.100.1 -DnsServer 192.168.100.10 -DnsDomain ferdi.local
```

Clients bekommen eine Adresse von .100 bis .200, dazu Gateway 192.168.100.1, DNS 192.168.100.10 und die Domäne ferdi.local. Die Lease dauert 8 Tage.

Beim Prüfen habe ich gesehen, dass der Server noch mit seiner alten IP 172.20.225.111 autorisiert war. Den Eintrag habe ich gelöscht:

```powershell
Remove-DhcpServerInDC -DnsName ferdilocal.ferdi.local -IPAddress 172.20.225.111
```

![DHCP PowerShell](13-dhcp-bereich.png)

Bild 13: Autorisierung, Bereich und Optionen

![DHCP Konsole](14-dhcp-konsole.png)

Bild 14: Die Optionen in der DHCP-Konsole

## Client in die Domäne

Als Client habe ich Windows 11 Enterprise genommen, die Testversion aus dem Microsoft Evaluation Center. Die ISO ist 7,7 GB gross. Vorher habe ich den Hash berechnet:

```powershell
Get-FileHash .\Downloads\*CLIENTENTERPRISEEVAL*.iso -Algorithm SHA256
```

![Hash](15-iso-hash.png)

Bild 15: SHA256 der Windows 11 ISO

Die VM habe ich mit PowerShell auf dem Laptop erstellt (Generation 2, 4 GB RAM, 64 GB Disk, am Switch LabNAT). Danach 2 Prozessoren eingestellt und die ISO eingelegt. Windows 11 braucht ein TPM, das musste ich extra einschalten:

```powershell
New-VM -Name "Client01" -Generation 2 -MemoryStartupBytes 4GB -SwitchName "LabNAT" -NewVHDPath "C:\ProgramData\Microsoft\Windows\Virtual Hard Disks\Client01.vhdx" -NewVHDSizeBytes 64GB
Set-VMProcessor -VMName "Client01" -Count 2
Set-VMKeyProtector -VMName "Client01" -NewLocalKeyProtector
Enable-VMTPM -VMName "Client01"
```

![Client VM](16-client-vm-erstellt.png)

Bild 16: Die Client-VM ist erstellt

Bei der Installation habe ich "Für Arbeit oder Schule einrichten" und dann "Stattdessen der Domäne beitreten" gewählt. So gibt es zuerst nur einen lokalen Benutzer (lokaladmin).

Danach habe ich geprüft, ob der Client die IP von meinem Server bekommt:

```powershell
ipconfig /all | Select-String "Hostname|IPv4|Subnetzmaske|Standardgateway|DHCP-Server|DNS-Server|Lease"
Resolve-DnsName ferdi.local -Type A
```

Er hat 192.168.100.101 vom DHCP-Server 192.168.100.10 bekommen und findet die Domäne.

![Client DHCP](17-client-dhcp.png)

Bild 17: IP vom eigenen DHCP-Server

Dann der Domäne beitreten. Der Computer wird dabei in CLIENT01 umbenannt und kommt in die OU Acme/Computer:

```powershell
Add-Computer -DomainName ferdi.local -NewName "CLIENT01" -OUPath "OU=Computer,OU=Acme,DC=ferdi,DC=local" -Credential "FERDI\Administrator" -Restart
```

Nach dem Neustart wollte ich mich als FERDI\mmuster anmelden und bekam die Meldung, dass ich keine Berechtigung für die Remoteanmeldung habe. Das Hyper-V-Fenster war im erweiterten Sitzungsmodus, und der läuft über Remotedesktop. Max Muster ist ein normaler Benutzer und darf das nicht. Ich habe unter Ansicht die erweiterte Sitzung ausgeschaltet, danach ging die Anmeldung.

![RDP Meldung](18-client-rdp-meldung.png)

Bild 18: Die Meldung im erweiterten Sitzungsmodus

Zum Schluss habe ich geprüft, wie ich angemeldet bin:

```powershell
whoami
whoami /groups | Select-String "GG_Mitarbeiter"
echo $env:LOGONSERVER
```

![Login Max Muster](19-client-domaenen-login.png)

Bild 19: Angemeldet als ferdi\mmuster, Gruppe GG_Mitarbeiter, Anmeldeserver FERDILOCAL

## Was ich gelernt habe

- Der Default Switch von Hyper-V ändert sein Netz nach einem Neustart. Für eine feste IP braucht man einen eigenen Switch mit NAT.
- Ein Domänencontroller nimmt sich selbst als DNS-Server. Für Internet-Adressen braucht er Weiterleitungen.
- Bei Netzwerkproblemen Schritt für Schritt testen: zuerst das Gateway, dann eine IP im Internet, dann DNS.
- Ein DHCP-Server in der Domäne muss im AD autorisiert sein. Nach einem IP-Wechsel bleibt der alte Eintrag stehen.
- Manche Befehle gehören auf den Hyper-V-Host und nicht in die VM.
- Lokale Anmeldung und Remotedesktop sind zwei verschiedene Rechte.
- Heruntergeladene ISOs kann man mit Get-FileHash prüfen.
