# Bubble Lookup

Bubble Lookup supports synchronous and file-based iMessage and Apple ID association checks. Use file uploads for RCS availability.

[**Website**](https://bubblelookup.com) · [**API documentation**](https://bubblelookup.com/api-docs) · [**Pricing**](https://bubblelookup.com/pricing) · [**Get an API key**](https://bubblelookup.com/register?utm_source=github&utm_medium=referral&utm_campaign=bubblelookup_profile)

## Official example repositories

Each repository has an OpenAPI contract, `product.json`, `llms.txt` and runnable clients in Python, Node.js, Go, Java, C#, PHP and Shell.

| Product | Input | Synchronous code (1–100) | File code (1–500,000) |
| --- | --- | --- | --- |
| [iMessage](https://github.com/bubblelookup/imessage-number-checker-api) | E.164 phone number | `imessage` | `imessage_batch` |
| [iCloud number](https://github.com/bubblelookup/icloud-number-checker-api) | E.164 phone number | `apple` | `apple_batch` |
| [iCloud email](https://github.com/bubblelookup/icloud-email-checker-api) | Email address | `apple_email` | `apple_email_batch` |
| [RCS](https://github.com/bubblelookup/rcs-number-checker-api) | E.164 phone number | — | `rcs_batch` |

## Which call to use

Use `https://api.bubblelookup.com` with the `X-API-Key` header. Choose a code from the synchronous column for both synchronous endpoints.

- For one identifier, use `POST /api/v1/check`.
- For an ordered list, use `POST /api/v1/batch-check`. An item with `exists: false` has no determined result.
- For a file, use `POST /api/v1/bulk-tasks`. Group phone numbers by country and send `country` before `file`. Omit the country for email files. The minimum charge is 500 entries when the task has billable results.
- Use `data.id` to poll `GET /api/v1/bulk-tasks/{id}` at intervals of at least 30 seconds. Download `data.result_url` when `data.status` is `success`.

Interpret `registered` according to the product. It describes iMessage registration, Apple ID association or RCS availability. A blank CSV result is unknown.

[Technical guides and discussions](https://github.com/bubblelookup/bubblelookup-resources) · [Pricing](https://bubblelookup.com/pricing)

*Last reviewed: 2026-12-14.*
