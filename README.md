# reverseIP

A reverse IP lookup API: given an IPv4 address, it finds domain names hosted on that IP by querying and aggregating several external sources.

## API

```
GET /api/reverseip?ip=<ipv4>
```

Response:

```json
{"status": true, "data": ["example.com", "..."]}
```

`status` is `false` with `data: null` when the IP is invalid or no domains are found.

## How it works

- `app.py` — Flask app. The `/api/reverseip` route validates the IPv4 input, then `reverse(ip)` merges results from multiple source functions (`t1`–`t5`, using `requests` + BeautifulSoup) and de-duplicates domain names.
- `templates/` — HTML templates for the web UI.
- `vercel.json` — Vercel deployment configuration.

## Running locally

```bash
pip install -r requirements.txt
python app.py
```

## Notes

Results depend on third-party sources and may be incomplete; shared hosting and CDNs can return many unrelated domains for one IP.
