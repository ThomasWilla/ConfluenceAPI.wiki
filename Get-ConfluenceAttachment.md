# Get-ConfluenceAttachment

Listet die Anhänge einer Confluence-Seite auf.

## Syntax

```powershell
Get-ConfluenceAttachment -PageId <String> [-FileNameFilter <String>]
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-PageId` | ID der Seite. |
| `-FileNameFilter` | Filtert nach exaktem Dateinamen. |

## Beispiel

```powershell
Get-ConfluenceAttachment -PageId 12345

Get-ConfluenceAttachment -PageId 12345 -FileNameFilter "report.pdf"
```

## Hinweise

- Nutzt `GET /wiki/api/v2/pages/{id}/attachments`.
- Das Ergebnis enthält u.a. `id` und `_links.download`, nutzbar mit [Save-ConfluenceAttachment](Save-ConfluenceAttachment).
