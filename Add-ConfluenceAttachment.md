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
- Der Multipart-Body wird intern manuell als Byte-Array gebaut (nicht über `Invoke-RestMethod -Form`, das erst ab PowerShell 6+ existiert) — funktioniert dadurch sowohl unter Windows PowerShell 5.1 als auch PowerShell 7+, inklusive Sonderzeichen in Dateiname und Kommentar.
