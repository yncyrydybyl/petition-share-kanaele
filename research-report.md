# Sharing Features of Petition Platforms

As of 2026-07-13. Method: static analysis of the HTML/JavaScript of one live-fetched
example petition page per platform (share-intent URLs, share-button configurations,
i18n keys). "Follow us on …" links in the footer were deliberately NOT counted as a
share function.

## Overview matrix

| Platform | X/Twitter | Facebook | Messenger | WhatsApp | Telegram | Signal | Mastodon | Bluesky | Instagram | TikTok | LinkedIn | SMS | Email | Copy link | Native share (Web Share API) | Other |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **Change.org** | ✅ | ✅ | ✅ | ✅ | – | – | – | – | ✅ | – | – | ✅ | ✅ | ✅ | ✅ | |
| **openPetition.de** | ❌ (removed) | ✅ | – | ✅ | ✅ | – | ✅ (mastodonshare.com) | ✅ | – (follow only) | – (follow only) | ✅ | – | ✅ | ✅ | – | |
| **innn.it** | – | ✅ | – | ✅ | – | ✅ | – | – | ✅ (share graphic) | ✅ | – | – | ✅ | – | – | Downloads a petition graphic for sharing |
| **WeAct (Campact)** | – | ✅ | – | ✅ | – | – | – | ✅ | – | – | – | – | ✅ | ✅ ("rawlink") | – | |
| **Bundestag e-Petitions** | ✅ | ✅ | – | ✅ | – | – | – | – | – | – | – | – | ✅ | – | – | data attribute: `["twitter","facebook","whatsapp","mail"]` |
| **petition.parliament.uk** | – | – | – | – | – | – | – | – | – | – | – | – | – | ✅ | ✅ | deliberately only a generic share button |
| **Avaaz** | ✅ | ✅ | – | ✅ | – | – | – | ✅ | – | – | – | ✅ | ✅ | ✅ | – | LINE ✅ |
| **Care2 / ThePetitionSite** | ✅ | ✅ | – | – | – | – | – | – | – | – | – | – | ✅ | – | – | |
| **MoveOn** | – | ✅ | ✅ | ✅ | – | – | – | ✅ | – | – | – | – | ✅ | – | – | |
| **38 Degrees (UK)** | ✅ | ✅ | ✅ | ✅ | – | – | – | ✅ | – | – | – | – | ✅ | – | – | |
| **mein #aufstehn (AT)** | – | – | – | ✅ | – | – | – | ✅ | – | – | – | – | ✅ | – | ✅ ("share with another app") | |
| **Eko (formerly SumOfUs)** | ❌ (legacy config only) | ✅ | – | ✅ | – | – | – | ✅ | ✅ | – | – | – | ✅ | ✅ | – | |
| **CitizenGO** | ✅ | ✅ | – | ✅ | – | – | – | – | – | – | – | ✅ | ✅ | ✅ | – | Share page after signing; react-share library additionally contains (inactive) Threads/Telegram/Bluesky/LinkedIn |
| **GoPetition** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | Embeds the "AddThis" widget, but its server (`s7.addthis.com`) is shut down — no share button renders at all |

## Key findings

1. **Facebook, WhatsApp and email are the de-facto standard** — almost every platform
   offers these three channels.

2. **Bluesky is the big riser**: openPetition, WeAct, Avaaz, MoveOn, 38 Degrees,
   #aufstehn and Eko now offer a Bluesky share button (`bsky.app/intent/compose`).

3. **X/Twitter is increasingly being removed** — a clear split:
   - **Without an X button**: openPetition, WeAct, MoveOn, #aufstehn, innn.it, Eko
     (all progressive platforms that have replaced X — mostly with Bluesky)
   - **With an X button**: Change.org, Bundestag, Avaaz, Care2, 38 Degrees, CitizenGO

4. **Only openPetition.de offers Mastodon** — implemented via the third-party service
   `mastodonshare.com` (which works around the fact that Mastodon has no central share URL).

5. **Instagram sharing is rare**, because Instagram offers no web share intent:
   - Change.org: Instagram in the share-button configuration (app-based/Stories)
   - innn.it: generates a downloadable petition graphic for sharing on Instagram
   - Eko: "Share on Instagram"

6. **Niche channels**: TikTok and Signal only on innn.it; LINE only on Avaaz;
   LinkedIn only on openPetition; Threads active nowhere.

7. **Official parliamentary platforms are reserved**: the UK Parliament offers only a
   generic share button (the device's Web Share API) plus "copy link"; the Bundestag,
   by contrast, uses classic Twitter/Facebook/WhatsApp/mail.

8. **ControlShift Labs software family** (MoveOn, 38 Degrees, #aufstehn and WeAct use the
   same petition software): the share set is configurable per organisation —
   38 Degrees keeps Twitter+Messenger, MoveOn only Messenger, WeAct and #aufstehn
   neither.

## Example pages studied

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
- https://citizengo.org/en-us/ot/18376-kick-lgbt-ideology-out-of-the-fifa-world-cup- (JS bundle analysis)
- https://www.gopetition.com/petitions/give-them-justice-petition.html

## Limitations

- One example petition was analysed per platform; individual buttons may vary by
  context (e.g. additional options on the thank-you page after signing, or in the
  mobile view).
- CitizenGO is a pure JavaScript app; the data comes from the translation keys
  (`share_page.share_*`) and share intents in the JS bundle.
- Avaaz data is based on a campaign page (community petitions load only via JS but use
  the same share module).
