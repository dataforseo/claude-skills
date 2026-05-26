# DataForSEO Amazon endpoint response shapes

Reference for the exact field paths used by the Competitor Auditor skill. These are observed shapes from live calls — the MCP wrapper returns a flattened structure (no `tasks[]` array around the response).

## `mcp__dataforseo__merchant_amazon_products_live_advanced`

Top level:

```json
{
  "id": "...",
  "status_code": 20000,
  "status_message": "Ok.",
  "items": [ ... ]
}
```

`items[]` contains a mix of three `type` values — filter to `amazon_serp` for organic competitors:

| `type`              | What it is                              | Use it?              |
| ------------------- | --------------------------------------- | -------------------- |
| `amazon_serp`       | Organic product result                  | Yes — these are the competitors |
| `amazon_paid`       | Sponsored placement                     | No — drop            |
| `related_searches`  | "People also searched for" suggestions  | No — drop            |

Per `amazon_serp` item, the fields used:

```json
{
  "type": "amazon_serp",
  "rank_absolute": 5,
  "title": "Owala FreeSip Insulated Stainless Steel Water Bottle...",
  "url": "https://www.amazon.com/.../dp/B085DTZQNZ/...",
  "image_url": "https://m.media-amazon.com/images/I/....jpg",
  "data_asin": "B085DTZQNZ",
  "price_from": 23.99,
  "currency": "USD",
  "bought_past_month": 20000,
  "is_amazon_choice": true,
  "rating": {
    "value": 4.7,
    "votes_count": 121400,
    "rating_max": 5
  }
}
```

Notes:
- `price_from` may be missing on multi-pack or variant-only listings — treat as null.
- `bought_past_month` is only present when Amazon shows the "X bought past month" badge; missing on most listings.
- Sort items by `rank_absolute` ascending to get the natural Amazon ordering.

## `mcp__dataforseo__merchant_amazon_asin_live_advanced`

Top level same shape (`status_code`, `items`). `items[0]` has `type: "amazon_product_info"`. Fields used:

```json
{
  "title": "...",
  "data_asin": "B085DTZQNZ",
  "parent_asin": "B0FLKGX4B7",
  "price_from": 23.99,
  "price_to": 29.99,
  "percentage_discount": 20,
  "currency": "USD",
  "is_amazon_choice": true,
  "is_available": true,
  "rating": { "value": 4.7, "votes_count": 121424 },
  "categories": [ { "category": "Home & Kitchen", "url": "..." }, ... ],
  "product_information": [
    {
      "section_name": "Item details",
      "body": {
        "Brand Name": "Owala",
        "Best Sellers Rank": "#1 in Kitchen & Dining ...",
        "ASIN": "B085DTZQNZ"
      }
    }
  ],
  "description": "..."
}
```

To extract the brand: read `items[0].product_information[]` and find the entry where `section_name == "Item details"`, then `body["Brand Name"]`.

To extract Best Sellers Rank: same path, `body["Best Sellers Rank"]` — this is a free-text string, not numeric.

## Marketplace mapping

`merchant_amazon_locations` returns `location_code` + `location_name`. Pass `location_name` (the human-readable string) to all three Amazon endpoints. The skill should accept country names and map them. Common ones:

| User says        | `location_name`     | Suggested `language_code` |
| ---------------- | ------------------- | ------------------------- |
| US, USA          | United States       | en_US                     |
| UK, Britain      | United Kingdom      | en_GB                     |
| Germany, DE      | Germany             | de_DE                     |
| Canada, CA       | Canada              | en_CA                     |
| Australia, AU    | Australia           | en_AU                     |
| France, FR       | France              | fr_FR                     |
| Italy, IT        | Italy               | it_IT                     |
| Spain, ES        | Spain               | es_ES                     |
| Japan, JP        | Japan               | ja_JP                     |
| India, IN        | India               | en_IN                     |
| Mexico, MX       | Mexico              | es_MX                     |

If the user names a country not listed here, call `mcp__dataforseo__merchant_amazon_locations` with the matching ISO `country` code to confirm DataForSEO supports it before proceeding.
