# Update-ConfluencePage

Aktualisiert eine bestehende Confluence-Seite. Erstellt dabei automatisch eine neue Version (Versionsnummer wird intern ermittelt und um 1 erhöht).

## Syntax

```powershell
Update-ConfluencePage -PageId <String> -Body <String> [-Title <String>]
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-PageId` | ID der zu aktualisierenden Seite. |
| `-Title` | Neuer Titel (optional, sonst bleibt der bisherige Titel erhalten). |
| `-Body` | Neuer Inhalt im Confluence-Storage-Format. |

## Beispiel

```powershell
Update-ConfluencePage -PageId 12345 -Body "<p>Aktualisierter Inhalt</p>"
```

## Hinweise

- Ruft intern [Get-ConfluencePage](Get-ConfluencePage) auf, um die aktuelle Version und (falls `-Title` fehlt) den bisherigen Titel zu lesen.
- Nutzt `PUT /wiki/api/v2/pages/{id}`.
