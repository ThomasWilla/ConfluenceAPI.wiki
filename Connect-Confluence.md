# Connect-Confluence

Stellt eine Verbindung zu Confluence Cloud her. Unterstützt API-Token (Basic Auth), OAuth2 Bearer Token und OAuth2 Service Accounts (Client Credentials). Muss vor allen anderen Befehlen aufgerufen werden.

## Syntax

```powershell
# API-Token (Basic Auth)
Connect-Confluence -BaseUrl <String> -Email <String> -ApiToken <Object>
    [-ProxyServer <String>] [-ProxyConfigPath <String>]
    [-ProxyUrl <String>] [-ProxyUseDefaultCredentials] [-ProxyCredential <PSCredential>]

# OAuth2 Bearer Token (bereits vorhandener Access Token, z.B. aus 3LO-Flow)
Connect-Confluence -BaseUrl <String> -AccessToken <Object>
    [-ProxyServer <String>] [-ProxyConfigPath <String>]
    [-ProxyUrl <String>] [-ProxyUseDefaultCredentials] [-ProxyCredential <PSCredential>]

# OAuth2 Service Account (Client Credentials, 2LO)
Connect-Confluence -BaseUrl <String> -ClientId <String> -ClientSecret <Object>
    [-ProxyServer <String>] [-ProxyConfigPath <String>]
    [-ProxyUrl <String>] [-ProxyUseDefaultCredentials] [-ProxyCredential <PSCredential>]
```

## Parameter

| Parameter | Beschreibung |
|---|---|
| `-BaseUrl` | z.B. `https://deinedomain.atlassian.net`. Ein angehängtes `/wiki` wird automatisch entfernt. |
| `-Email` | Atlassian-Account-E-Mail. Nur bei Basic Auth. |
| `-ApiToken` | API-Token ([id.atlassian.com](https://id.atlassian.com/manage-profile/security/api-tokens)) als String oder SecureString. Nur bei Basic Auth. |
| `-AccessToken` | OAuth2 Bearer Access Token als String, SecureString oder PSCredential (Token im Password-Feld). Alternativ zu `-Email`/`-ApiToken`. |
| `-ClientId` | Client ID eines OAuth 2.0 Service-Account-Credentials (Atlassian Administration → Directory → Service accounts). |
| `-ClientSecret` | Client Secret des Service-Account-Credentials, als String, SecureString oder PSCredential (Secret im Password-Feld). |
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

# OAuth2 Service Account (Client Credentials)
Connect-Confluence -BaseUrl "https://meinefirma.atlassian.net" -ClientId $ClientId -ClientSecret (Read-Host -AsSecureString)

# Mit Proxy-Profil aus der Konfigurationsdatei
Connect-Confluence -BaseUrl "https://meinefirma.atlassian.net" -Email "ich@firma.ch" -ApiToken $Token -ProxyServer "client-proxy"

# Mit direkt angegebenem Proxy
Connect-Confluence -BaseUrl "https://meinefirma.atlassian.net" -Email "ich@firma.ch" -ApiToken $Token -ProxyUrl "http://proxy.firma.ch:8080" -ProxyUseDefaultCredentials
```

## Hinweise

- Wirft einen Fehler, wenn der Verbindungstest (`GET /wiki/api/v2/spaces`) fehlschlägt.
- **Gescopte API-Tokens ("API tokens with scopes") und/oder Custom Domains:** Klassische (nicht gescopte) API-Tokens funktionieren mit Basic Auth direkt gegen die Site-Domain. **Gescopte Tokens funktionieren dort nicht** — die Anfrage schlägt nicht fehl, sondern läuft still als **anonymer Zugriff** (öffentliche Inhalte funktionieren, private Spaces/Seiten liefern `404`). Gescopte Tokens müssen über das Gateway `https://api.atlassian.com/ex/confluence/{cloudId}` angesprochen werden — diese URL direkt als `-BaseUrl` übergeben. Cloud-ID unauthentifiziert abrufbar über `https://deinefirma.atlassian.net/_edge/tenant_info`.
- Für den OAuth2-3LO-Flow (Bezug eines Access Tokens via Authorization Code Grant, für `-AccessToken`) sind folgende Schritte nötig:
  1. Atlassian OAuth 2.0 App unter [developer.atlassian.com](https://developer.atlassian.com/console/myapps/) erstellen
  2. Callback-URL konfigurieren und `offline_access read:confluence-space.summary` Scopes aktivieren
  3. Access Token via Authorization Code / PKCE-Flow beziehen
  4. Token als `-AccessToken` übergeben
- Für **OAuth2 Service Accounts** (`-ClientId`/`-ClientSecret`, kein Browser-Login nötig):
  1. Credential unter **Atlassian Administration → Directory → Service accounts → Create credentials** erstellen (nicht über developer.atlassian.com)
  2. Benötigte Scopes dabei direkt auswählen, u.a. `read:space:confluence` (Pflicht für den Verbindungstest), plus je nach Bedarf `read:page:confluence`, `read:attachment:confluence`, `read:label:confluence` sowie die entsprechenden `write:`/`delete:`-Scopes
  3. Der Service Account benötigt zusätzlich Produktzugriff auf Confluence auf der jeweiligen Site (wie ein normaler Nutzer)
  4. Token wird intern per `client_credentials`-Grant gegen `https://auth.atlassian.com/oauth/token` geholt und ist 60 Minuten gültig. Es wird **automatisch erneuert**, sobald es abläuft — transparent vor dem nächsten API-Call, ohne erneuten `Connect-Confluence`-Aufruf.
- **Wichtig:** OAuth2-Bearer-Tokens (sowohl `-AccessToken` als auch `-ClientId`/`-ClientSecret`) werden nicht gegen die Tenant-Domain selbst validiert. Das Modul ermittelt intern die Cloud-ID über den unauthentifizierten Endpoint `<BaseUrl>/_edge/tenant_info` und leitet alle API-Aufrufe über `https://api.atlassian.com/ex/confluence/{cloudId}/...` statt direkt über `<BaseUrl>`. Bei Basic Auth (API-Token) läuft alles weiterhin direkt über die Tenant-Domain.
- **Troubleshooting `404 Not Found` bei Schreibzugriffen** (z.B. `Update-ConfluencePage`): Funktioniert `Get-ConfluencePage` auf dieselbe Seite, scheitert aber `Update-`/`Remove-ConfluencePage` mit `404`, liegt das meist an **Seiten-Restrictions** (Seite → "..." → Restrictions) oder fehlenden Space-Permissions für den Service Account — unabhängig vom OAuth-Scope.
- **Sonderzeichen (Umlaute, Gedankenstriche, Aufzählungszeichen) in Titeln/Inhalten:** Unter Windows PowerShell 5.1 kodiert/dekodiert `Invoke-RestMethod` Request- und Response-Bodies nicht zuverlässig als UTF-8, wenn kein explizites `charset` angegeben ist. Das führte einerseits zu `400 "Invalid UTF-8 middle byte"` beim Schreiben, andererseits zu korrumpierten Sonderzeichen beim Lesen (die sich bei jedem erneuten Speichern eines unverändert übernommenen Werts weiter aufschaukeln konnten, z.B. Seitentitel mit vielen `Ã Â`-Sequenzen). Beide Richtungen sind seit [1429f48](https://github.com/ThomasWilla/ConfluenceAPI/commit/1429f48) explizit auf UTF-8 fixiert.
- Gibt ein Objekt mit `BaseUrl`, `AuthMethod` (`BasicAuth`, `OAuth2` oder `ServiceAccount`), `Email`, `ClientId`, `TokenExpiresAt` und `ProxyUrl` zurück.
- Siehe auch [Disconnect-Confluence](Disconnect-Confluence).
