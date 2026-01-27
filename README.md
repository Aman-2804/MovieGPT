# MovieMetric 🎬

**MovieMetric** is a distributed movie analytics backend built with **FastAPI, PostgreSQL, Redis, Celery, and Meilisearch**.  

Instead of querying third-party APIs directly every time, It ingests raw movie data from external APIs, normalizes it into a relational database, precomputes analytics in background jobs, and serves up fast, read-only REST APIs for discovery, analytics, and search.

<img width="1124" height="795" alt="Screenshot 2026-01-27 at 11 16 18 AM" src="https://github.com/user-attachments/assets/d0713216-470e-44df-aa75-e9d1e3f09cf7" />
<p align="center">
  <img src="https://github.com/user-attachments/assets/3f1f2dc4-fac9-4aeb-b591-7569df42b0f9" width="45%" />
  <img src="https://github.com/user-attachments/assets/1b7adb5d-9e05-4aff-950b-d89016a51ce9" width="45%" />
</p>

## What is this?

MovieMetric pulls movie data from TMDB (The Movie Database), crunches the numbers in the background, and serves up fast APIs for discovering movies, analyzing trends, and searching through thousands of films.

Perfect for building movie apps, dashboards, or just exploring what makes movies tick.

## What can it do?

✨ **Movie Discovery** - Browse movies, get details, find trending films  
📊 **Analytics** - See which genres are most popular, how ratings changed by decade  
🔍 **Search** - Full-text search with filters (rating, year, genre)  
⚡ **Fast** - Precomputed analytics and Redis caching for lightning-fast responses  
🤖 **Automated** - Background jobs handle data updates while you sleep

## Technologies Used

- **Python** with FastAPI for the API
- **PostgreSQL** for storing movies and analytics
- **Redis** for caching and task queues
- **Celery** for background processing
- **Meilisearch** for fast search
- **Docker** to run everything easily

## Quick Start

### Prerequisites

- Python 3.9+
- Docker Desktop
- A TMDB API key ([get one here](https://www.themoviedb.org/settings/api))

### Setup

1. **Clone the repo**
   ```bash
   git clone git@github.com:Aman-2804/MovieGPT.git
   cd MovieGPT
   ```

2. **Create environment file**
   
   Create `infra/.env` file (required before starting services):
   ```bash
   cd infra
   cat > .env << 'EOF'
   DATABASE_URL=postgresql+psycopg2://moviegpt:moviegpt@postgres:5432/moviegpt
   REDIS_URL=redis://redis:6379/0
   CELERY_BROKER_URL=redis://redis:6379/0
   CELERY_RESULT_BACKEND=redis://redis:6379/1
   MEILI_URL=http://meilisearch:7700
   MEILI_MASTER_KEY=dev_master_key
   TMDB_API_KEY=your_tmdb_api_key
   EOF
   ```
   
   Or manually create `infra/.env` and paste the content above (replace `your_tmdb_api_key` with your actual TMDB API key if you plan to fetch fresh data).

3. **Build and start services**
   ```bash
   cd infra
   docker compose build
   docker compose up -d
   ```
   
   Wait about 30 seconds for all services to start up.

4. **Run database migrations**
   ```bash
   docker compose exec -w /app/services/api api python -m alembic upgrade head
   ```
   
   Or if running migrations locally (requires Python dependencies installed):
   ```bash
   cd services/api
   alembic upgrade head
   ```

5. **Load some data**
   
   Option 1: Import pre-populated database (fastest, recommended)
   ```bash
   cd infra
   docker compose exec -T postgres psql -U moviegpt -d moviegpt < ../data/database_dump.sql
   ```
   
   Option 2: Fetch fresh data from TMDB (requires valid TMDB_API_KEY)
   ```bash
   curl -X POST http://localhost:8000/admin/ingest/run
   ```
   
   Check job status:
   ```bash
   curl http://localhost:8000/admin/jobs/{task_id}
   ```

6. **Build search index**
   ```bash
   curl -X POST http://localhost:8000/admin/search/build-index
   ```
   
   Wait a few seconds, then verify search works:
   ```bash
   curl "http://localhost:8000/search?q=batman"
   ```

7. **Verify everything is working**
   ```bash
   curl http://localhost:8000/health
   ```

That's it! The API is running at http://localhost:8000

### Troubleshooting

If you encounter errors, check these common issues:

**"env file not found" error:**
- Make sure you created `infra/.env` before running `docker compose up`
- The file must be in the `infra/` directory

**"ModuleNotFoundError" or missing dependencies:**
- Rebuild containers: `cd infra && docker compose build`
- Then restart: `docker compose up -d`

**Worker/Scheduler not starting:**
- Check logs: `docker compose logs worker`
- Rebuild worker: `docker compose build worker && docker compose up -d worker`

**Search index not available:**
- Make sure the build-index task completed: Check job status at `/admin/jobs/{task_id}`
- Rebuild index: `curl -X POST http://localhost:8000/admin/search/build-index`
- Wait a few seconds for indexing to complete

**Database connection errors:**
- Wait for PostgreSQL to be healthy: `docker compose ps` (should show "healthy")
- Check if migrations ran: `docker compose exec api python -m alembic current`

**Check service status:**
```bash
docker compose ps
curl http://localhost:8000/health
```

## Project Structure

```
MovieGPT/
├── services/
│   ├── api/                    # FastAPI application
│   │   ├── app/
│   │   │   ├── main.py        # FastAPI app entry point
│   │   │   ├── db.py          # Database connection
│   │   │   ├── models.py      # SQLAlchemy models
│   │   │   ├── schemas.py     # Pydantic schemas
│   │   │   ├── cache.py       # Redis caching utilities
│   │   │   ├── middleware.py  # Performance monitoring
│   │   │   └── routers/       # API route handlers
│   │   ├── alembic/           # Database migrations
│   │   └── Dockerfile
│   ├── worker/                 # Celery worker
│   │   ├── worker_app/
│   │   │   ├── celery_app.py  # Celery configuration
│   │   │   ├── tasks_ingest.py
│   │   │   ├── tasks_compute.py
│   │   │   └── tasks_search.py
│   │   └── Dockerfile
│   └── scheduler/              # Celery Beat scheduler
│       └── Dockerfile
├── infra/
│   ├── docker-compose.yml     # Service orchestration
│   └── .env                    # Environment variables
├── tests/                      # Test suite
│   ├── unit/                  # Unit tests
│   ├── integration/           # Integration tests
│   └── worker/                # Worker tests
├── scripts/
│   ├── export_db.sh           # Database export
│   └── import_db.sh           # Database import
├── data/
│   └── database_dump.sql      # Pre-populated database
└── requirements.txt           # Python dependencies
```

## API Endpoints (Screenshots for some of them)

### Movies

- `GET /movies` - List movies with pagination
  <img src="https://github.com/user-attachments/assets/3f1f2dc4-fac9-4aeb-b591-7569df42b0f9" width="45%" />
- `GET /movies/{id}` - Get movie by ID
  <img src="https://github.com/user-attachments/assets/1b7adb5d-9e05-4aff-950b-d89016a51ce9" width="45%" />
- `GET /movies/trending` - Get trending movies


### Analytics

- `GET /analytics/top-genres` - Top genres by volume
- `GET /analytics/ratings-by-decade` - Average ratings by decade

### Search

- `GET /search?q={query}` - Full-text search with filters
  - Query params: `min_rating`, `year`, `genre`, `limit`, `offset`
<img src="https://github.com/user-attachments/assets/8b891dfb-8693-408b-bd1b-ba6c426b0021" width="45%" />

### Admin

- `POST /admin/ingest/run` - Trigger data ingestion
- `POST /admin/compute/trending` - Compute trending scores
- `POST /admin/compute/genre-stats` - Compute genre statistics
- `POST /admin/compute/ratings-by-decade` - Compute ratings by decade
- `POST /admin/compute/recommendations` - Generate recommendations
- `POST /admin/compute/all` - Run all compute tasks
- `POST /admin/search/build-index` - Build Meilisearch index
- `GET /admin/jobs/{task_id}` - Get job status

### Health & Metrics

- `GET /health` - Service health checks
<img src="https://github.com/user-attachments/assets/b53d0670-150f-4173-b5f1-3400d562c753" width="45%" />

- `GET /metrics` - System metrics and performance data

### API Documentation
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

## How It Works

The system runs in three parts:

1. **API Service** - Fast, read-only endpoints that serve precomputed data
2. **Worker** - Background jobs that fetch movies and compute analytics
3. **Scheduler** - Automatically runs updates on a schedule

Heavy computation happens offline, so the API stays fast. Analytics are precomputed daily, meaning you get instant responses instead of waiting for calculations.

## Development

### Run API locally
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -r services/api/requirements.txt

export DATABASE_URL=postgresql://moviegpt:moviegpt@localhost:5432/moviegpt
export REDIS_URL=redis://localhost:6379/0
export CELERY_BROKER_URL=redis://localhost:6379/0
export CELERY_RESULT_BACKEND=redis://localhost:6379/1
export MEILI_URL=http://localhost:7700
export MEILI_MASTER_KEY=dev_master_key
export TMDB_API_KEY=your_api_key

python -m uvicorn services.api.app.main:app --reload
```

### Run Worker
```bash
celery -A services.worker.worker_app.celery_app worker --loglevel=info
```

### Run Scheduler
```bash
celery -A services.worker.worker_app.celery_app beat --loglevel=info
```

## Testing

The project includes unit, integration, and worker tests covering core business logic, API endpoints, and background jobs.

### Run Tests

```bash
pip install -r requirements-dev.txt
pytest
```

## CI/CD

GitHub Actions runs automated tests on every push and pull request.

### CI Configuration

See `.github/workflows/ci.yml` for the complete workflow configuration.

The CI pipeline:
- Runs on every push/PR to `main` and `develop` branches
- Sets up PostgreSQL, Redis, and Meilisearch as services
- Runs all test suites
- Generates coverage reports

## Scheduled Tasks

The scheduler automatically runs:
- **Nightly (2 AM UTC)**: Fetch new movies
- **Nightly (3 AM UTC)**: Recompute trending scores
- **Weekly (Monday 4 AM UTC)**: Rebuild search index

## License

MIT

---

Built with ❤️ for movie lovers and data enthusiasts
