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