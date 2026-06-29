# Save-ConfluenceAttachment

Lädt einen Confluence-Anhang herunter und speichert ihn lokal.

## Syntax

```powershell
Save-ConfluenceAttachment -AttachmentId <String> -OutFile <String>
Save-ConfluenceAttachment -DownloadLink <String> -OutFile <String>
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-AttachmentId` | ID des Anhangs (Feld `id` aus [Get-ConfluenceAttachment](Get-ConfluenceAttachment)). |
| `-DownloadLink` | Alternativ: direkter Download-Link (Feld `_links.download`). |
| `-OutFile` | Zielpfad für die gespeicherte Datei. |

## Beispiel

```powershell
$att = Get-ConfluenceAttachment -PageId 12345 | Select-Object -First 1
Save-ConfluenceAttachment -DownloadLink $att._links.download -OutFile "C:\Downloads\datei.pdf"

# Oder direkt per ID
Save-ConfluenceAttachment -AttachmentId 99887 -OutFile "C:\Downloads\datei.pdf"
```
