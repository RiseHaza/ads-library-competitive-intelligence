[Ads Library Competitive Intelligence](https://apify.com/taroyamada/ads-library-competitive-intelligence?fpr=data)

Direct-source v1 Actor for parsing user-provided public ad-library pages, export URLs, HTML snapshots, and saved HTML/export files.

## V1 scope

- Parses only direct sources supplied by the user.
- Supports public HTML, JSON, CSV, pasted HTML snapshots, and saved files inside the Actor working directory.
- Does not search, discover, crawl, paginate, log in, automate browsers, replay GraphQL/API calls, or bypass platform controls.
- High-risk platforms such as Meta, Google, LinkedIn, TikTok, and X are accepted only when the exact user-provided URL or snapshot looks like a public ad-library/export source.

## Billing

Charged PPE events:

- `ad_creative_profile` for normalized ad creative rows.
- `ad_library_partial` for useful library-level evidence when no complete creative row is extracted.

No-charge diagnostic statuses:

- `invalid`
- `blocked`
- `not_found`
- `not_ad_library`
- `error`

Every dataset row includes `status`, `chargedEvent`, `sourceUrls`, and `errors`.

## Local run

```
npm install
npm test
npm start
```

The included `input.json` uses `dryRun: true` and a small saved HTML snapshot.