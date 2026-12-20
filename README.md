# Multi-Environment Application Deployment Using Docker

## 1. Project Overview

In this project, I deployed a multi-environment application using Docker and Docker Compose.

The application consists of three main application components:

- React frontend
- Flask Development Backend
- Flask Production Backend

I also configured MongoDB as the database and used Nginx to serve the React frontend.

The complete application runs locally using Docker Desktop.

## 2. What I Implemented

### Backend Development Environment

- Created a Dockerfile inside `backend/dev`.
- Used Python 3.10 Slim as the base image.
- Installed the required Python dependencies using `requirements.txt`.
- Configured the application to run on port `3001`.
- Connected the development backend to the `dev_db` MongoDB database.

### Backend Production Environment

- Created a separate Dockerfile inside `backend/prod`.
- Used Python 3.10 Slim as the base image.
- Installed the required Python dependencies.
- Configured the application to run on port `3002`.
- Connected the production backend to the `prod_db` MongoDB database.

Both backends run independently in separate containers.

### Frontend Deployment

- Created a Dockerfile inside the frontend directory.
- Implemented a multi-stage Docker build.
- Used Node.js 20 Alpine to install dependencies and build the React application.
- Used Nginx Alpine to serve the generated React production build.
- Created `nginx.conf` to support React Router navigation for `/dev` and `/prod`.
- Exposed the frontend on port `3000`.

### MongoDB Configuration

- Used the official MongoDB 7 Docker image.
- Configured a persistent Docker volume named `mongo_data`.
- Configured separate databases for development and production.
- Added a MongoDB health check using `mongosh`.
- Configured backend services to wait until MongoDB becomes healthy.

### Docker Compose Configuration

Created a root-level `docker-compose.yml` to manage all four containers:

1. MongoDB
2. Development Backend
3. Production Backend
4. React Frontend

Configured port mappings, environment variables, service dependencies, and persistent storage.

All containers communicate through the Docker Compose network.

## 3. Application Architecture

```text
             Browser
                |
                v
        React Frontend
          Nginx :3000
                |
        +-------+-------+
        |               |
        v               v
   Flask Dev       Flask Production
     :3001              :3002
        |               |
        v               v
      dev_db           prod_db
        |               |
        +-------+-------+
                |
             MongoDB
             :27017
```

## 4. Project Structure

```text
MultienvApp/
│
├── backend/
│   ├── dev/
│   │   ├── Dockerfile
│   │   ├── app.py
│   │   └── requirements.txt
│   │
│   └── prod/
│       ├── Dockerfile
│       ├── app.py
│       └── requirements.txt
│
├── frontend/
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── package.json
│   ├── public/
│   └── src/
│
├── screenshots/
│
├── submission/
│   └── submission-info.txt
│
├── docker-compose.yml
└── README.md
```

## 5. Deployment Commands

Build and start all containers:

```powershell
docker compose up -d --build
```

Check running containers:

```powershell
docker compose ps
```

View application logs:

```powershell
docker compose logs
```

Stop all containers:

```powershell
docker compose down
```

## 6. Application URLs

| Component | URL |
|---|---|
| Frontend Home | http://localhost:3000 |
| Development Page | http://localhost:3000/dev |
| Production Page | http://localhost:3000/prod |
| Development API | http://localhost:3001/api/tickets |
| Production API | http://localhost:3002/api/tickets |

## 7. Testing Performed

After deployment, I performed the following tests:

**Container Status**

```powershell
docker compose ps -a
```

Verified that all four containers were running and MongoDB showed a healthy status.

**Development Backend API**

```powershell
Invoke-RestMethod http://localhost:3001/api/tickets
```

Verified that the API returned the Development environment.

**Production Backend API**

```powershell
Invoke-RestMethod http://localhost:3002/api/tickets
```

Verified that the API returned the Production environment.

**Frontend Testing**

Opened and verified all three pages in the browser:

- Home page
- Development tickets page
- Production tickets page

All three pages loaded successfully.

**MongoDB Health Check**

```powershell
docker inspect --format='{{json .State.Health}}' multienv-mongo
```

Verified that MongoDB reported a healthy status.

## 8. Screenshots

The `screenshots` directory contains evidence of:

- Docker container status
- Frontend home page
- Development environment
- Production environment
- Development API response
- Production API response
- MongoDB health check

## 9. Conclusion

Successfully deployed a multi-environment application locally using Docker and Docker Compose.

Created separate development and production Flask backend containers, deployed the React frontend using a multi-stage Docker build with Nginx, and configured MongoDB with persistent storage and health checks.

Verified that all services were running and that both backend APIs and all frontend pages were accessible.
