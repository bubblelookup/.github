# Bubble Lookup

Bulk iMessage, RCS and iCloud checks for phone numbers and email addresses.

[**Website**](https://bubblelookup.com) · [**API documentation**](https://bubblelookup.com/api-docs) · [**Pricing**](https://bubblelookup.com/pricing) · [**Get an API key**](https://bubblelookup.com/register?utm_source=github&utm_medium=referral&utm_campaign=bubblelookup_profile)

## Official example repositories

Each repository has an OpenAPI contract, `product.json`, `llms.txt` and runnable clients in Python, Node.js, Go, Java, C#, PHP and Shell.

| Repository | Product code | How it runs | Input |
|---|---|---|---|
| **[iMessage Bulk Number Checker](https://github.com/bubblelookup/imessage-number-checker-api)** | `imessage_batch` | Bulk file task | phone number (E.164) |
| **[RCS Bulk Number Checker](https://github.com/bubblelookup/rcs-number-checker-api)** | `rcs_batch` | Bulk file task | phone number (E.164) |
| **[iCloud Bulk Number Checker](https://github.com/bubblelookup/icloud-number-checker-api)** | `apple_batch` | Bulk file task | phone number (E.164) |
| **[iCloud Bulk Email Checker](https://github.com/bubblelookup/icloud-email-checker-api)** | `apple_email_batch` | Bulk file task | email address |
| [bubblelookup-resources](https://github.com/bubblelookup/bubblelookup-resources) | — | — | Technical notes, guides and announcements |

## Which call to use

All endpoints share one API key (`X-API-Key`), one balance and the base URL `https://api.bubblelookup.com`.

- **Bulk:** `POST /api/v1/bulk-tasks` uploads a `.txt`/`.csv` file and returns a task id; poll `GET /api/v1/bulk-tasks/{id}` and download `result_url` when it succeeds.

Prices are on the [pricing page](https://bubblelookup.com/pricing); the repositories do not hard-code them.

*Last reviewed: 2026-11-30.*
