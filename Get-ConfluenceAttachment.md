# Get-ConfluenceAttachment

Listet die Anhänge einer Confluence-Seite auf.

## Syntax

```powershell
Get-ConfluenceAttachment -PageId <String>
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-PageId` | ID der Seite. |

## Beispiel

```powershell
Get-ConfluenceAttachment -PageId 12345
```

## Hinweise

- Nutzt `GET /wiki/api/v2/pages/{id}/attachments`.
- Das Ergebnis enthält u.a. `id` und `_links.download`, nutzbar mit [Save-ConfluenceAttachment](Save-ConfluenceAttachment).
