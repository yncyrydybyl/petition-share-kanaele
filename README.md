# Petitionsplattformen & ihre Share-Kanäle

Ein Vergleich von **14 Petitionsplattformen** und der Frage: Über welche
sozialen Netzwerke kann man eine Petition dort teilen — X, Mastodon, Bluesky,
Instagram, WhatsApp & Co.?

🔗 **Live:** https://yncyrydybyl.github.io/petition-share-kanaele/

## Was drinsteckt

- **Screenshot + Kanal-Liste je Plattform** mit Links zur Plattform und zur
  untersuchten Beispiel-Petition.
- **Kennzahlen** auf einen Blick (z. B. 7/14 mit Bluesky-Button, 6/14 ohne X).
- **Hintergrund-Abschnitt** „Warum verschwindet der X-Button?“ mit den
  Argumenten der Kampagnenseite [xodus.online](https://xodus.online/where-to/#alternatives)
  und einem Vergleich Mastodon ↔ Bluesky.

## Wichtigste Befunde

- **Facebook, WhatsApp und E-Mail** sind der De-facto-Standard fast überall.
- **Bluesky ist der Aufsteiger** (7 von 14 Plattformen), während **X/Twitter von
  den aktivismus-nahen Plattformen entfernt wurde** (openPetition, WeAct, MoveOn,
  #aufstehn, innn.it, Eko).
- **Mastodon** bietet einzig **openPetition.de** — über den Dienst
  `mastodonshare.com`.
- **Instagram-Sharing** ist selten (Change.org, innn.it, Eko), weil Instagram
  keinen Web-Share-Intent hat; innn.it umgeht das mit einer herunterladbaren
  Petitions-Grafik.
- **GoPetition** bindet noch das Sharing-Widget *AddThis* ein, dessen Server
  aber abgeschaltet ist — es funktioniert kein einziger Share-Button.

## Methodik

Pro Plattform wurde je eine echte Petitionsseite abgerufen und deren HTML bzw.
JavaScript auf Share-Intents (`bsky.app/intent/compose`, `facebook.com/sharer`,
`mastodonshare.com` …) und Share-Button-Konfigurationen untersucht. Reine
„Folge uns“-Links im Footer zählen nicht als Share-Funktion. Stand der Erhebung:
11.–13. Juli 2026.

Der ausführliche Rohbericht liegt in [`sharing-plattformen.md`](sharing-plattformen.md).

## Struktur

```
index.html              # die Vergleichsseite (GitHub Pages Entry Point)
assets/                 # Screenshots der Plattformen
sharing-plattformen.md  # ausführlicher Rechercheberich
```

## Lokal ansehen

```bash
python3 -m http.server 8000
# dann http://localhost:8000 öffnen
```

Die Seite ist statisch, kommt ohne Build-Schritt und ohne externe Abhängigkeiten
aus und unterstützt helles wie dunkles Design.
