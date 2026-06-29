# Set-ConfluenceProxyConfig

Legt ein benanntes Proxy-Profil in der Konfigurationsdatei (`ProxyConfig.json`) an oder aktualisiert es. Profile werden anschliessend in [Connect-Confluence](Connect-Confluence) per `-ProxyServer <Name>` ausgewählt (inkl. Tab-Completion).

## Syntax

```powershell
Set-ConfluenceProxyConfig -Name <String> -ProxyUrl <String> [-UseDefaultCredentials] [-ConfigPath <String>]
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-Name` | Frei wählbarer Profilname, z.B. `server-proxy` oder `client-proxy`. |
| `-ProxyUrl` | Proxy-URI, z.B. `http://proxy.firma.ch:8080`. |
| `-UseDefaultCredentials` | Profil mit den aktuellen Windows-Anmeldedaten authentifizieren. |
| `-ConfigPath` | Pfad zur Konfigurationsdatei. Standard: `<Modulstamm>\Configurations\ProxyConfig.json`. |

## Beispiele

```powershell
Set-ConfluenceProxyConfig -Name "server-proxy" -ProxyUrl "http://server-proxy.firma.ch:8080"
Set-ConfluenceProxyConfig -Name "client-proxy" -ProxyUrl "http://client-proxy.firma.ch:8080" -UseDefaultCredentials

# Verwendung
Connect-Confluence -BaseUrl "https://meinefirma.atlassian.net" -Email "ich@firma.ch" -ApiToken $Token -ProxyServer "client-proxy"
```

## Konfigurationsdatei (Beispiel)

```json
{
  "server-proxy": {
    "ProxyUrl": "http://server-proxy.firma.ch:8080",
    "UseDefaultCredentials": false
  },
  "client-proxy": {
    "ProxyUrl": "http://client-proxy.firma.ch:8080",
    "UseDefaultCredentials": true
  }
}
```

## Hinweise

- Existiert die Datei noch nicht, wird sie (inkl. Verzeichnis) automatisch angelegt.
- Ein bereits vorhandenes Profil mit demselben Namen wird überschrieben.
