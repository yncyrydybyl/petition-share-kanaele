# Petition Platforms & Their Share Channels

A comparison of **14 petition platforms** and one question: which social
networks can you share a petition to on each of them — X, Mastodon, Bluesky,
Instagram, WhatsApp & co.?

🔗 **Live:** https://yncyrydybyl.github.io/petition-share-kanaele/

## What's inside

- **Screenshot + channel list per platform**, with links to the platform and to
  the petition page that was studied.
- **Key figures** at a glance (e.g. 7/14 with a Bluesky button, 6/14 without X).
- **Background section** "Why is the X button disappearing?" with the arguments
  from the campaign site [xodus.online](https://xodus.online/where-to/#alternatives)
  and a Mastodon ↔ Bluesky comparison.

## Key findings

- **Facebook, WhatsApp and email** are the de-facto standard almost everywhere.
- **Bluesky is the riser** (7 of 14 platforms), while **X/Twitter has been removed
  by the activist-leaning platforms** (openPetition, WeAct, MoveOn, #aufstehn,
  innn.it, Eko).
- **Mastodon** is offered only by **openPetition.de** — via the `mastodonshare.com`
  service.
- **Instagram sharing** is rare (Change.org, innn.it, Eko) because Instagram has
  no web share intent; innn.it works around this with a downloadable petition
  graphic.
- **GoPetition** still embeds the *AddThis* sharing widget, but its server has been
  shut down — so not a single share button works.

## Methodology

For each platform, one real petition page was fetched and its HTML / JavaScript
examined for share intents (`bsky.app/intent/compose`, `facebook.com/sharer`,
`mastodonshare.com` …) and share-button configurations. Plain "follow us" links
in the footer do not count as a share function. Data collected 11–13 July 2026.

The detailed raw report lives in [`research-report.md`](research-report.md).

## Structure

```
index.html          # the comparison page (GitHub Pages entry point)
assets/             # platform screenshots
research-report.md  # detailed research report
```

## Run locally

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

The page is static, needs no build step and no external dependencies, and
supports both light and dark themes.
