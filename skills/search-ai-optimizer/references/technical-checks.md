# Basic technical checks

A quick pass, not a full audit. Checked 28 Nov 2026.

| Check | How | Pass |
|---|---|---|
| Indexed | Search Console URL inspection | Page is indexed |
| Crawl rules | robots.txt and page meta tags | Not blocked or noindex by mistake |
| Canonical | Page source or inspection tool | Points to the right page |
| Status | Open or crawl the URL | Loads, no redirect chain |
| Sitemap | XML sitemap | Important pages listed |
| Secure | Address bar | HTTPS with no mixed content |
| Mobile | Real phone | Readable and usable |
| Loading | PageSpeed Insights, LCP | 2.5 seconds or less |
| Response | PageSpeed Insights, INP | 200 milliseconds or less |
| Stability | PageSpeed Insights, CLS | 0.1 or less |
| Links | Crawl or click through | No broken links or orphan pages |

Speed targets: https://web.dev/articles/vitals

Report problems with the page address and who should fix them.
Ask before changing robots.txt, redirects or canonicals.
