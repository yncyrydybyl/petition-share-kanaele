# Sharing-Funktionen von Petitionsplattformen

Stand: 2026-07-11. Methode: statische Analyse des HTML/JavaScript je einer live abgerufenen
Beispiel-Petitionsseite pro Plattform (Share-Intent-URLs, Share-Button-Konfigurationen,
i18n-Schlüssel). Follow-Links im Footer („Folge uns auf …") wurden bewusst NICHT als
Share-Funktion gezählt.

## Übersichtsmatrix

| Plattform | X/Twitter | Facebook | Messenger | WhatsApp | Telegram | Signal | Mastodon | Bluesky | Instagram | TikTok | LinkedIn | SMS | E-Mail | Link kopieren | Native Share (Web-Share-API) | Sonstiges |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **Change.org** | ✅ | ✅ | ✅ | ✅ | – | – | – | – | ✅ | – | – | ✅ | ✅ | ✅ | ✅ | |
| **openPetition.de** | ❌ (entfernt) | ✅ | – | ✅ | ✅ | – | ✅ (mastodonshare.com) | ✅ | – (nur Follow) | – (nur Follow) | ✅ | – | ✅ | ✅ | – | |
| **innn.it** | – | ✅ | – | ✅ | – | ✅ | – | – | ✅ (Share-Grafik) | ✅ | – | – | ✅ | – | – | Download einer Petitions-Grafik zum Teilen |
| **WeAct (Campact)** | – | ✅ | – | ✅ | – | – | – | ✅ | – | – | – | – | ✅ | ✅ („rawlink") | – | |
| **ePetitionen Bundestag** | ✅ | ✅ | – | ✅ | – | – | – | – | – | – | – | – | ✅ | – | – | data-Attribut: `["twitter","facebook","whatsapp","mail"]` |
| **petition.parliament.uk** | – | – | – | – | – | – | – | – | – | – | – | – | – | ✅ | ✅ | bewusst nur generischer Share-Button |
| **Avaaz** | ✅ | ✅ | – | ✅ | – | – | – | ✅ | – | – | – | ✅ | ✅ | ✅ | – | LINE ✅ |
| **Care2 / ThePetitionSite** | ✅ | ✅ | – | – | – | – | – | – | – | – | – | – | ✅ | – | – | |
| **MoveOn** | – | ✅ | ✅ | ✅ | – | – | – | ✅ | – | – | – | – | ✅ | – | – | |
| **38 Degrees (UK)** | ✅ | ✅ | ✅ | ✅ | – | – | – | ✅ | – | – | – | – | ✅ | – | – | |
| **mein #aufstehn (AT)** | – | – | – | ✅ | – | – | – | ✅ | – | – | – | – | ✅ | – | ✅ („Mit einer anderen App teilen") | |
| **Eko (ehem. SumOfUs)** | ❌ (nur Alt-Konfig) | ✅ | – | ✅ | – | – | – | ✅ | ✅ | – | – | – | ✅ | ✅ | – | |
| **CitizenGO** | ✅ | ✅ | – | ✅ | – | – | – | – | – | – | – | ✅ | ✅ | ✅ | – | Share-Page nach Unterzeichnung; react-share-Library enthält zusätzlich (inaktiv) Threads/Telegram/Bluesky/LinkedIn |
| **GoPetition** | ? | ? | ? | ? | ? | ? | ? | ? | ? | ? | ? | ? | ? | ? | ? | Nicht prüfbar: Website liefert HTTP 500, kein Wayback-Snapshot |

## Zentrale Erkenntnisse

1. **Facebook, WhatsApp und E-Mail sind der De-facto-Standard** — fast jede Plattform bietet
   diese drei Kanäle an.

2. **Bluesky ist der große Aufsteiger**: openPetition, WeAct, Avaaz, MoveOn, 38 Degrees,
   #aufstehn und Eko bieten inzwischen einen Bluesky-Share-Button
   (`bsky.app/intent/compose`).

3. **X/Twitter wird zunehmend entfernt** — deutliche Zweiteilung:
   - **Ohne X-Button**: openPetition, WeAct, MoveOn, #aufstehn, innn.it, Eko
     (durchweg progressive Plattformen, die X ersetzt haben — meist durch Bluesky)
   - **Mit X-Button**: Change.org, Bundestag, Avaaz, Care2, 38 Degrees, CitizenGO

4. **Mastodon bietet nur openPetition.de** an — gelöst über den Drittdienst
   `mastodonshare.com` (umgeht das Problem, dass Mastodon keine zentrale Share-URL hat).

5. **Instagram-Sharing ist selten**, weil Instagram keinen Web-Share-Intent anbietet:
   - Change.org: Instagram in der Share-Button-Konfiguration (App-basiert/Stories)
   - innn.it: erzeugt eine herunterladbare Petitions-Grafik fürs Teilen auf Instagram
   - Eko: „Share on Instagram"

6. **Nischenkanäle**: TikTok und Signal nur bei innn.it; LINE nur bei Avaaz;
   LinkedIn nur bei openPetition; Threads bei niemandem aktiv.

7. **Amtliche Parlamentsplattformen sind zurückhaltend**: Das UK-Parlament bietet nur
   einen generischen Share-Button (Web-Share-API des Geräts) plus „Link kopieren";
   der Bundestag dagegen klassisch Twitter/Facebook/WhatsApp/Mail.

8. **Software-Familie Controlshift Labs** (MoveOn, 38 Degrees, #aufstehn, WeAct nutzen
   dieselbe Petitions-Software): Das Share-Set ist pro Organisation konfigurierbar —
   38 Degrees behält Twitter+Messenger, MoveOn nur Messenger, WeAct und #aufstehn keins
   von beiden.

## Untersuchte Beispielseiten

- https://www.change.org/p/justice-for-george-floyd
- https://www.openpetition.de/petition/online/spaethsche-baumschulen-muss-gruenes-zentrum-bleiben-keine-bebauung
- https://innn.it/afdverbot
- https://weact.campact.de/petitions/geflugelindustrie-bedroht-kraniche
- https://epetitionen.bundestag.de/petitionen/_2025/_03/_27/Petition_179709.html
- https://petition.parliament.uk/petitions/759783
- https://secure.avaaz.org/campaign/en/palestine_recognition_now_loc/
- https://www.thepetitionsite.com/357/468/971/stop-drilling-oil-for-war-that-could-push-rices-whales-to-extinction/
- https://sign.moveon.org/petitions/kimmel
- https://you.38degrees.org.uk/petitions/child-first-safe-child-contact-saves-lives
- https://mein.aufstehn.at/petitions/stoppt-die-vorarbeiten-lobau-bleibt
- https://actions.eko.org/a/buy-and-protect-the-most-species-rich-place-on-earth-10
- https://citizengo.org/en-us/lf/172251-let-tafida-receive-care-she-needs (JS-Bundle-Analyse)

## Einschränkungen

- Pro Plattform wurde je eine Beispiel-Petition analysiert; einzelne Buttons können je
  nach Kontext variieren (z. B. zusätzliche Optionen auf der Danke-Seite nach dem
  Unterzeichnen oder in der mobilen Ansicht).
- CitizenGO ist eine reine JavaScript-App; die Angaben stammen aus den
  Übersetzungsschlüsseln (`share_page.share_*`) und Share-Intents des JS-Bundles.
- Avaaz-Angaben basieren auf einer Kampagnenseite (Community-Petitionen laden nur per JS,
  nutzen aber dasselbe Share-Modul).
