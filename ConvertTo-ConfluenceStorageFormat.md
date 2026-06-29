# ConvertTo-ConfluenceStorageFormat

Wandelt Text oder einfaches HTML in das Confluence-Storage-Format (XHTML) um, das `New-ConfluencePage`/`Update-ConfluencePage` als `-Body` erwarten.

## Syntax

```powershell
ConvertTo-ConfluenceStorageFormat -InputText <String> [-PlainText]
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-InputText` | Der zu konvertierende Text bzw. das HTML-Fragment. Unterstützt Pipeline-Eingabe. |
| `-PlainText` | Behandelt `-InputText` als reinen Text statt als HTML: jede Zeile wird zu einem eigenen `<p>`-Absatz, Sonderzeichen werden escaped. |

## Verhalten

- **Mit `-PlainText`**: Zeilenumbrüche werden in Absätze (`<p>...</p>`) umgewandelt, leere Zeilen entfernt, Sonderzeichen wie `<`, `>`, `&` HTML-encodiert.
- **Ohne `-PlainText`**: Der Input wird als bereits gültiges (X)HTML/Storage-Markup behandelt und nur grob auf Wohlgeformtheit geprüft (wirft einen Fehler bei ungültigem XML).

## Beispiele

```powershell
ConvertTo-ConfluenceStorageFormat -InputText "Zeile 1`nZeile 2" -PlainText
# <p>Zeile 1</p><p>Zeile 2</p>

ConvertTo-ConfluenceStorageFormat -InputText "<p>Schon <b>HTML</b></p>"
# <p>Schon <b>HTML</b></p>
```
