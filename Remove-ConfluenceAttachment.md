# Remove-ConfluenceAttachment

Löscht einen Confluence-Anhang.

## Syntax

```powershell
Remove-ConfluenceAttachment -AttachmentId <String> [-WhatIf] [-Confirm]
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-AttachmentId` | ID des zu löschenden Anhangs. |

## Beispiel

```powershell
Remove-ConfluenceAttachment -AttachmentId 99887
```

## Hinweise

- Unterstützt `-WhatIf`/`-Confirm` (`SupportsShouldProcess`).
- Nutzt `DELETE /wiki/api/v2/attachments/{id}`.
