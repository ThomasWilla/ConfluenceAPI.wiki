# ConvertTo-ConfluenceStorageFormat

Wandelt Text, Markdown oder einfaches HTML in das Confluence-Storage-Format (XHTML) um, das `New-ConfluencePage`/`Update-ConfluencePage` als `-Body` erwarten.

## Syntax

```powershell
ConvertTo-ConfluenceStorageFormat -InputText <String> [-PlainText]
ConvertTo-ConfluenceStorageFormat -InputText <String> [-Markdown]
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-InputText` | Der zu konvertierende Text bzw. das HTML/Markdown-Fragment. Unterstützt Pipeline-Eingabe. |
| `-PlainText` | Behandelt `-InputText` als reinen Text statt als HTML: jede Zeile wird zu einem eigenen `<p>`-Absatz, Sonderzeichen werden escaped. |
| `-Markdown` | Behandelt `-InputText` als Markdown: Überschriften, Listen, Tabellen und Inline-Formatierung werden in Storage-Format umgewandelt. Kann nicht zusammen mit `-PlainText` verwendet werden. |

## Verhalten

- **Mit `-PlainText`**: Zeilenumbrüche werden in Absätze (`<p>...</p>`) umgewandelt, leere Zeilen entfernt, Sonderzeichen wie `<`, `>`, `&` HTML-encodiert.
- **Mit `-Markdown`**: Der Text wird anhand von Leerzeilen in Blöcke zerlegt, je Block erkannt und umgewandelt:
  - `# Text` bis `###### Text` → `<h1>`–`<h6>`
  - `- Text` / `* Text` / `+ Text` → `<ul><li>`
  - `1. Text` → `<ol><li>`
  - Tabellenzeilen (`| A | B |` mit optionaler `|---|---|`-Trennzeile, oder Confluence-Stil `||A||B||`) → `<table><tbody><tr><th>/<td>`
  - Alles andere → `<p>`-Absatz, mehrere Zeilen im selben Block werden mit `<br/>` verbunden

  Innerhalb von Absätzen, Listenpunkten und Tabellenzellen wird zusätzlich Inline-Markdown umgewandelt: `**fett**`/`__fett__` → `<strong>`, `*kursiv*`/`_kursiv_` → `<em>`, `` `code` `` → `<code>`, `[Text](URL)` → `<a href="URL">Text</a>`. Sonderzeichen werden dabei HTML-encodiert.
- **Ohne `-PlainText`/`-Markdown`**: Der Input wird als bereits gültiges (X)HTML/Storage-Markup behandelt und nur grob auf Wohlgeformtheit geprüft (wirft einen Fehler bei ungültigem XML).

## Beispiele

```powershell
ConvertTo-ConfluenceStorageFormat -InputText "Zeile 1`nZeile 2" -PlainText
# <p>Zeile 1</p><p>Zeile 2</p>

ConvertTo-ConfluenceStorageFormat -InputText "<p>Schon <b>HTML</b></p>"
# <p>Schon <b>HTML</b></p>
```

### Markdown-Tabelle (Confluence-Stil `||...||`)

```powershell
$md = "||Tenant||Beschreibung||`n| Prod | Produktion |`n| Test | Testumgebung |"
ConvertTo-ConfluenceStorageFormat -InputText $md -Markdown
# <table><tbody><tr><th>Tenant</th><th>Beschreibung</th></tr><tr><td>Prod</td><td>Produktion</td></tr><tr><td>Test</td><td>Testumgebung</td></tr></tbody></table>
```

### Markdown-Tabelle aus PowerShell-Objekten erzeugen

```powershell
$ConfluenceTableHeader = "||Tenant||Beschreibung||VR Name||IP Subnet||EPG Count||"
$ConfluenceTableContent = foreach ($_result in ($result | Sort-Object -Property Tenant)) {
    "`n| $($_result.Tenant) | $($_result.TenanDetailst) | $($_result.VRF_Name) | $($_result.VRF_prefix) | $($_result.EPG_Count) |"
}

$Markdown = $ConfluenceTableHeader + ($ConfluenceTableContent -join "")
$TableStorage = $Markdown | ConvertTo-ConfluenceStorageFormat -Markdown

# Kombination mit Roh-XML (z.B. Confluence-Makros) per einfacher String-Verkettung:
$ConfluenceContent = $PluginIncludeStart + $TableStorage + $PluginIncludeEnd
Update-ConfluencePage -PageId 198444510 -Body $ConfluenceContent | Out-Null
```

### Überschriften, Listen und Inline-Formatierung

```powershell
$md = @'
# Ueberschrift

Ein Absatz mit **fett**, *kursiv* und `code` sowie einem [Link](https://example.com).

- Punkt 1
- Punkt 2
'@
ConvertTo-ConfluenceStorageFormat -InputText $md -Markdown
# <h1>Ueberschrift</h1><p>Ein Absatz mit <strong>fett</strong>, <em>kursiv</em> und <code>code</code> sowie einem <a href="https://example.com">Link</a>.</p><ul><li>Punkt 1</li><li>Punkt 2</li></ul>
```
