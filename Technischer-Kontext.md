<br/>
![WhatsApp Image 2020-06-25 at 15 48 28](https://user-images.githubusercontent.com/43875688/86008260-cc6e8d00-ba18-11ea-9b9c-5c0139316b0f.jpeg)
<br/>
Die Software selbst besteht aus drei Komponenten:

Die GUI, dem Extractor und der Scanner API:

## GUI
Die GUI arbeitet als Vermittler zwischen der Scanner API und dem Extractor.
Dort können die Parameter für den Scanvorgang eingestellt werden und werden dann an den angewählten Scanner übergeben.

## Scanner API
Die Scan API übermittelt die in der GUI gesetzten Parameter direkt an den Scanner und speichert nach erfolgreichem Scanvorgang das entstandene Bild auf dem Dateisystem ab.

## Extractor
Dieses gescannte Bild sowie der Pfad an dem die extrahierten Bilder abgelegt werden sollen, werden dann an den Extractor übergeben.
Dieser extrahiert aus dem gescannten Bild je nach Scan x einzelne Bilddateien und speichert diese dann auf dem Filesystem ab.


 <br/>


Das ergeben sich folgende Klassendiagramme: <br/>
![Klassendiagramm](https://user-images.githubusercontent.com/43875688/86027992-a3a6c180-ba31-11ea-85f3-dfe88a8a70ab.png)



