## Method 1: Docker container
This approach is recommended for development as well as production workload as it bootstraps all the requirements to run the project.

**For Development**
```sh
make dev # if cmake is installed
# OR
docker compose --env-file .env -f compose-dev.yml
```

**For production**

```bash
make prod
# OR
docker compose --env-file .env -f compose.yml up --build
```

## Method 2: Native

### Prerequisites
1. Go (1.24 and above)
2. Node.js + npm
3. Postgresql

### Running server 
For development
``` Bash
cd backend
go run cmd/server/main.go
```

### Running client
``` Bash
cd frontend
npm run dev
```