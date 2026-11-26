# Xert Ride — iPhone Web-App

## Enthalten
- `index.html`: responsive Dashboard mit OAuth 2.0 Authorization Code + PKCE
- `manifest.webmanifest`: PWA-Metadaten
- `sw.js`: einfacher Offline-Cache für die App-Oberfläche

## Vor dem echten Login erforderlich
1. Die Dateien auf einer HTTPS-Adresse hosten (z. B. eigener Webspace oder GitHub Pages mit eigener Domain).
2. Xert um eine OAuth-Client-Registrierung als Browser-/Mobile-App **ohne Client Secret, mit PKCE** bitten.
3. Xert muss die exakte Redirect-URL (z. B. `https://deine-domain.example/`) und den Web-Origin registrieren.
4. Die ausgestellte Client-ID in der App eintragen. Die Redirect-URL muss exakt mit der registrierten URL übereinstimmen.
5. Die App auf dem iPhone in Safari öffnen → Teilen → Zum Home-Bildschirm.

## Verwendete Scopes
`profile training:read workouts:read activities:read calendar:read`

## Sicherheit / Grenzen
- Kein Xert-Passwort und kein Client Secret werden abgefragt oder gespeichert.
- Access-/Refresh-Token liegen nur in `sessionStorage` der Browser-Sitzung.
- Xert begrenzt Apps ohne Secret auf die in der API-Dokumentation beschriebenen Endpunkte. Zusätzliche Funktionen brauchen passende Scopes/Freigaben.
- Diese Version zeigt Fitness-Signatur, Trainingsstatus, heutige XSS und das Workout des Tages. Sie ist ein funktionsfähiger Frontend-Startpunkt, aber noch kein von Xert registrierter oder gehosteter Dienst.
- Vor öffentlicher Nutzung: OAuth-Redirect, CORS, Token-Refresh und API-Antworten mit dem von Xert ausgestellten Client testen. Bei Bedarf Token-Speicherung und Logout/Revocation härten.

API-Dokumentation: https://www.xertonline.com/API.html
