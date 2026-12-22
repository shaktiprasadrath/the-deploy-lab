# 7 free Google Cloud tools: the full list

From The Deploy Lab reel "7 free Google Cloud tools (and the limits that keep them free)". Free.

Limits are Google Cloud's "Free Tier" (always free), from https://docs.cloud.google.com/free/docs/free-cloud-features, read 18 Dec 2026. Google can change them: check that page before you build on them.

| # | Tool | Free every month | Good for |
|---|---|---|---|
| 1 | Compute Engine | 1 non-preemptible e2-micro VM in us-west1, us-central1 or us-east1, plus 30 GB-months standard persistent disk | A tiny always-on server, a bot, a cron job |
| 2 | Cloud Run | 2 million requests, 360,000 GB-seconds of memory, 180,000 vCPU-seconds, 1 GB outbound from North America | Any container as an HTTPS service, scales to zero |
| 3 | BigQuery | 1 TiB of queries, 10 GiB of storage | SQL over big data sets, including Google's public data sets |
| 4 | Cloud Storage | 5 GB-months regional storage (US regions only), 5,000 Class A and 50,000 Class B operations, 100 GB outbound from North America | Files, backups, a static website |
| 5 | Firestore | 1 GiB storage per project; 50,000 reads, 20,000 writes, 20,000 deletes per day | A small app database |
| 6 | Cloud Build | 2,500 build-minutes (e2-standard-2, default pool) | Your CI: build and test on every push |
| 7 | Cloud Shell | Free access, with 5 GB of persistent disk | A terminal in your browser |

Also on the same page: Pub/Sub (10 GiB of messages), Cloud Run functions (2 million invocations), Secret Manager (6 active secret versions), Artifact Registry (0.5 GB), and one free GKE Autopilot or zonal Standard cluster (the credit covers the cluster fee only, not the nodes).

## Before you start

1. The Free Tier needs a billing account, so a card is on file.
2. Set a budget alert first: Billing, Budgets and alerts, Create budget, for example 5 dollars with alerts at 50, 90 and 100 percent. A budget alert warns you; it does not stop spending.
3. Stay in the listed regions and machine types. A bigger VM or another region is billed.
4. New accounts also get a Free Trial: 300 dollars of credit for 90 days. That is separate from the always-free limits above.

Follow @thedeployailab on Instagram and The Deploy Lab on YouTube for one DevOps idea a day.
