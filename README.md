# uw-search-goggle

A [Brave Search Goggle](https://github.com/brave/goggles-quickstart) configuration file for the UW custom site search.

> **This repository must remain public.** Brave Search requires goggle files to be hosted on a publicly accessible URL (GitHub public repo, GitLab, or Gist) in order to fetch and index them.

## Overview

This repository contains the goggle file (`uw-search-brave.goggle`) that defines the domain filtering rules used by the [uw-search-child](https://github.com/uweb/uw-search-child) WordPress child theme when querying the Brave Search API.

The goggle restricts search results to UW-affiliated domains and excludes specific subdomains and paths that shouldn't appear in results.

## How It Works

The goggle uses three layers of rules:

1. **Global discard** — drops the entire web index by default
2. **Inclusions** — boosts specific UW-affiliated domains so they surface in results
3. **Exclusions** — discards specific subdomains or paths within the allowed domains

The goggle file must be submitted to the [Brave Goggles create tool](https://search.brave.com/goggles/create) for Brave Search to fetch, validate, and cache it. Once registered, the `uw-search-child` theme references the goggle via the Brave Search API's `goggles` query string parameter on each request:

```
https://api.search.brave.com/res/v1/web/search?q=QUERY&goggles=https://raw.githubusercontent.com/uweb/uw-search-goggle/main/uw-search-brave.goggle
```

## Creating / Updating / Deleting the Goggle

All goggle management is done through the same tool: **https://search.brave.com/goggles/create**

### First-time creation

1. Push changes to the `uw-search-brave.goggle` file in this public repo
2. Go to https://search.brave.com/goggles/create
3. Submit the raw file URL:
   ```
   https://raw.githubusercontent.com/uweb/uw-search-goggle/main/uw-search-brave.goggle
   ```
4. Brave will fetch, validate, and register the goggle

### Updating the goggle

1. Edit `uw-search-brave.goggle` in this repo, commit and push
2. Go to https://search.brave.com/goggles/create
3. Re-submit the same raw file URL — Brave will re-fetch and update its cached version

> Brave does not maintain version history of goggles. This repo's git history is your version history.

### Deleting the goggle

1. Delete the goggle file from this repo (or make the repo private)
2. Go to https://search.brave.com/goggles/create
3. Submit the same URL — since the file is no longer accessible, Brave will remove the goggle

## File Format

Goggle files use a simple rule syntax. See the [Brave Goggles quickstart guide](https://github.com/brave/goggles-quickstart) for full syntax reference, including the [getting started guide](https://github.com/brave/goggles-quickstart/blob/main/getting-started.md) and [example goggles](https://github.com/brave/goggles-quickstart/tree/main/goggles).

## Editing Rules

To add or remove domains from search results:

- **Add a domain**: Add a `$boost,site=example.com` line in the Inclusions section
- **Exclude a subdomain**: Add a `$discard,site=sub.example.com` line in the Exclusions section
- **Exclude a path**: Add a `/path/$discard,site=example.com` line in the Exclusions section

After editing, remember to re-submit the URL at https://search.brave.com/goggles/create to trigger Brave to re-fetch the updated file.

## Related

- [uw-search-child](https://github.com/uweb/uw-search-child) — WordPress child theme that powers the UW search site
- [Brave Goggles quickstart](https://github.com/brave/goggles-quickstart) — Official documentation and examples for creating Brave Search goggles
- [Brave Goggles create tool](https://search.brave.com/goggles/create) — Submit, update, or delete goggles
- [Brave Goggles discover page](https://search.brave.com/goggles/discover) — Browse public goggles
- [Brave Search API](https://brave.com/search/api/) — API overview, pricing, and sign-up
- [Brave Search API documentation](https://api.search.brave.com/app/documentation/web-search/get-started) — Web Search endpoint docs (includes `goggles` parameter reference)
- [Goggles whitepaper](https://brave.com/goggles) — "Democracy dies in darkness" — the original Goggles concept paper
