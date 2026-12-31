# n8n node: TikTok Search Scraper (free-watermark videos)

TikTok Search Scraper helps exploring, discovering, and analyzing TikTok content with ease. Gain valuable insights and optimize your marketing efforts. Provides no-watermark download link.

This community node runs the [TikTok Search Scraper (free-watermark videos)](https://apify.com/novi/tiktok-search-api?fpr=7hce1m) Actor on [Apify](https://apify.com?fpr=7hce1m) and
returns its results to your workflow, one n8n item per result. It also works as a tool for the n8n
AI Agent.

## Installation

1. In n8n, go to **Settings > Community Nodes**.
2. Select **Install**, enter `n8n-nodes-tiktok-search-api` and confirm.

For self-hosted n8n you can also run `npm install n8n-nodes-tiktok-search-api` in your n8n custom nodes folder.
See the [n8n community nodes docs](https://docs.n8n.io/integrations/community-nodes/installation/).

## Credentials

You need an [Apify account](https://console.apify.com/sign-up?fpr=7hce1m). In the node, pick one of:

- **API Key**: paste your token from [Apify Console > Settings > API & Integrations](https://console.apify.com/settings/integrations).
- **OAuth2**: sign in with Apify (n8n cloud).

The Actor is billed to your Apify account. See the pricing on the [Actor page](https://apify.com/novi/tiktok-search-api?fpr=7hce1m).

## Parameters

Only the fields you fill in are sent to the Actor; empty fields use the Actor's own defaults.

| Parameter | Type | Default | Description |
|---|---|---|---|
| **🔍 Keyword**<br>`keyword` | Text | `viral` | Search keyword. Spaces are fine, e.g. funny cats. |
| **Sort by**<br>`sortType` | Number | `0` | 0 = Relevance, 1 = Most liked, 2 = Most recent. |
| **Publish date**<br>`publishTime` | Option | `All time` | Only videos published within this period. |
| **🌍 Country**<br>`region` | Option | `United Kingdom` | Country to scrape from. |
| **💯 Max videos** (required)<br>`limit` | Number | `20` | Number of videos to scrape. |

## Output example

Each dataset item becomes one n8n item. A shortened example (the real items have more fields):

```json
{
  "aweme_info": {
    "added_sound_music_info": {},
    "ai_remix_info": {},
    "aigc_info": {},
    "anchors": null,
    "anchors_extras": "",
    "animated_image_info": {},
    "author": {},
    "author_enable_visual_search": true
  },
  "search_aweme_info": {
    "has_creation_intention": false
  }
}
```

## How it works

The node starts a run of the Actor with your parameters, waits for it to finish, and returns the
items of the run's dataset. If the run fails without producing any items, the node throws an error
with the run's status message (enable **Continue On Fail** to keep the workflow going).

## Changelog

- **0.1.1** (2026-12-31): fix the credential test, which called a non-existent Apify endpoint.
- **0.1.0** (2026-12-02): first release.

## Links

- [Actor on Apify Store](https://apify.com/novi/tiktok-search-api?fpr=7hce1m)
- [Apify integration with n8n](https://docs.apify.com/platform/integrations/n8n)
- [Report an issue](https://apify.com/novi/tiktok-search-api/issues)

## License

[MIT](LICENSE.md)
