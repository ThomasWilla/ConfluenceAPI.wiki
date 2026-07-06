# Connect-Confluence

Stellt eine Verbindung zu Confluence Cloud her. Unterstützt API-Token (Basic Auth) und OAuth2 Bearer Token. Muss vor allen anderen Befehlen aufgerufen werden.

## Syntax

```powershell
# API-Token (Basic Auth)
Connect-Confluence -BaseUrl <String> -Email <String> -ApiToken <Object>
    [-ProxyServer <String>] [-ProxyConfigPath <String>]
    [-ProxyUrl <String>] [-ProxyUseDefaultCredentials] [-ProxyCredential <PSCredential>]

# OAuth2 Bearer Token
Connect-Confluence -BaseUrl <String> -AccessToken <Object>
    [-ProxyServer <String>] [-ProxyConfigPath <String>]
    [-ProxyUrl <String>] [-ProxyUseDefaultCredentials] [-ProxyCredential <PSCredential>]
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-BaseUrl` | z.B. `https://deinedomain.atlassian.net`. Ein angehängtes `/wiki` wird automatisch entfernt. |
| `-Email` | Atlassian-Account-E-Mail. Nur bei Basic Auth. |
| `-ApiToken` | API-Token ([id.atlassian.com](https://id.atlassian.com/manage-profile/security/api-tokens)) als String oder SecureString. Nur bei Basic Auth. |
| `-AccessToken` | OAuth2 Bearer Access Token als String oder SecureString. Alternativ zu `-Email`/`-ApiToken`. |
| `-ProxyServer` | Name eines Proxy-Profils aus der Konfigurationsdatei, z.B. `server-proxy` oder `client-proxy`. Unterstützt Tab-Completion. Siehe [Set-ConfluenceProxyConfig](Set-ConfluenceProxyConfig). |
| `-ProxyConfigPath` | Pfad zur Proxy-Konfigurationsdatei. Standard: `<Modulstamm>\Configurations\ProxyConfig.json`. |
| `-ProxyUrl` | Alternative zu `-ProxyServer`: Proxy-URI direkt angeben. |
| `-ProxyUseDefaultCredentials` | Nur zusammen mit `-ProxyUrl`: aktuelle Windows-Anmeldedaten verwenden. |
| `-ProxyCredential` | Nur zusammen mit `-ProxyUrl`: explizite Proxy-Anmeldedaten. |

## Beispiele

```powershell
# Einfache Verbindung mit API-Token
Connect-Confluence -BaseUrl "https://meinefirma.atlassian.net" -Email "ich@firma.ch" -ApiToken (Read-Host -AsSecureString)

# OAuth2 Bearer Token
Connect-Confluence -BaseUrl "https://meinefirma.atlassian.net" -AccessToken $BearerToken

# Mit Proxy-Profil aus der Konfigurationsdatei
Connect-Confluence -BaseUrl "https://meinefirma.atlassian.net" -Email "ich@firma.ch" -ApiToken $Token -ProxyServer "client-proxy"

# Mit direkt angegebenem Proxy
Connect-Confluence -BaseUrl "https://meinefirma.atlassian.net" -Email "ich@firma.ch" -ApiToken $Token -ProxyUrl "http://proxy.firma.ch:8080" -ProxyUseDefaultCredentials
```

## Hinweise

- Wirft einen Fehler, wenn der Verbindungstest (`GET /wiki/api/v2/spaces`) fehlschlägt.
- Für den OAuth2-Flow (Bezug des Access Tokens via Authorization Code Grant) sind folgende Schritte nötig:
  1. Atlassian OAuth 2.0 App unter [developer.atlassian.com](https://developer.atlassian.com/console/myapps/) erstellen
  2. Callback-URL konfigurieren und `offline_access read:confluence-space.summary` Scopes aktivieren
  3. Access Token via Authorization Code / PKCE-Flow beziehen
  4. Token als `-AccessToken` übergeben
- Gibt ein Objekt mit `BaseUrl`, `AuthMethod` (`BasicAuth` oder `OAuth2`), `Email` und `ProxyUrl` zurück.
- Siehe auch [Disconnect-Confluence](Disconnect-Confluence).
