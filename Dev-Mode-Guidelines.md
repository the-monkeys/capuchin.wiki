# Dev Mode Guidelines

This document outlines best practices to effectively leverage development tools when writing code locally. 

## 1. Hot Reloading Overview
Capuchin utilizes an advanced, dynamic refresh system for both backend and frontend domains avoiding manual restart cycles entirely.
- **Backend (Air):** Go tracks file changes efficiently via `.air.toml`. Notice that logs will stream twice on a crash (once for the binary compile crash, and once attempting to reconnect port bindings). Wait for `building...` to conclude before querying. 
- **Frontend (Vite):** Vite streams modular changes near-instantly via Hot Module Replacement. Because state acts optimistically, doing hard browser refreshes (`cmd + r`) is occasionally required if modifying overarching Context Hooks.

## 2. Docker Logs
During Development, Docker containers stream a merged output terminal line if launched using `make dev` or `docker-compose up`.
If isolating a specific backend glitch, isolate Docker logs natively:
```bash
docker logs capuchin-server -f 
```

## 3. Database Debugging natively
For debugging active data models natively while hot-loading processes spin efficiently:
```bash
docker exec -it capuchin-db psql -U capuchin_user -d capuchin_dev
``` 
*(Note: Refer to your `.env.example` file for precise user mappings during initialization)*.

## 4. Integration Check
A testing suite lives inside `backend/test.sh`. It conducts comprehensive sequential automated integration logic. Execute it freely against your running dev `.env` to verify architecture state mappings on endpoints natively before opening PRs.
