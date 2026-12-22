# 6 levels of caching: the full list

From The Deploy Lab reel "6 levels of caching: from no cache to the edge". Free. Each level fixes what broke the level before.

| Level | What you run | What it fixes | What breaks next |
|---|---|---|---|
| 1 | No cache | Nothing to keep in sync | Every request hits the database; it slows down as traffic grows |
| 2 | An in-memory cache inside your app (a map, an LRU) | Repeated reads are instant | Several app servers each keep their own copy and disagree |
| 3 | A shared cache (Redis, Memcached) | Every server reads the same copy, usually in under a millisecond | Cached data goes stale when the database changes |
| 4 | Expiry: a TTL on every key, delete on write | Stale data has a time limit and is removed when it changes | Your app still builds every page, even identical ones |
| 5 | A proxy cache in front of your app (NGINX, Varnish) | Whole responses served without touching your code | Users far from your servers still wait for the round trip |
| 6 | A CDN | Copies served from locations near the user | (You're at the top. Now it's invalidation, cost and cache keys.) |

## Try each level

1. Time one request to your slowest endpoint: that is your baseline
2. Cache one expensive function in memory (for example Python `functools.lru_cache`)
3. `docker run -d -p 6379:6379 redis` (local test only), then `SET price 10` and `GET price` from `redis-cli`
4. `SET price 10 EX 60` and watch `TTL price` count down; delete the key in the same code path that updates the price
5. Add `Cache-Control: public, max-age=60` to a page and put a caching proxy in front of it
6. Serve your static files through a CDN and check the response headers for a cache hit

## Learn more (official docs only)

- HTTP caching (MDN): https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching
- Redis EXPIRE: https://redis.io/docs/latest/commands/expire/
- NGINX proxy_cache: https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_cache

Follow @thedeployailab on Instagram and The Deploy Lab on YouTube for one DevOps idea a day.
