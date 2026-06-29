# ConfluenceAPI

PowerShell-Modul für die Confluence Cloud REST API (v2): Seiten lesen/erstellen/bearbeiten/löschen, Anhänge verwalten, Storage-Format-Konvertierung und konfigurierbarer Firmenproxy.

## Installation

```powershell
git clone https://github.com/ThomasWilla/ConfluenceAPI.git
Import-Module "C:\Pfad\zu\ConfluenceAPI\1.0.0\ConfluenceAPI.psd1"
```

## Erste Schritte

```powershell
Connect-Confluence -BaseUrl "https://deinefirma.atlassian.net" -Email "du@firma.ch" -ApiToken (Read-Host -AsSecureString)
Get-ConfluencePage -SpaceId 123456
```

Mit Proxy:

```powershell
Set-ConfluenceProxyConfig -Name "client-proxy" -ProxyUrl "http://client-proxy.firma.ch:8080" -UseDefaultCredentials
Connect-Confluence -BaseUrl "https://deinefirma.atlassian.net" -Email "du@firma.ch" -ApiToken $Token -ProxyServer "client-proxy"
```

## Befehle

| Befehl | Kurzbeschreibung |
|---|---|
| [Connect-Confluence](Connect-Confluence) | Verbindung zu Confluence Cloud herstellen (API-Token, optional Proxy) |
| [Disconnect-Confluence](Disconnect-Confluence) | Aktuelle Verbindung trennen |
| [Get-ConfluencePage](Get-ConfluencePage) | Eine oder mehrere Seiten abrufen |
| [New-ConfluencePage](New-ConfluencePage) | Neue Seite erstellen |
| [Update-ConfluencePage](Update-ConfluencePage) | Bestehende Seite aktualisieren (neue Version) |
| [Remove-ConfluencePage](Remove-ConfluencePage) | Seite löschen (Papierkorb) |
| [Get-ConfluenceAttachment](Get-ConfluenceAttachment) | Anhänge einer Seite auflisten |
| [Add-ConfluenceAttachment](Add-ConfluenceAttachment) | Datei als Anhang hochladen |
| [Save-ConfluenceAttachment](Save-ConfluenceAttachment) | Anhang lokal herunterladen |
| [Remove-ConfluenceAttachment](Remove-ConfluenceAttachment) | Anhang löschen |
| [ConvertTo-ConfluenceStorageFormat](ConvertTo-ConfluenceStorageFormat) | Text/Markdown/HTML in Confluence-Storage-Format umwandeln |
| [Set-ConfluenceProxyConfig](Set-ConfluenceProxyConfig) | Proxy-Profil in der Konfigurationsdatei anlegen/aktualisieren |

## Struktur

```
ConfluenceAPI/
├── Configurations/
│   └── ProxyConfig.json        # Benannte Proxy-Profile (server-proxy, client-proxy, ...)
└── 1.0.0/
    ├── ConfluenceAPI.psd1
    ├── ConfluenceAPI.psm1
    ├── Public/                 # Eine Funktion pro Datei, wird exportiert
    └── Private/                # Interne Hilfsfunktionen (API-Wrapper, Proxy-Auflösung)
```
