# Environment Configuration Example

ParallelMinds uses a single consolidated `.env` file at the **project root** (alongside `docker-compose.yml`). Docker Compose automatically reads this file and injects the required variables into each service.

*Location: `.env` (project root)*

```bash
# General
NODE_ENV=development

# Service Ports
ADMIN_PORT=4001                                   # Port for the Admin Backend API
CLIENT_PORT=4002                                  # Port for the Client Backend API
ADMIN_WEB_PORT=5173                               # Port for the Admin Frontend
CLIENT_WEB_PORT=5174                              # Port for the Client Frontend

# PostgreSQL / PostGIS
DB_HOST=db                                        # Use 'db' in Docker Compose, 'localhost' when running locally
DB_PORT=5432                                      # Default PostgreSQL port
DB_NAME=parallelminds                             # Database name
DB_USER=admin                                     # Database username
DB_PASSWORD=your_db_password                      # Database password (shared across db, admin-api, client-api)

# Redis
REDIS_PORT=6379                                   # Default Redis port
REDIS_URL=redis://redis:6379                      # Use 'redis://redis:6379' in Docker Compose, 'redis://localhost:6379' locally

# pgAdmin (Database GUI)
PGADMIN_PORT=5050                                 # Port for pgAdmin web UI
PGADMIN_DEFAULT_EMAIL=admin@example.com           # pgAdmin login email
PGADMIN_DEFAULT_PASSWORD=your_pgadmin_password    # pgAdmin login password

# Security Secrets (Shared between Admin & Client Backends)
JWT_SECRET_KEY=your_generated_secret_here         # Secret for signing JWT tokens
ENCRYPTION_KEY=your_generated_key_here            # 32-byte hex key for data encryption

# Frontend API URLs (Browser-facing, must point to localhost)
VITE_API_BASE_URL=http://localhost:4001/api/admin # Admin Backend API base URL
VITE_BACKEND_BASE_URL=http://localhost:4002       # Client Backend base URL
VITE_BACKEND_PORT=4002                            # Must match CLIENT_PORT

# External Services (Frontend)
VITE_GEOAPIFY_API_KEY=your_geoapify_key_here      # Key for map and address services
VITE_RAPIDAPI_KEY=your_rapidapi_key_here          # Key for external data APIs
```

**Tip:** To generate a secure random 32-byte hex string for `ENCRYPTION_KEY` or `JWT_SECRET_KEY`, run the following command in your terminal:
> ```bash
> node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
> ```
