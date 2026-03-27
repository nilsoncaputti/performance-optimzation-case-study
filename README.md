# Case Studies

Real-world engineering problems I diagnosed and resolved across production environments — covering database performance, third-party API integration, and system reliability.

---

## 1. Preventing Runaway Queries in Production

### Context
A high-traffic SaaS platform experienced repeated database CPU saturation, causing elevated API latency and increasing the risk of user-visible degradation.

### Problem
Database CPU utilization periodically reached 100%, creating instability during peak usage.

### Diagnosis
- Analyzed CloudWatch metrics to correlate latency spikes with database load
- Used database process lists to identify a long-running query on a critical request path
- Discovered an unbounded query caused by a missing `WHERE` clause, resulting in full-table scans under production traffic

### Decision
Chose to fix the root cause and introduce systemic safeguards, rather than scaling database resources and masking the issue.

### Solution
- Corrected the query and deployed an immediate production fix
- Added code-level safeguards to prevent unbounded queries in high-traffic request paths
- Introduced a lightweight pre-deploy validation check to catch missing `WHERE` clauses before release

### Outcome
- Restored API performance and eliminated recurring CPU saturation
- Prevented recurrence of similar incidents through automated safeguards
- Increased confidence in production query safety without infrastructure scaling

---

## 2. Handling Third-Party API Rate Limits at Scale (Cost-Aware Design)

### Context
A real estate platform depended on an external geocoding provider for location-based search and matching.

### Problem
The provider enforced a strict rate limit, while user traffic generated bursty geocoding demand that exceeded allowed throughput.

### Decision
Chose an architecture-level throttling and caching strategy instead of upgrading API plans or degrading the user experience.

### Constraints
- Hard third-party rate limits
- Near-real-time user experience expectations
- GDPR constraints on location data
- No increase in external API quota or cost

### Solution
- Introduced an asynchronous processing pipeline using Kafka with retry and dead-letter topics
- Applied controlled throttling via a worker pool to stay within provider limits
- Implemented caching and deduplication of normalized addresses and coordinates
- Served subsequent location queries from PostGIS-backed storage to minimize external calls

### Outcome
- Maintained stable geocoding under peak load while staying within existing provider limits
- Achieved sub-200ms latency for location queries on cache hits
- Avoided increased third-party API costs while preserving user experience

---

## 3. Reducing Database Load in a Long-Running Production System

### Context
A legacy production platform running for nearly a decade on Kubernetes with an AWS RDS backend began exhibiting sustained database CPU saturation.

### Problem
Database CPU usage frequently reached ~100% under normal traffic, degrading application performance.

### Diagnosis
- Analyzed RDS and CloudWatch metrics to identify performance hotspots
- Reviewed slow query logs and isolated two consistently long-running queries
- Identified subqueries with filtering logic embedded in `SELECT` clauses, preventing effective index usage

### Decision
Chose query-level optimization over infrastructure scaling or system rewrites to minimize risk and address the true bottleneck.

### Root Cause
Query patterns that were acceptable when data volume was small no longer scaled after years of organic growth, resulting in repeated full-table scans.

### Solution
- Rewrote queries to apply filtering correctly and avoid unnecessary scans
- Validated execution plans to ensure predictable index usage
- Deployed changes with monitoring to confirm sustained improvement

### Outcome
- Returned database CPU utilization to stable levels
- Eliminated recurring performance degradation without scaling infrastructure
- Restored predictable performance for a long-running production system
