# Production Guidelines 

When aiming to take Capuchin out into live production (e.g. AWS, Render, DigitalOcean etc) there are strict guidelines embedded inside our architecture that must be followed.

## 1. Scratch Containers for Backend Go Modules
Our production `Dockerfile` for the API initiates compilation natively and binds binaries inside a `scratch` environment. This dramatically trims memory overhead, ensuring the final image is effectively simply executable binaries. Do not change this base format without explicit performance checks. 

## 2. Nginx Abstractions
The frontend is hosted cleanly out of statically dumped Vite allocations via Nginx. When debugging caching mechanisms natively, examine the built production output `index.html` mapping against nginx routing rather than examining Vite HMR logic. 

## 3. Environment Overrides
- Never leave `.env` exposed. 
- Ensure `POSTGRES_PASSWORD` and `JWT_SECRET` are securely encrypted on your deployment provider.
- Tighten the CORS bindings in `cmd/server/main.go` from `*` to strictly allow-listed domains to prevent cross-site request attacks.

## 4. Port Conflicts
Avoid hard-binding standard execution ports natively. We recommend allocating abstract ports over Docker boundaries (`SERVER_PORT`, `CLIENT_PORT`) allowing Reverse Proxy services (Traefik/Nginx) to safely load balance upstream traffic.
