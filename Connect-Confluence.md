# Connect-Confluence

Stellt eine Verbindung zu Confluence Cloud her (API-Token-Auth). Muss vor allen anderen Befehlen aufgerufen werden.

## Syntax

```powershell
Connect-Confluence -BaseUrl <String> -Email <String> -ApiToken <Object>
    [-ProxyServer <String>] [-ProxyConfigPath <String>]
    [-ProxyUrl <String>] [-ProxyUseDefaultCredentials] [-ProxyCredential <PSCredential>]
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-BaseUrl` | z.B. `https://deinedomain.atlassian.net`. Ein angehängtes `/wiki` wird automatisch entfernt. |
| `-Email` | Atlassian-Account-E-Mail. |
| `-ApiToken` | API-Token ([id.atlassian.com](https://id.atlassian.com/manage-profile/security/api-tokens)) als String oder SecureString. |
| `-ProxyServer` | Name eines Proxy-Profils aus der Konfigurationsdatei, z.B. `server-proxy` oder `client-proxy`. Unterstützt Tab-Completion. Siehe [Set-ConfluenceProxyConfig](Set-ConfluenceProxyConfig). |
| `-ProxyConfigPath` | Pfad zur Proxy-Konfigurationsdatei. Standard: `<Modulstamm>\Configurations\ProxyConfig.json`. |
| `-ProxyUrl` | Alternative zu `-ProxyServer`: Proxy-URI direkt angeben. |
| `-ProxyUseDefaultCredentials` | Nur zusammen mit `-ProxyUrl`: aktuelle Windows-Anmeldedaten verwenden. |
| `-ProxyCredential` | Nur zusammen mit `-ProxyUrl`: explizite Proxy-Anmeldedaten. |

## Beispiele

```powershell
# Einfache Verbindung
Connect-Confluence -BaseUrl "https://meinefirma.atlassian.net" -Email "ich@firma.ch" -ApiToken (Read-Host -AsSecureString)

# Mit Proxy-Profil aus der Konfigurationsdatei
Connect-Confluence -BaseUrl "https://meinefirma.atlassian.net" -Email "ich@firma.ch" -ApiToken $Token -ProxyServer "client-proxy"

# Mit direkt angegebenem Proxy
Connect-Confluence -BaseUrl "https://meinefirma.atlassian.net" -Email "ich@firma.ch" -ApiToken $Token -ProxyUrl "http://proxy.firma.ch:8080" -ProxyUseDefaultCredentials
```

## Hinweise

- Wirft einen Fehler, wenn der Verbindungstest (`GET /wiki/api/v2/spaces`) fehlschlägt.
- Siehe auch [Disconnect-Confluence](Disconnect-Confluence).
