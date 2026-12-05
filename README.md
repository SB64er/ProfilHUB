# Nethub Pro Max

Private Browser- und Medienverwaltung für Erwachsene (18+) – Web-App / PWA für iPhone und iPad.
Alle Daten bleiben lokal im Browser des Geräts (localStorage). Kein Server, kein Tracking.

## Live schalten (GitHub Pages)
1. Neues Repository anlegen, z. B. `nethub` (für kostenloses GitHub Pages: **Public**).
2. Alle Dateien dieses Ordners hochladen (inkl. Ordner `icons/` und Datei `.nojekyll`).
3. Settings → Pages → Source: **Deploy from a branch** → Branch `main`, Ordner `/ (root)` → Save.
4. Nach 1–2 Minuten läuft die App unter `https://<benutzername>.github.io/nethub/`.

## Auf iPhone/iPad installieren
Safari → Adresse öffnen → Teilen → **Zum Home-Bildschirm**.

## Hinweise
- Der Nethub-Browser zeigt Websites direkt in der App (iframe). Seiten, die das Einbetten verbieten, bleiben leer – Videos laufen dann über ihre Player-/Embed-Adresse im Nethub-Player.
- PIN-Sperre und automatische Backups sind im Design-Prototyp simuliert.
- Nach Updates: `CACHE`-Version in `sw.js` erhöhen, damit Geräte die neue Version laden.
