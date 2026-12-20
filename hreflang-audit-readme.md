# Hreflang Audit API

Audit the hreflang annotations of any public web page in a single request.

## What it returns

- Every hreflang annotation — from HTML `<link rel="alternate" hreflang>` tags **and** HTTP `Link` headers
- Issues detected:
  - missing `x-default`
  - missing self-referencing hreflang
  - duplicate hreflang
  - suspicious language codes (e.g. `en-UK`, underscores)
  - relative `href` (absolute URLs are recommended)
- Optional: HTTP status and reciprocal (return-link) check for each alternate page

## Endpoint

`GET /v1/audit?url=https://example.com/&check_returns=1&max_returns=5`

| Parameter | Required | Description |
|---|---|---|
| `url` | yes | Absolute http/https URL to audit |
| `check_returns` | no | `1` (default) fetch each alternate page and check status + return link; `0` to skip |
| `max_returns` | no | Max alternates to fetch when `check_returns=1` (1–20, default 5) |

## Example response

```json
{
  "url": "https://example.com/",
  "page_status": 200,
  "final_url": "https://example.com/",
  "canonical": "https://example.com/",
  "hreflang_count": 3,
  "has_x_default": true,
  "has_self_reference": true,
  "returns_checked": 2,
  "issues": [],
  "tags": [
    {"hreflang": "en", "href": "https://example.com/", "source": "html", "self": true, "status": 200, "reciprocal": true},
    {"hreflang": "ja", "href": "https://example.com/ja/", "source": "html", "self": false, "status": 200, "reciprocal": true},
    {"hreflang": "x-default", "href": "https://example.com/", "source": "html", "self": true, "status": 200, "reciprocal": true}
  ],
  "checked_at": "2026-12-20T09:00:00.000Z"
}
```

## Health check

`GET /v1/health` → `{"ok": true, "ts": "..."}`

## Notes

- Reads only public HTML and HTTP headers, like a search crawler.
- Pages are fetched server-side; responses are capped at 300 KB for speed.
- Companion to the **Hreflang Checker** Chrome extension — same engine, on any URL.
