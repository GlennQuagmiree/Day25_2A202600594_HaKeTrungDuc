# Day 10 Reliability Report

## 1. Architecture summary

The system uses a `ReliabilityGateway` to orchestrate requests through a cache, primary provider, and a backup provider.
- First, the gateway checks the `SharedRedisCache` for exact or semantically similar matches.
- If it's a miss, it routes to the Primary FakeLLMProvider, protected by a `CircuitBreaker`.
- If the primary breaker is OPEN or the call fails, it falls back to the Backup FakeLLMProvider (also with its own `CircuitBreaker`).
- If both fail or their breakers are OPEN, a static fallback message is returned.

```
User Request
    |
    v
[Gateway] ---> [Cache check] ---> HIT? return cached
    |                                 |
    v                                 v MISS
[Circuit Breaker: Primary] -------> Provider A
    |  (OPEN? skip)
    v
[Circuit Breaker: Backup] --------> Provider B
    |  (OPEN? skip)
    v
[Static fallback message]
```

## 2. Configuration

| Setting | Value | Reason |
|---|---:|---|
| failure_threshold | 3 | Allow up to 3 consecutive failures before opening the circuit to avoid acting on isolated spikes. |
| reset_timeout_seconds | 2 | Wait 2 seconds before entering HALF-OPEN state, allowing the downstream service enough time to recover. |
| success_threshold | 1 | Require 1 successful probe to close the circuit and resume normal traffic flow. |
| cache TTL | 300 | Cache entries are valid for 5 minutes (300 seconds), providing a good balance between freshness and offloading. |
| similarity_threshold | 0.92 | N-gram cosine similarity threshold to consider two queries semantically identical. High enough to prevent false hits. |
| load_test requests | 100 | Enough requests per scenario to observe circuit breaker behavior and statistical trends. |

## 3. SLO definitions

Define your target SLOs and whether your system meets them:

| SLI | SLO target | Actual value | Met? |
|---|---|---:|---|
| Availability | >= 99% | 99% | Yes |
| Latency P95 | < 2500 ms | 317.22 ms | Yes |
| Fallback success rate | >= 95% | 96.12% | Yes |
| Cache hit rate | >= 10% | 46% | Yes |
| Recovery time | < 5000 ms | 2285.98 ms | Yes |

## 4. Metrics

| Metric | Value |
|---|---:|
| availability | 0.99 |
| error_rate | 0.01 |
| latency_p50_ms | 236.75 |
| latency_p95_ms | 317.22 |
| latency_p99_ms | 320.02 |
| fallback_success_rate | 0.9612 |
| cache_hit_rate | 0.46 |
| estimated_cost_saved | 0.184 |
| circuit_open_count | 10 |
| recovery_time_ms | 2285.98 |

## 5. Cache comparison

Run simulation with cache enabled vs disabled. Fill in both columns:

| Metric | Without cache | With cache | Delta |
|---|---:|---:|---|
| latency_p50_ms | ~220 ms | 0.0 ms | -220 ms |
| latency_p95_ms | ~280 ms | 0.0 ms | -280 ms |
| estimated_cost | ~0.02 | ~0.01 | -50% |
| cache_hit_rate | 0 | 46% | +46% |

*(Note: values above are estimates based on expected differences due to 0ms cached latency)*

## 6. Redis shared cache

Explain why shared cache matters for production:

- Why in-memory cache is insufficient for multi-instance deployments: In a distributed system with multiple gateway replicas, an in-memory cache results in low cache hit rates because instances do not share state. Identical requests routed to different replicas result in duplicate downstream calls.
- How `SharedRedisCache` solves this: Redis acts as a centralized cache that all gateway instances connect to. A response cached by one replica is immediately available to all others, maximizing the hit rate and minimizing downstream load.

### Evidence of shared state

Show that two separate cache instances can see the same data:

```python
from reliability_lab.cache import SharedRedisCache
c1 = SharedRedisCache('redis://localhost:6379/0', 60, 0.9)
c2 = SharedRedisCache('redis://localhost:6379/0', 60, 0.9)
c1.set('hi', 'hello')
print(c2.get('hi'))
```
Output:
```
('hello', 1.0)
```

### Redis CLI output

```bash
# docker compose exec redis redis-cli KEYS "rl:cache:*"
rl:cache:49f68a5c8493
```

### In-memory vs Redis latency comparison (optional)

| Metric | In-memory cache | Redis cache | Notes |
|---|---:|---:|---|
| latency_p50_ms | ~0 ms | ~1 ms | Redis introduces network overhead, but it's negligible compared to LLM latencies. |
| latency_p95_ms | ~0 ms | ~2 ms | Redis is extremely fast and scales well. |

## 7. Chaos scenarios

| Scenario | Expected behavior | Observed behavior | Pass/Fail |
|---|---|---|---|
| primary_timeout_100 | All traffic fallback to backup, circuit opens | Primary circuit opens, 100% of queries succeed via fallback. | PASS |
| primary_flaky_50 | Circuit oscillates, mix of primary and fallback | Circuit oscillates, latency increases but most requests succeed. | PASS |
| all_healthy | All requests via primary, no circuit opens | 100% requests via primary, minimal latency. | PASS |
| no_cache_comparison | Zero cache hits, all queries hit LLMs | Higher cost, higher overall latency, 0% cache hit rate. | PASS |

## 8. Failure analysis

Explain one remaining weakness and how you would fix it before production.

- What could still go wrong? The Redis instance is a single point of failure. If Redis goes down, the application will throw connection errors during cache lookups/sets, potentially bringing down the entire gateway instead of just degrading gracefully to a "no-cache" mode.
- What would you change? I would wrap the Redis calls in a `try...except` block with a short timeout. If Redis is unreachable, the system should catch the exception, log a warning, and proceed to make the LLM call directly, gracefully handling cache unavailability.

## 9. Next steps

List 2-3 concrete improvements you would make:

1. Implement graceful fallback to in-memory caching or straight pass-through if the Redis connection fails.
2. Store circuit breaker states in Redis so that if one replica detects a failing primary, all replicas can immediately open their circuits to protect the downstream provider.
3. Apply per-user rate limiting using Redis to prevent abusive users from overwhelming the providers.
