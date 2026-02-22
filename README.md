# EC2 Notes App

A simple Notes application with React frontend and Express.js backend, ready for Docker and AWS deployment.

## Quick Start (Local Development with Docker Compose)

### Prerequisites
- [Docker](https://www.docker.com/products/docker-desktop) & Docker Compose installed
- Node.js 20+ (for local development without Docker)

### Setup

1. Clone and navigate to the project:
   ```bash
   cd EC2\ \(day-1\)
   ```

2. (Optional) Copy `.env.example` to `.env` and customize:
   ```bash
   cp .env.example .env
   ```

3. Start all services (frontend, backend, database):
   ```bash
   docker-compose up --build
   ```

4. Open in browser:
   - **Frontend**: http://localhost:3000
   - **Backend API**: http://localhost:8000/notes
   - **Database**: localhost:5432 (PostgreSQL)

### Useful Commands

Stop services:
```bash
docker-compose down
```

View logs:
```bash
docker-compose logs -f backend
docker-compose logs -f frontend
docker-compose logs -f db
```

Rebuild a specific service:
```bash
docker-compose up --build backend
```

Access database shell:
```bash
docker-compose exec db psql -U postgres -d notes_db
```

## Project Structure

```
backend/          Express.js server (port 8000)
frontend/         React + Vite app (port 3000)
docker-compose.yml    Multi-container orchestration
.github/workflows/    CI/CD (GitHub Actions)
```

## Scripts

### Backend
- `npm run dev` – Start with live reload (nodemon)
- `npm start` – Start production server
- `npm test` – Run tests (placeholder)

### Frontend
- `npm run dev` – Start Vite dev server (port 3000)
- `npm run build` – Build for production
- `npm run lint` – Lint code
- `npm run preview` – Preview production build

## Environment Variables

See `.env.example` for available variables:
- `DB_USER`, `DB_PASSWORD`, `DB_NAME` – PostgreSQL credentials
- `PORT` – Backend port (default 8000)
- `VITE_API_BASE` – Frontend API endpoint (default http://localhost:8000)

## Docker Images

### Build locally (without compose):
```bash
docker build -t my-backend:local ./backend
docker build -t my-frontend:local ./frontend
```

### Push to AWS ECR:
```bash
# Login
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com

# Tag & push
docker tag my-backend:local 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-backend:latest
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-backend:latest
```

## CI/CD

GitHub Actions workflow (`.github/workflows/ci-cd.yml`) automatically:
1. Lints & builds frontend on every push/PR
2. Verifies backend dependencies
3. Builds & pushes images to GHCR (or ECR with configuration)

To deploy to AWS:
- Configure GitHub secrets: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`
- Update workflow to push to Amazon ECR instead of GHCR

## Deployment Options

- **ECS/Fargate**: Pull images from ECR, define task definitions
- **App Runner**: Simplified container deployment
- **Elastic Beanstalk**: Full environment management
- **EKS**: Kubernetes-based orchestration
- **EC2**: Manual or with ASG + load balancer

## License

ISC
