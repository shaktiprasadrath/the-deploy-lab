# The 4 lines that make Claude's Kubernetes diagram show your weak points

From the reel "Claude drew my Kubernetes app". Free. Tested with Claude Sonnet on 31 Dec 2026, one run per step. Your drawing will look a little different each time.

## The full prompt

Change the first paragraph and the numbers to match your app.

```text
Make a diagram of my app on Kubernetes: users reach an ingress; the ingress sends traffic to a web pod and an api pod; the api uses a redis cache, a postgres database and the external Stripe API. Draw it top to bottom for a phone screen. Return only one SVG, 1000 wide and 1000 tall, text at least 26px.
Put a box around each namespace: shop (web, api) and data (redis, postgres).
Use one color per type: traffic, app, data, external.
Write on every arrow what it carries, and the port.
Mark in red every part that has only one copy: web 3, api 3, redis 1, postgres 1.
```

## What each line adds

| Line | What you can see now |
|---|---|
| Box around each namespace | What lives together |
| One color per type | Traffic, app, data and outside services at a glance |
| Label every arrow | What to check when a connection fails |
| Red for only one copy | The parts with no spare |

## Before and after

First try, without the 4 lines:

![First drawing](before.svg)

With the 4 lines:

![Final drawing](after.svg)

## Where to get your real numbers

Claude does not know your cluster. In our test we typed the number of copies ourselves. Get yours with:

```bash
kubectl get deployments,statefulsets -A
```

The READY column shows the copies, for example `1/1` or `3/3`.

## Careful

1. Check every port and arrow: if you do not give a port, Claude guesses a common one. In our test it chose the web and api ports itself.
2. Remove company names, addresses and secrets before you paste anything into an AI tool.
3. Red means "only one copy". That is not always wrong: a cache you can lose may be fine, a database usually is not.

Follow @thedeployailab on Instagram and The Deploy Lab on YouTube.
