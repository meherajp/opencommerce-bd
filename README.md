# OpenCommerce BD

Store operations • দোকানের হিসাব. Local single-user edition, MIT.

Open index.html directly or run `python3 -m http.server 8101 --bind 127.0.0.1` in this directory. Open the printed address. For Docker run `docker build -t opencommerce-bd .` then `docker run --rm -p 127.0.0.1:8080:80 opencommerce-bd` and visit http://localhost:8080.

Use a dedicated browser profile and origin. Records live in localStorage, unencrypted. Clearing browser data removes them. Export JSON regularly. Never commit exports or enter credentials. No server sync, provider API, automated actions or authentication.

One unit per order. COD = price + billed delivery − advance. Delivered margin = price + billed delivery − product cost − courier cost. Returns, overhead and settlement reconciliation excluded. Site tasks are manual.

## Smoke test
Add an entry, change its status, reload and check persistence. Search for its reference, export and inspect JSON, then delete the test entry.
