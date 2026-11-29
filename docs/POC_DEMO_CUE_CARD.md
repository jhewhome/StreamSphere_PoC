# StreamSphere PoC — 1-Page Demo Cue Card

**Use during oral presentation / recording (about 3–5 minutes).**  
Accounts: `viewer1 / viewer123` · `admin / admin123`  
App: http://localhost:8000 · API docs: http://localhost:8000/docs

---

## Before you start (30 sec)
```powershell
cd "D:\MSIT\Subjects\AODB\Group Project\StreamSphere_PoC"
docker compose ps
```
Say: “Our PoC is running with PostgreSQL, MongoDB, and a REST API. This is a focused prototype, not the full TO-BE stack.”

---

## 1) Live Demo — transaction processed (≈90 sec)

**Do**
1. Open http://localhost:8000/login → sign in as `viewer1`
2. Show **Recommendations** (scores visible)
3. Click **Mark watched** or **Rate 5★** on one title
4. Open **History** and show the new record

**Say**
> “This is our transaction flow. The REST API receives the request, writes viewing or rating data to PostgreSQL, confirms the movie exists in MongoDB using a shared movie_id, and returns the result to the UI.”

**Optional API proof**
- In `/docs`, run `POST /api/users/2/ratings` with `{"movie_id":110,"rating":5}`
- Then `GET /api/users/2/history`

---

## 2) Logs — audit trail (≈45 sec)

**Do**
1. Login as `admin` → http://localhost:8000/admin
2. Import a movie (manual form is fine)
3. Show **Audit logs** (`LOGIN`, `MOVIE_IMPORT`, etc.)

**Or terminal**
```powershell
docker exec -it streamsphere-postgres psql -U streamsphere -d streamsphere -c "SELECT log_id, user_id, action, details, created_at FROM audit_logs ORDER BY log_id DESC LIMIT 8;"
```

**Say**
> “For governance evidence, important actions are written to PostgreSQL audit_logs. This shows who did what and when.”

**If asked about Kafka**
> “Kafka event streaming is part of our full TO-BE architecture. It is outside this initial PoC scope. Here we demonstrate audit logging in PostgreSQL.”

---

## 3) Metrics — response time / query performance (≈45 sec)

**Do (easiest)**
1. Open http://localhost:8000/docs
2. Authorize as viewer
3. Call `GET /api/users/2/recommendations`
4. Point to `elapsed_ms` in the response

**Optional stronger proof**
- Browser DevTools → Network → show request duration  
- Or:
```powershell
docker exec -it streamsphere-postgres psql -U streamsphere -d streamsphere -c "EXPLAIN ANALYZE SELECT preferred_genre FROM user_preferences WHERE user_id = 2;"
```

**Say**
> “We measure recommendation processing time through the API. In our local run, elapsed_ms was about 25 to 30 milliseconds. This is PoC-scale evidence, not a production load test.”

---

## Closing line (≈20 sec)

> “This PoC validates three goals from our roadmap: polyglot persistence with PostgreSQL and MongoDB, REST API integration, and basic recommendation ranking. Broader components such as Redis, vector search, and Kafka remain in the TO-BE design for later implementation.”

---

## Quick fallback if UI fails
1. `docker compose up -d`
2. Use only http://localhost:8000/docs
3. Sequence: `POST /api/login` → recommendations → rating → admin audit-logs → polyglot-proof
