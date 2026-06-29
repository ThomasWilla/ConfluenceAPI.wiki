# Add-ConfluenceAttachment

Lädt eine lokale Datei als Anhang zu einer Confluence-Seite hoch.

## Syntax

```powershell
Add-ConfluenceAttachment -PageId <String> -FilePath <String> [-Comment <String>]
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-PageId` | ID der Zielseite. |
| `-FilePath` | Pfad zur hochzuladenden Datei. |
| `-Comment` | Optionaler Kommentar zum Anhang. |

## Beispiel

```powershell
Add-ConfluenceAttachment -PageId 12345 -FilePath "C:\Dateien\bericht.pdf" -Comment "Aktueller Stand"
```

## Hinweise

- Nutzt aus Kompatibilitätsgründen die Confluence-v1-API (`POST /wiki/rest/api/content/{id}/child/attachment`) für den Multipart-Upload, nicht v2.
