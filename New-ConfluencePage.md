# New-ConfluencePage

Erstellt eine neue Confluence-Seite.

## Syntax

```powershell
New-ConfluencePage -SpaceId <String> -Title <String> -Body <String> [-ParentId <String>]
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-SpaceId` | ID des Ziel-Space. |
| `-Title` | Titel der neuen Seite. |
| `-Body` | Inhalt im Confluence-Storage-Format (XHTML). Siehe [ConvertTo-ConfluenceStorageFormat](ConvertTo-ConfluenceStorageFormat). |
| `-ParentId` | Optionale Parent-Seiten-ID, um die Seite unterhalb einer anderen Seite anzulegen. |

## Beispiele

```powershell
New-ConfluencePage -SpaceId 98765 -Title "Neue Seite" -Body "<p>Hallo Welt</p>"

# Mit reinem Text statt HTML
$body = ConvertTo-ConfluenceStorageFormat -InputText "Erste Zeile`nZweite Zeile" -PlainText
New-ConfluencePage -SpaceId 98765 -Title "Neue Seite" -Body $body -ParentId 12340
```

## Hinweise

- Nutzt `POST /wiki/api/v2/pages`.
