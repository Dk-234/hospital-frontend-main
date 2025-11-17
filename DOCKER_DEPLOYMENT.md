# Hospital Management System (HMS) Frontend - Docker Deployment

## 🚀 Quick Start

Deploy the HMS frontend with a single command:

```bash
docker-compose up -d
```

## 📋 Prerequisites

- Docker Desktop installed and running
- Docker Compose (included with Docker Desktop)

## 🛠️ Deployment Commands

### Build and Start the Application
```bash
docker-compose up -d
```

### View Logs
```bash
docker-compose logs -f hospital-frontend
```

### Stop the Application
```bash
docker-compose down
```

### Rebuild and Restart
```bash
docker-compose up -d --build
```

### Remove Containers and Volumes
```bash
docker-compose down -v
```

## 🌐 Access the Application

Once deployed, access the HMS frontend at:
- **URL:** http://localhost:3000

## 📁 Docker Files Overview

- **Dockerfile**: Multi-stage build for optimized production image
  - Stage 1: Build React app with Node.js
  - Stage 2: Serve with Nginx
  
- **docker-compose.yml**: Orchestration configuration
  - Container name: `hms-frontend`
  - Port mapping: `3000:80`
  - Auto-restart enabled
  
- **nginx.conf**: Web server configuration
  - Client-side routing support
  - Gzip compression
  - Security headers
  - Static asset caching

- **.dockerignore**: Excludes unnecessary files from Docker build

## 🔧 Configuration

### Changing the Port
Edit `docker-compose.yml` and modify the ports section:
```yaml
ports:
  - "8080:80"  # Change 8080 to your desired port
```

### Environment Variables
Add environment variables in `docker-compose.yml`:
```yaml
environment:
  - VITE_API_URL=http://your-backend-api:port
  - NODE_ENV=production
```

## 📊 Container Management

### Check Container Status
```bash
docker-compose ps
```

### View Resource Usage
```bash
docker stats hms-frontend
```

### Execute Commands in Container
```bash
docker-compose exec hospital-frontend sh
```

## 🐛 Troubleshooting

### Container Won't Start
```bash
docker-compose logs hospital-frontend
```

### Port Already in Use
Change the port in `docker-compose.yml` or stop the conflicting service.

### Build Issues
```bash
docker-compose build --no-cache
docker-compose up -d
```

## 📝 Notes

- The application runs in production mode
- All dependencies are installed during the build process
- Nginx serves the built static files
- Container restarts automatically unless stopped manually
