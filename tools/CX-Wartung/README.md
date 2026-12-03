# CX-Wartung

Automatisiert Wartungsarbeiten an HPE Aruba Networking CX Switches über SSH: Firmware-Updates in Wellen, Backups und Grundkonfiguration. Jede Aufgabe ist eine eigene **Phase**, die einzeln gestartet und danach geprüft wird.

## Voraussetzungen

- Windows PowerShell 5.1 oder PowerShell 7 (im Einsatz getestet mit PowerShell 7)
- Modul [Posh-SSH](https://www.powershellgallery.com/packages/Posh-SSH). Fehlt es, installiert das Skript es beim ersten Start für den aktuellen Benutzer.
- SSH-Zugang mit Administratorrechten auf allen Switches
- Für Firmware-Updates: TFTP-Server im Management-Netz (z. B. Tftpd64) mit den `.swi`-Images im Stammverzeichnis

## Schnellstart

```powershell
# Arbeitsordner für den Kunden anlegen (kopiert Beispiel-CSVs)
& "$HOME\Tools\HPEArbua\tools\CX-Wartung\New-CXWorkspace.ps1" -Path C:\Kunden\Musterfirma\Switches
cd C:\Kunden\Musterfirma\Switches
# switches.csv anpassen, dann:
& "$HOME\Tools\HPEArbua\tools\CX-Wartung\CX-Wartung.ps1" -Phase Backup -DryRun
& "$HOME\Tools\HPEArbua\tools\CX-Wartung\CX-Wartung.ps1" -Phase Backup
```

Tipp: Für kürzere Aufrufe einen Alias setzen.

```powershell
Set-Alias cxw "$HOME\Tools\HPEArbua\tools\CX-Wartung\CX-Wartung.ps1"
cxw -Phase Backup
```

## Eingabedateien

Alle Dateien liegen im Arbeitsordner, Trennzeichen ist das Semikolon. Vorlagen stehen in [`examples/`](examples/).

### switches.csv (Pflicht)

| Spalte | Bedeutung |
|---|---|
| `IP` | Management-IP |
| `Name` | Hostname (Phase `Hostname` setzt ihn), max. 32 Zeichen, nur `A-Z a-z 0-9 - _` |
| `Typ` | `Core` oder `Access`. Alles außer `Core` gilt als Access (z. B. `6100`, `6000`). Bestimmt, welches Image und welche Neustart-Phase greift. |
| `STP` | Spanning-Tree-Priority: Vielfaches von 4096, 0 bis 61440. Der niedrigste Wert muss der gewünschte Root sein. |
| `Gruppe` | Frei wählbare Nummer. Neustart-Phasen arbeiten Gruppe für Gruppe ab, `-Gruppe` filtert darauf. |
| `Aktiv` | `ja` / `nein`. Nur aktive Zeilen werden bearbeitet. |
| `Inventar` | optional, Inventarnummer → `snmp-server system-contact` |
| `Rack` | optional, Standort/Rack → `snmp-server system-location` |

Die Reihenfolge der Zeilen ist die Bearbeitungsreihenfolge innerhalb einer Gruppe.

### vlans.csv (VLAN-Phasen)

`ID;Name`. IDs 2 bis 4094, Namen max. 32 Zeichen, nur `A-Z a-z 0-9 - _`. Die Datei ist der Soll-Stand: `VlanSet` und `VlanRemove` schreiben sie selbst fort.

### trunks.csv (VLAN-Phasen)

`IP;Ports`. Kommagetrennte Ports je Switch (z. B. `1/1/49,1/1/50`). Diese Ports werden zu Trunks mit `native 1` und allen VLANs aus `vlans.csv` plus VLAN 1. **Achtung:** `vlan trunk native` macht aus einem Access-Port einen Trunk. Fehlt die Datei, werden nur VLANs angelegt und keine Ports angefasst.

## Phasen

| Phase | Wirkung | Neustart |
|---|---|---|
| `Backup` | Sichert running-config, LLDP-Nachbarn, Version, Images, Transceiver, Interface-Übersicht und `show system` nach `.\backup\<Zeitstempel>\`. Nur lesend; nicht erreichbare Switches werden am Ende gemeldet. | nein |
| `Stage1` | Access: Image Welle 1 → **secondary**. Core: Core-Image → **secondary**. Überspringt Switches, auf denen die Version schon liegt, und wartet auf die SHA-Prüfung. | nein |
| `Stage2` | Access: erst `boot set-default secondary`, danach Image Welle 2 → **primary**. | nein |
| `Welle1` | Access: `boot system secondary` | **ja** |
| `Welle2` | Access: `boot system primary` | **ja** |
| `Cores` | Cores einzeln nacheinander: `boot system secondary`. Beim zweiten Core erst nach erfolgreichem ersten. | **ja** |
| `Hostname` | `hostname <Name>` aus der CSV | nein |
| `Basis` | Default-Route, DNS, NTP (`iburst`), Zeitzone; prüft die Default-Route | nein |
| `Banner` | Leerer Login-Banner (ersetzt den HPE-Standardtext), entfernt den Exec-Banner | nein |
| `Inventar` | `Rack` → system-location, `Inventar` → system-contact | nein |
| `STP` | `spanning-tree priority` aus der CSV; prüft danach Bridge- und Root-Priority | nein |
| `VLAN` | Gleicht alle VLANs aus `vlans.csv` ab (anlegen, Namen setzen) und stellt die Ports aus `trunks.csv` auf Trunk. Mit Auto-Rollback, siehe [VLANs pflegen](#vlans-pflegen). | nein |
| `VlanSet` | Ein VLAN hinzufügen oder umbenennen: `-VlanId`, `-VlanName`. Trägt es in `vlans.csv` ein und bringt es auf alle Switches und Trunks. | nein |
| `VlanRemove` | Ein VLAN entfernen: `-VlanId`. Prüft vorher alle Switches und bricht ab, wenn noch Ports im VLAN sind. Nimmt es von allen Trunks, löscht es und streicht es aus `vlans.csv`. | nein |
| `Passwort` | Neues Passwort für den angemeldeten Benutzer. Abfrage zweimal verdeckt, nie im Log. Nach jedem Switch Login-Test mit dem neuen Passwort, beim ersten Fehler Abbruch. | nein |

Jede ändernde Phase speichert mit `write memory`. Die VLAN-Phasen speichern erst nach bestandener Prüfung.

## Parameter

| Parameter | Standard | Verwendung |
|---|---|---|
| `-Phase` | – | Pflicht |
| `-DryRun` | aus | Zeigt nur, was passieren würde. Keine Verbindung, keine Änderung. |
| `-Only <IP>` | – | Nur dieser Switch |
| `-Gruppe <n>` | – | Nur diese Gruppe |
| `-SwitchCsv`, `-VlanCsv`, `-TrunkCsv` | `.\switches.csv` usw. | Andere Dateinamen |
| `-Tftp` | – | Pflicht für `Stage1`/`Stage2` |
| `-ImageAccessWelle1`, `-ImageAccessWelle2`, `-ImageCore` | – | Dateinamen der Images auf dem TFTP-Server |
| `-VersionAccessWelle1`, `-VersionAccessWelle2`, `-VersionCore` | aus Image-Name | Erwartete Version, z. B. `10.16.1060`. Bei Stage-Phasen aus dem Dateinamen abgeleitet (`PL_10_16_1060.swi` → `10.16.1060`), bei Neustart-Phasen anzugeben. |
| `-VlanId`, `-VlanName` | – | Das eine VLAN für `VlanSet` (beide) und `VlanRemove` (nur `-VlanId`) |
| `-RollbackMin` | `5` | VLAN-Phasen: Minuten bis zum automatischen Rollback ohne Bestätigung, 1 bis 60. `0` schaltet `checkpoint auto` ab. |
| `-Gateway`, `-Dns` | – | Pflicht für `Basis` |
| `-Ntp` | `pool.ntp.org` | `Basis` |
| `-Timezone` | `europe/berlin` | `Basis` |

## Ablauf Firmware-Update

Vorher in den Release Notes den **Upgrade-Pfad** prüfen. Ältere Versionen brauchen teils eine Zwischenversion. Dafür gibt es zwei Wellen.

**Mit Zwischenversion** (z. B. Access 10.11 → 10.13 → 10.16, Cores direkt):

```powershell
cxw -Phase Backup
cxw -Phase Stage1 -Tftp 10.0.0.5 -ImageAccessWelle1 PL_10_13_1190.swi -ImageCore FL_10_16_1060.swi
cxw -Phase Stage2 -Tftp 10.0.0.5 -ImageAccessWelle2 PL_10_16_1060.swi -VersionAccessWelle1 10.13
# --- Wartungsfenster ---
cxw -Phase Welle1 -VersionAccessWelle1 10.13 -VersionAccessWelle2 10.16 -Gruppe 1
cxw -Phase Welle2 -VersionAccessWelle2 10.16 -Gruppe 1
cxw -Phase Cores  -VersionCore 10.16
```

**Ohne Zwischenversion:** nur `Stage1` und `Welle1` mit der Zielversion, `Stage2` und `Welle2` entfallen.

Die Stage-Phasen starten nichts neu und können vorab im laufenden Betrieb erfolgen. Jede Phase zuerst mit `-DryRun` und danach mit `-Only <IP>` an einem Switch testen.

## VLANs pflegen

Erstausrollen bzw. kompletter Abgleich nach `vlans.csv` und `trunks.csv`:

```powershell
cxw -Phase VLAN -DryRun
cxw -Phase VLAN -Only 10.0.10.22      # Pilot an einem Switch
cxw -Phase VLAN -Gruppe 1
```

Nur VLANs anlegen, ohne einen Port anzufassen (z. B. als erster, risikofreier Schritt):

```powershell
cxw -Phase VLAN -TrunkCsv .\ohne.csv
```

Später ein einzelnes VLAN auf allen Switches hinzufügen, umbenennen oder entfernen:

```powershell
cxw -Phase VlanSet    -VlanId 50 -VlanName Gaeste      # neu, oder neuer Name für eine vorhandene ID
cxw -Phase VlanRemove -VlanId 50
```

**So arbeiten die VLAN-Phasen je Switch:**

1. `checkpoint auto <RollbackMin>` startet den Rückfall-Timer des Switches.
2. Die Änderung wird eingespielt.
3. Das Skript baut eine **neue** SSH-Verbindung auf und prüft: Sind alle VLANs da, sind die Trunk-Ports Trunks mit `native 1`, und führen sie alle VLANs (bzw. das entfernte nicht mehr)?
4. Nur dann folgen `checkpoint auto confirm` und `write memory`.

Kommt die neue Verbindung nicht zustande oder stimmt die Prüfung nicht, wird nichts bestätigt und nichts gespeichert. Der Switch stellt nach Ablauf der Zeit selbst den alten Stand wieder her, und das Skript stoppt.

**Hinweise:**

- `VlanSet` schickt nur das eine VLAN und setzt auf den Trunks die vollständige Liste. Es setzt voraus, dass `-Phase VLAN` vorher einmal komplett gelaufen ist.
- `VlanRemove` nimmt das VLAN von **allen** Trunks, die es führen, also auch von solchen, die nicht in `trunks.csv` stehen. Ports, die das VLAN als Access- oder Native-VLAN nutzen, müssen vorher umgestellt werden. VLAN 1 wird nie entfernt.
- Eine VLAN-ID ändern heißt: entfernen und neu setzen.
- Mit `-Only` oder `-Gruppe` ändert `VlanRemove` die `vlans.csv` nicht, weil das VLAN dann noch auf anderen Switches liegt.
- Die Trunk-Umstellung behält VLAN 1 untagged. Liegt das Management in einem anderen VLAN, die `trunks.csv` erst an einem einzelnen Switch testen.

## Sicherheitsnetz

- **Auto-Rollback bei VLAN-Änderungen:** `checkpoint auto` auf dem Switch, Bestätigung erst nach Prüfung über eine neue Verbindung (siehe [VLANs pflegen](#vlans-pflegen)).
- **Vorabprüfung:** Vor jedem Neustart prüft das Skript auf allen Zielen, ob die Ziel-Partition die erwartete und fertig verifizierte Version enthält. Passt ein Switch nicht, bricht es ab, bevor irgendein Switch neu startet.
- **Kein Downgrade:** Switches, die schon mit der Zielversion laufen, werden übersprungen.
- **Bestätigung:** Vor jedem Neustart und jeder Gruppe muss `JA` eingegeben werden (Groß-/Kleinschreibung beachten).
- **Gruppenweise:** Fällt nach einer Gruppe ein Switch aus oder kommt mit falscher Version hoch, startet keine weitere Gruppe.
- **Fallback:** Auf der jeweils anderen Partition bleibt eine ältere Version liegen (bei zwei Wellen die Zwischenversion), auf die per `boot system` zurückgewechselt werden kann.
- **Log:** Jeder Lauf schreibt ein Transcript nach `.\logs\`.

## Praxistipps

- Alle Switches einer Gruppe starten **nahezu gleichzeitig** neu. Gruppen so schneiden, dass der Admin-PC während des Neustarts weiter die übrigen Switches erreicht (Cores immer als eigene Gruppe bzw. über `-Phase Cores`).
- Nach dem Kopieren prüft der Switch das Image im Hintergrund (`SHA-256: Verifying`). Das Skript wartet darauf. Ein Neustart auf eine Partition im Verifying-Zustand wird verweigert.
- Neuere Hardware-Revisionen setzen teils eine Mindestversion voraus und lehnen ältere Images ab (z. B. CX 6000 R8N89**B** erst ab 10.16). Bei einem Fehler beim Kopieren zuerst die Release Notes zur Hardware prüfen.
- Ändert sich die IP eines Switches, passt der gespeicherte SSH-Hostkey nicht mehr: `Remove-SSHTrustedHost <IP>`.
- `-Gruppe` und `-Only` lassen sich kombinieren, um eine Phase gezielt zu wiederholen.
- Die Passwort-Phase setzt das Kennwort mit `user <name> group administrators password plaintext …`. Für Konten in einer anderen Gruppe ist sie nicht gedacht.
