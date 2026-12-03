# Civic Shield traffic log

Daily totals from Netlify's request logs, saved by a scheduled task. This branch is not deployed.
Only aggregate counts are stored: no IP addresses, user agents, or full URLs with query strings.

`traffic.csv` has one row per day. Each row covers the 24 hours before the snapshot time (Netlify's free plan keeps 24 hours of logs).

- `page_views`: requests from browsers for HTML pages on civicshieldproject.org that returned 200 (a close proxy for human page views, not unique visitors)
- `pv_home`, `pv_es`, `pv_help`, `pv_cyber`, `pv_other`: the same, by page
- `total_requests`: all requests, including bots and errors
- `ua_*`: requests by Netlify user-agent category
- `ref_google`, `ref_other_search`: requests referred by Google or other search engines (Bing, Yahoo, DuckDuckGo)
- `err_4xx`, `err_5xx`: requests with those status codes
- `probes`: requests for paths that only attackers look for (`.env`, `wp-`, `.php`, `.git`, `admin`)
- `probe_hits_200`: probes that got a 200 response (should always be 0)
- `top_country`, `us_share_pct`: busiest country by request count, and the US share of all requests
