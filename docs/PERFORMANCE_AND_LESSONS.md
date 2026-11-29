# StreamSphere PoC — Performance Metrics & Lessons Learned

Use this for Phase 6 / final report Part 5.4 and 5.5.  
**Rewrite in your group’s own words before TURNITIN.** Do not paste this file unchanged.

Measured on local Docker Desktop (sample run: 29 Nov 2026).

---

## 1) How to gather Performance Metrics

### A. API recommendation time (easiest — already built)
1. Open http://localhost:8000/docs
2. Login via `POST /api/login` (`viewer1` / `viewer123`)
3. Authorize with the token
4. Run `GET /api/users/2/recommendations`
5. Screenshot the JSON field `elapsed_ms`

### B. Browser Network timings
1. Open http://localhost:8000 (logged in as viewer)
2. Press F12 → **Network**
3. Open Recommendations / Catalog / rate a movie
4. Screenshot request Duration for:
   - `/api/users/2/recommendations`
   - `/api/movies`
   - `/api/users/2/ratings`

### C. Database query performance
```powershell
docker exec -it streamsphere-postgres psql -U streamsphere -d streamsphere -c "EXPLAIN ANALYZE SELECT preferred_genre FROM user_preferences WHERE user_id = 2;"

docker exec -it streamsphere-mongo mongosh streamsphere --quiet --eval "db.movies.find({movie_id:132}).explain('executionStats')"
```

---

## 2) Sample metrics table (replace with your screenshots)

| Operation | Metric | Sample value | Evidence |
|---|---|---|---|
| Recommendation workflow (API internal) | `elapsed_ms` | **27.43 ms** | `/docs` response |
| Recommendation request (client) | round-trip time | **~182 ms** | PowerShell / Network tab |
| Catalog list (`GET /api/movies`) | round-trip time | **~83 ms** | client timing |
| Rating write (`POST /api/users/2/ratings`) | round-trip time | **~82 ms** | client timing |
| PostgreSQL preference query | `EXPLAIN ANALYZE` execution | **~0.10 ms** | terminal screenshot |
| MongoDB movie lookup (`movie_id=132`) | `executionTimeMillis` | **1 ms** | mongosh explain |
| Catalog size | documents | **33 movies** | Mongo count / API |

### What to say in the report
> These metrics are from a local PoC environment, not a production load test. They show that the cross-database recommendation workflow completes quickly at prototype scale. Throughput under concurrent users was not measured in this PoC.

### Optional throughput note (honest scope)
If asked about throughput:
> We did not run multi-user load testing. Throughput remains a TO-BE evaluation item. This PoC focuses on functional validation of polyglot persistence and API integration.

---

## 3) Lessons Learned — drafting guide

Write short paragraphs under these prompts (group voice):

### What worked
1. Separating PostgreSQL (users/activity/audit) and MongoDB (catalog) made responsibilities clear.
2. A shared `movie_id` was enough for the PoC join in the API layer.
3. REST endpoints made the demo easy to show in UI and `/docs`.
4. Audit logs gave concrete governance evidence without Kafka.
5. Keeping PoC scope small (no Redis/Kafka/vector) helped us finish a working prototype.

### What didn’t work / was harder
1. Docker Desktop/WSL startup blocked early testing.
2. Cross-database consistency has no native foreign keys — the API must validate movie IDs.
3. Calling the recommendation “AI” can overstate the method; it is genre-overlap ranking, not vector search.
4. Full TO-BE claims (caching, streaming events) are not proven by this PoC.

### What we would improve next
1. Add Redis for session/hot feed caching.
2. Add Kafka for event propagation and richer audit/event trails.
3. Add vector embeddings for semantic recommendations.
4. Add automated reconciliation between PostgreSQL references and MongoDB catalog IDs.
5. Run a basic load test for concurrent recommendation requests.

### Sample closing sentence (rewrite)
> The PoC confirmed that StreamSphere’s core polyglot and API design is implementable. Broader performance, streaming, and semantic AI capabilities remain part of the TO-BE architecture and should be validated in later iterations.

---

## 4) Submission checklist

- [ ] Screenshot of `elapsed_ms` from recommendations API
- [ ] Screenshot of Network timings (optional but strong)
- [ ] Screenshot of Postgres `EXPLAIN ANALYZE`
- [ ] Screenshot of Mongo explain / count
- [ ] Metrics table inserted in report
- [ ] Lessons Learned written in own words (worked / didn’t / improve)
- [ ] Clear statement that metrics are PoC-scale, not production proof
