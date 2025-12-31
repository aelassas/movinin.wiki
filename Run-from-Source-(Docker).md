1. Create `backend/.env.docker` (Check `backend/.env.docker.example`)

2. Create `admin/.env.docker` (Check `admin/.env.docker.example`)

3. Create `fontend/.env.docker` (Check `frontend/.env.docker.example`)

4. Start the development environment:

   ```bash
   docker-compose -f docker-compose.dev.yml up -d
   ```

5. Access the services:

   - Frontend: http://localhost:8081
   - Admin Panel: http://localhost:3003
   - Backend Server: http://localhost:4004
   - MongoDB Express: http://localhost:8084

An admin user is automatically created with the email provided in `MI_ADMIN_EMAIL` in backend/.env.docker and `M00vinin` as password. You can change the password once you login to the admin panel.

**Important:**

For Docker-based development, Hot Module Replacement (HMR) needs explicit port and host configuration so the Vite dev server can communicate correctly between the container and the browser.

For `admin/.env.docker`, make sure to include these configs:
```yaml
# for development inside docker
VITE_PORT=3003
VITE_HMR_HOST=localhost
VITE_HMR_PORT=3003
VITE_HMR_CLIENT_PORT=3003
```

For `frontend/.env.docker`, make sure to include these configs:
```yaml
# for development inside docker
VITE_PORT=8081
VITE_HMR_HOST=localhost
VITE_HMR_PORT=8081
VITE_HMR_CLIENT_PORT=8081
```

These settings ensure that HMR works reliably for both the frontend and the admin dashboard when running inside Docker, enabling live reloads without requiring a full page refresh.