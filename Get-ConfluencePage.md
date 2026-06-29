# Get-ConfluencePage

Ruft eine einzelne Seite per ID ab, oder mehrere Seiten gefiltert nach Space/Titel.

## Syntax

```powershell
Get-ConfluencePage -PageId <String> [-IncludeBody]
Get-ConfluencePage [-SpaceId <String>] [-Title <String>] [-IncludeBody]
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-PageId` | ID einer einzelnen Seite. |
| `-SpaceId` | Filtert Seiten nach Space-ID, falls keine `-PageId` angegeben ist. |
| `-Title` | Filtert nach Titel (exakte Übereinstimmung), benötigt `-SpaceId`. |
| `-IncludeBody` | Gibt den Seiteninhalt im Storage-Format mit zurück. |

## Beispiele

```powershell
# Einzelne Seite inkl. Inhalt
Get-ConfluencePage -PageId 12345 -IncludeBody

# Alle Seiten eines Space
Get-ConfluencePage -SpaceId 98765
```

## Hinweise

- Nutzt `/wiki/api/v2/pages` bzw. `/wiki/api/v2/pages/{id}`.
- Wird intern auch von [Update-ConfluencePage](Update-ConfluencePage) verwendet, um die aktuelle Versionsnummer zu ermitteln.
