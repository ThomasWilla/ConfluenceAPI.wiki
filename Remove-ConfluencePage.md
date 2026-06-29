# Remove-ConfluencePage

Löscht eine Confluence-Seite (verschiebt sie in den Papierkorb).

## Syntax

```powershell
Remove-ConfluencePage -PageId <String> [-WhatIf] [-Confirm]
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-PageId` | ID der zu löschenden Seite. |

## Beispiel

```powershell
Remove-ConfluencePage -PageId 12345
```

## Hinweise

- Unterstützt `-WhatIf`/`-Confirm` (`SupportsShouldProcess`).
- Nutzt `DELETE /wiki/api/v2/pages/{id}`.
