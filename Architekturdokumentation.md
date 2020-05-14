## Einführung und Ziele
Die Software soll dem Benutzer ermöglichen schnell und effizient Bilder zu digitalisieren.
Um nicht mehr jedes Bild einzeln scannen zu müssen, ermöglicht die Software ein automatisiertes Erkennen von mehreren Bildern und speichert diese als getrennt Bilddateien ab. 
## Aufgabenstellung
Bei Einlage von mehreren Bilddateien in den Scanner soll die Software diese zu eigenen Bilddateien extrahieren und abspeichern. Optionen werden über die GUI verwaltet.

Userstories:

| Name              | Starten des Programms  |
| ----------------- | ------------- |
| Kurzbeschreibung  | Bei Starten des Programms sollen dem User über eine GUI folgende Auswahlmöglichkeiten zur                        Verfügung stehen:<br/>- Auswahl der verfügbaren Scanner<br/>- Speicherort<br/>- Bildqualität<br/>- Möglichkeit in den Expertenmodus zu gelangen<br/>- Start Button zum Scan-Beginn<br/>  |
| Akteur  | Benutzer  |
| Eingehende Informationen  | -  |
| Ergebnisse  | Die GUI steht zur Verfügung und der User kann die Auswahlfelder bearbeiten </br>Die verfügbaren Scanner sind auswählbereit  |
| Nachbedingung  | Berarbeitete Speicherpfade oder Scanner stehen beim nächsten Start der Anwendung zur Verfügung  |
| Ablauf  | 1.	Der User startet das Programm <br/>2. Die verfügbaren Scanner werden im System gesucht<br/>3. Die verfügbaren Scanner werden über das Dropdown auswählbar gemacht<br/>4.	Eventuell zuvor gewählte Daten werden wieder zur Verfügung gestellt  |

<br/>
| Name              | Expertenmodus  |
| ----------------- | ------------- |
| Kurzbeschreibung  | Über die GUI wird eine Checkbox „Expertenmodus“ zur Verfügung stellt. Wird diese angewählt stehen zusätzlich folgende Werte zur Auswahl:<br/>- Bildqualität<br/>- Speicherort<br/>- Bildqualität<br/>- Farbformat<br/>-	Farbtiefe<br/>  |
| Akteur  | Benutzer  |
| Eingehende Informationen  | Boolean Wert für Checkbox  |
| Ergebnisse  | Die zusätzlichen Felder stehen zur Verfügung bzw. verschwinden  |
| Nachbedingung  | - |
| Ablauf  | 1. Der User wählt die Checkbox an <br/>2. Zusätzliche Felder werden angezeigt<br/>3. Beim Start Button werden diese in die Bearbeitung miteinbezogen  |

<br/>
| Name              | Start Button in GUI  |
| ----------------- | ------------- |
| Kurzbeschreibung  | Über die GUI wird eine Button „Start“ zur Verfügung gestellt. Wird dieser angewählt startet der Scan und Verarbeitungsjob. |
| Akteur  | Benutzer  |
| Eingehende Informationen  | - |
| Ergebnisse  | Bilddateien liegen in Speicherort, wurden mehrere in den Scanner gelegt hat das Programm diese erkannt und extrahiert. |
| Nachbedingung  | - |
| Ablauf  | 1. Der User drückt Start-Button <br/>2. Die Software sendet eventuell über den Expertenmodus gesetzte Informationen an den Scanner<br/>3. Der Scanner verarbeitet die in den Scanner gelegten Bilder <br/> 4. Der Scanner sendet diese an die Software <br/> 5. Die Software extrahiert diese zu verschiedenen Bilder <br/> 6. Die Software speichert die verschiedenen Bilddateien an den Speicherort |
<br/>