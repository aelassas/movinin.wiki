1. Create `api/.env.docker` (Check `api/.env.docker.example`)

2. Create `backend/.env.docker` (Check `backend/.env.docker.example`)

3. Create `fontend/.env.docker` (Check `frontend/.env.docker.example`)

4. Start the development environment:

   ```bash
   docker-compose -f docker-compose.dev.yml up -d
   ```

5. Access the services:

   - Frontend: http://localhost:8080
   - Backend: http://localhost:3003
   - API: http://localhost:4004
   - MongoDB Express: http://localhost:8084