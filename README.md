[Ecwid Store E Commerce Scraper](https://apify.com/alizarin_refrigerator-owner/ecwid-store-e-commerce-scraper?fpr=data)

# Ecwid Store Scraper

Scrape products, prices, inventory, and categories from any Ecwid-powered online store. Supports automatic store ID detection.

---

## Quick Start

### Test with Demo Mode (free, no API key needed)

```
{
  "demoMode": true,
  "storeUrl": "https://juliaroseluxury.com/",
  "maxProducts": 10
}
```

### Run with real data

```
{
  "demoMode": false,
  "storeUrl": "https://juliaroseluxury.com/",
  "maxProducts": 10,
  "includeVariants": true,
  "includeCategories": true
}
```

---

## Input Parameters

| Parameter | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `storeUrl` | string | - | No | URL of the Ecwid-powered store to scrape. The scraper will automatically detect the store ID. |
| `storeId` | string | - | No | Ecwid store ID. If provided, skips automatic detection. Find it in your Ecwid admin or by running Ecwid.getOwnerId() in browser console. |
| `maxProducts` | integer | `1000` | No | Maximum number of products to scrape |
| `includeVariants` | boolean | `true` | No | Include product variants (sizes, colors, etc.) in the output |
| `includeCategories` | boolean | `true` | No | Fetch and include category information |
| `demoMode` | boolean | `true` | No | ⚠️ IMPORTANT: This is ON by default for testing. You MUST set this to FALSE to scrape real Ecwid stores. When enabled, returns fake sample products (e.g. 'Premium Wireless Headphones (DEMO)') — NOT real store data. |

---

## Troubleshooting

### "API error 429" or "Rate limit"

Too many requests. Wait a minute and try again, or reduce the number of items per run.

### No results or empty dataset

Check the run log for error messages. Common causes:

- Invalid input format (check the examples above)
- The target data doesn't exist or is too small to track

### How do I test without an API key?

Enable **Demo Mode** in the input. This returns realistic sample data so you can verify the output format works for your workflow.

---

**Built by John Rippy | [Actor Arsenal](https://actorarsenal.com)**