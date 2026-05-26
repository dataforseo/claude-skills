# DataForSEO Amazon pricing endpoint shapes

Reference for the exact field paths used by the Pricing Strategy skill. These are observed shapes from live calls — the MCP wrapper returns a flattened structure (no `tasks[]` array around the response).

## `mcp__dataforseo__merchant_amazon_sellers_live_advanced`

Top level:

```json
{
  "id": "...",
  "status_code": 20000,
  "status_message": "Ok.",
  "items": [ ... ]
}
```

`items[]` has two `type` values:

| `type`                      | What it is                       |
| --------------------------- | -------------------------------- |
| `amazon_seller_main_item`   | The Buy Box winner. Always one, always `items[0]`. |
| `amazon_seller_item`        | Other sellers offering the same ASIN. |

Per seller (both types share the same field shape):

```json
{
  "type": "amazon_seller_main_item",
  "rank_absolute": 1,
  "seller_name": "Amazon.com",
  "seller_url": "...",
  "ships_from": "Amazon.com",
  "price": {
    "current": 23.99,
    "regular": 29.99,
    "max_value": 20,
    "currency": "USD",
    "is_price_range": true,
    "displayed_price": "$23.99with20percentsavings"
  },
  "percentage_discount": 20,
  "condition": "New",
  "rating": {
    "value": 4.7,
    "votes_count": 121424,
    "rating_max": 5
  },
  "delivery_info": {
    "delivery_date_from": "2026-05-25T00:00:00+00:00",
    "fastest_delivery_date_from": "2026-05-23T00:00:00+00:00",
    "delivery_message": "FREE delivery Monday, May 25 ...",
    "delivery_price": {
      "current": 10.23,
      "currency": "USD",
      "displayed_price": "$10.23"
    }
  }
}
```

Key field notes:

- **`price.current`** — the price the seller is currently offering. Use this for all math.
- **`price.regular`** — the strikethrough "regular" price; only present when the seller is showing a discount.
- **`ships_from`** — fulfillment signal. If this equals `"Amazon.com"` or contains `"Amazon"`, the offer is FBA (Fulfilled by Amazon). Otherwise it's FBM (Fulfilled by Merchant). FBA offers have a meaningful Buy Box advantage.
- **`condition`** — segment offers by whether this starts with `"New"` vs `"Used"`. Used conditions include `"Used - Like New"`, `"Used - Very Good"`, `"Used - Acceptable"`.
- **`rating`** — this is the **seller's** reputation rating, not the product's. May be absent for Amazon itself (Amazon.com as a seller often has no rating block).
- **`delivery_info.delivery_price.current`** — if present and > 0, the seller is charging a shipping surcharge. Their effective total is `price.current + delivery_price.current`. Always flag these.

## `mcp__dataforseo__merchant_amazon_asin_live_advanced`

Used here for product context (title, brand, rating, Amazon's currently displayed price). Top level: `{status_code, items: [...]}`. `items[0]` has `type: "amazon_product_info"`.

Fields used by this skill:

```json
{
  "title": "...",
  "data_asin": "B085DTZQNZ",
  "price_from": 23.99,
  "price_to": 29.99,
  "percentage_discount": 20,
  "currency": "USD",
  "is_amazon_choice": true,
  "is_available": true,
  "rating": { "value": 4.7, "votes_count": 121424 },
  "product_information": [
    {
      "section_name": "Item details",
      "body": {
        "Brand Name": "Owala",
        "Best Sellers Rank": "#1 in Kitchen & Dining ..."
      }
    }
  ]
}
```

Brand and Best Sellers Rank live under `items[0].product_information[]`, in the entry where `section_name == "Item details"`, inside `body` as string keys.

## Buy Box mental model

The Buy Box is the offer shown when a shopper clicks "Add to Cart" without picking a specific seller. Amazon's algorithm rewards:

1. Fulfillment by Amazon (FBA) over Fulfillment by Merchant (FBM)
2. Lower total landed price (price + shipping)
3. Higher seller rating
4. Stock availability and shipping speed

When the Buy Box winner is **Amazon.com itself**, that's the hardest to dislodge — Amazon nearly always wins its own Buy Box. Flag this explicitly in the report.

When the Buy Box winner is **FBM with a mediocre rating**, the seat is winnable on price alone by an FBA competitor — that's the most actionable scenario for the user.

## Marketplace handling

Pass `location_name` (e.g. `"United States"`, `"Germany"`) to both endpoints. The price `currency` field in the response will match the marketplace — always display prices using that currency, not USD by default.
