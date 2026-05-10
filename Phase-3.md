# Phase 3: Docker Compose (সবচেয়ে গুরুত্বপূর্ণ ফেজ)

## Phase 3 শেষে যা যা করতে পারবি:

- [ ] PostgreSQL, Redis, MongoDB, Backend সব একসাথে `docker compose up` দিয়ে চালাতে পারবি
- [ ] Development environment with hot-reload সেটআপ করতে পারবি
- [ ] Production-ready docker-compose লিখতে পারবি
- [ ] Multi-container networking বুঝতে পারবি
- [ ] BullMQ worker container manage করতে পারবি

---

## Day 1: Docker Compose Basics

### Docker Compose কি?

Docker Compose হচ্ছে একটা **tool** যা multiple containers কে একসাথে manage করে একটি YAML file এর মাধ্যমে।

**Without Compose (painful):**
```bash
docker network create mynet
docker run -d --name postgres --network mynet -e POSTGRES_PASSWORD=secret -v pgdata:/var/lib/postgresql/data postgres:15
docker run -d --name redis --network mynet -v redisdata:/data redis:7
docker run -d --name api --network mynet -p 3000:3000 -e DATABASE_URL=postgresql://postgres:secret@postgres:5432/mydb myapp:latest
docker run -d --name worker --network mynet -e REDIS_URL=redis://redis:6379 myworker:latest
```

**With Compose (simple):**
```bash
docker compose up -d
```

### প্রথম docker-compose.yml

```yaml
# docker-compose.yml (version 3.8 is stable)
version: '3.8'

services:
  # Service 1: Backend API
  api:
    image: node:22
    container_name: myapp-api
    working_dir: /app
    command: npm run start:dev
    ports:
      - "3000:3000"
    volumes:
      - .:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
      - PORT=3000
    networks:
      - app-network

  # Service 2: PostgreSQL
  postgres:
    image: postgres:15
    container_name: myapp-postgres
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=secret
      - POSTGRES_DB=myapp_db
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - app-network

  # Service 3: Redis
  redis:
    image: redis:7-alpine
    container_name: myapp-redis
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    command: redis-server --appendonly yes
    networks:
      - app-network

# Networks
networks:
  app-network:
    driver: bridge

# Volumes
volumes:
  postgres_data:
  redis_data:
```

### Basic Commands (মুখস্থ করে ফেলবি)

```bash
# Start all services (detached mode)
docker compose up -d

# Start with building images first
docker compose up -d --build

# See logs
docker compose logs
docker compose logs -f  # follow mode
docker compose logs api # specific service

# Stop all services
docker compose down

# Stop and remove volumes (data যাবে)
docker compose down -v

# Restart a specific service
docker compose restart api

# Run one-time command
docker compose exec api npm run test

# List running services
docker compose ps

# Build images without starting
docker compose build

# Pull latest images
docker compose pull
```

### Service Name Resolution (ম্যাজিক)

```javascript
// Node.js app থেকে connect করার সময় service name use করবি
const dbConfig = {
  host: 'postgres',  // service name from docker-compose.yml
  port: 5432,
  user: 'postgres',
  password: 'secret',
  database: 'myapp_db'
};

const redisConfig = {
  host: 'redis',  // service name
  port: 6379
};
```

---

## Day 2: Development Environment with Hot Reload

### Complete Development docker-compose.yml for NestJS

```yaml
version: '3.8'

services:
  # ============================================
  # NestJS API (with hot reload)
  # ============================================
  api:
    build:
      context: .
      target: development  # Dockerfile এ development stage use করবি
      dockerfile: Dockerfile
    container_name: nestjs-api-dev
    ports:
      - "3000:3000"
      - "9229:9229"  # Debug port
    volumes:
      # Mount source code for hot reload
      - .:/usr/src/app
      # Keep node_modules from container (don't override)
      - /usr/src/app/node_modules
    environment:
      - NODE_ENV=development
      - PORT=3000
      - DATABASE_URL=postgresql://postgres:secret@postgres:5432/nestjs_db?schema=public
      - REDIS_URL=redis://redis:6379
      - REDIS_HOST=redis
      - REDIS_PORT=6379
    depends_on:
      - postgres
      - redis
      - mongo
    networks:
      - dev-network
    command: npm run start:dev

  # ============================================
  # BullMQ Worker (separate process)
  # ============================================
  worker:
    build:
      context: .
      target: development
    container_name: nestjs-worker-dev
    volumes:
      - .:/usr/src/app
      - /usr/src/app/node_modules
    environment:
      - NODE_ENV=development
      - REDIS_URL=redis://redis:6379
      - REDIS_HOST=redis
      - REDIS_PORT=6379
    depends_on:
      - redis
    networks:
      - dev-network
    command: npm run start:worker  # separate worker entrypoint

  # ============================================
  # PostgreSQL Database
  # ============================================
  postgres:
    image: postgres:15-alpine
    container_name: nestjs-postgres-dev
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=secret
      - POSTGRES_DB=nestjs_db
    volumes:
      - postgres_data_dev:/var/lib/postgresql/data
      # Optional: seed scripts
      - ./docker/postgres/init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - dev-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ============================================
  # pgAdmin (optional - database GUI)
  # ============================================
  pgadmin:
    image: dpage/pgadmin4:latest
    container_name: nestjs-pgadmin
    ports:
      - "5050:80"
    environment:
      - PGADMIN_DEFAULT_EMAIL=admin@example.com
      - PGADMIN_DEFAULT_PASSWORD=admin
    depends_on:
      - postgres
    networks:
      - dev-network

  # ============================================
  # Redis Cache & Queue
  # ============================================
  redis:
    image: redis:7-alpine
    container_name: nestjs-redis-dev
    ports:
      - "6379:6379"
    volumes:
      - redis_data_dev:/data
    command: redis-server --appendonly yes
    networks:
      - dev-network
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ============================================
  # Redis Commander (Redis GUI)
  # ============================================
  redis-commander:
    image: rediscommander/redis-commander:latest
    container_name: nestjs-redis-commander
    ports:
      - "8081:8081"
    environment:
      - REDIS_HOSTS=local:redis:6379
    depends_on:
      - redis
    networks:
      - dev-network

  # ============================================
  # MongoDB (optional - if needed)
  # ============================================
  mongo:
    image: mongo:7
    container_name: nestjs-mongo-dev
    ports:
      - "27017:27017"
    environment:
      - MONGO_INITDB_ROOT_USERNAME=root
      - MONGO_INITDB_ROOT_PASSWORD=secret
      - MONGO_INITDB_DATABASE=nestjs_mongo
    volumes:
      - mongo_data_dev:/data/db
    networks:
      - dev-network

  # ============================================
  # Mongo Express (MongoDB GUI)
  # ============================================
  mongo-express:
    image: mongo-express:latest
    container_name: nestjs-mongo-express
    ports:
      - "8082:8081"
    environment:
      - ME_CONFIG_MONGODB_ADMINUSERNAME=root
      - ME_CONFIG_MONGODB_ADMINPASSWORD=secret
      - ME_CONFIG_MONGODB_URL=mongodb://root:secret@mongo:27017/
    depends_on:
      - mongo
    networks:
      - dev-network

networks:
  dev-network:
    driver: bridge

volumes:
  postgres_data_dev:
  redis_data_dev:
  mongo_data_dev:
```

### Corresponding package.json scripts:

```json
{
  "scripts": {
    "start:dev": "nest start --watch",
    "start:worker": "node dist/worker.js",
    "docker:dev": "docker compose -f docker-compose.dev.yml up",
    "docker:dev:build": "docker compose -f docker-compose.dev.yml up --build",
    "docker:down": "docker compose -f docker-compose.dev.yml down",
    "docker:clean": "docker compose -f docker-compose.dev.yml down -v"
  }
}
```

### NestJS Config Module Setup:

```typescript
// config/configuration.ts
export default () => ({
  port: parseInt(process.env.PORT, 10) || 3000,
  database: {
    url: process.env.DATABASE_URL,
    host: process.env.DB_HOST || 'postgres',
    port: parseInt(process.env.DB_PORT, 10) || 5432,
  },
  redis: {
    host: process.env.REDIS_HOST || 'redis',
    port: parseInt(process.env.REDIS_PORT, 10) || 6379,
    url: process.env.REDIS_URL,
  },
  mongo: {
    uri: process.env.MONGO_URI || 'mongodb://root:secret@mongo:27017',
  },
});
```

---

## Day 3: Environment Files (.env with Docker Compose)

### Multiple Environment Strategy

```bash
# .env.dev (development)
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://postgres:secret@postgres:5432/nestjs_dev
REDIS_URL=redis://redis:6379
REDIS_HOST=redis
REDIS_PORT=6379
MONGO_URI=mongodb://root:secret@mongo:27017/nestjs_dev?authSource=admin

# .env.prod (production)
NODE_ENV=production
PORT=3000
DATABASE_URL=postgresql://postgres:${DB_PASSWORD}@postgres:5432/nestjs_prod
REDIS_URL=redis://:${REDIS_PASSWORD}@redis:6379
REDIS_HOST=redis
REDIS_PORT=6379
MONGO_URI=mongodb://root:${MONGO_PASSWORD}@mongo:27017/nestjs_prod?authSource=admin

# .env.staging
NODE_ENV=staging
PORT=3001
DATABASE_URL=postgresql://postgres:secret@postgres:5432/nestjs_staging
```

### Docker Compose with env_file

```yaml
version: '3.8'

services:
  api:
    build: .
    env_file:
      - .env.${NODE_ENV:-dev}  # Dynamic file selection
    ports:
      - "${PORT:-3000}:3000"
    environment:
      - NODE_ENV=${NODE_ENV:-development}
      - DATABASE_URL=${DATABASE_URL}  # Override from env_file
    depends_on:
      - postgres
      - redis

  postgres:
    image: postgres:15-alpine
    env_file:
      - .env.${NODE_ENV:-dev}
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    env_file:
      - .env.${NODE_ENV:-dev}
    volumes:
      - redis_data:/data
```

### Run with different environments:

```bash
# Development
NODE_ENV=dev docker compose up

# Staging
NODE_ENV=staging docker compose -f docker-compose.staging.yml up

# Production
NODE_ENV=prod docker compose -f docker-compose.prod.yml up
```

---

## Day 4: Production Docker Compose

### Production-Ready docker-compose.prod.yml

```yaml
version: '3.8'

services:
  # ============================================
  # Nginx (Reverse Proxy + Load Balancer)
  # ============================================
  nginx:
    image: nginx:alpine
    container_name: app-nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
    depends_on:
      - api
      - nextjs
    networks:
      - prod-network
    restart: unless-stopped

  # ============================================
  # NestJS API (Production)
  # ============================================
  api:
    build:
      context: .
      target: production
      dockerfile: Dockerfile
    container_name: app-api-prod
    expose:
      - "3000"  # Only internal, not exposed to host
    environment:
      - NODE_ENV=production
      - PORT=3000
      - DATABASE_URL=${DATABASE_URL}
      - REDIS_URL=${REDIS_URL}
      - JWT_SECRET=${JWT_SECRET}
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - prod-network
    restart: unless-stopped
    deploy:
      replicas: 2  # Scale to 2 containers
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M

  # ============================================
  # BullMQ Worker (Production)
  # ============================================
  worker:
    build:
      context: .
      target: production
      dockerfile: Dockerfile
    container_name: app-worker-prod
    environment:
      - NODE_ENV=production
      - REDIS_URL=${REDIS_URL}
    command: node dist/worker.js
    depends_on:
      redis:
        condition: service_healthy
    networks:
      - prod-network
    restart: unless-stopped
    deploy:
      replicas: 2
      resources:
        limits:
          memory: 512M

  # ============================================
  # Next.js Frontend (Production)
  # ============================================
  nextjs:
    build:
      context: ./frontend
      target: production
      dockerfile: Dockerfile
    container_name: app-nextjs-prod
    expose:
      - "3000"
    environment:
      - NODE_ENV=production
      - NEXT_PUBLIC_API_URL=https://api.example.com
    networks:
      - prod-network
    restart: unless-stopped

  # ============================================
  # PostgreSQL (Production)
  # ============================================
  postgres:
    image: postgres:15-alpine
    container_name: app-postgres-prod
    environment:
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_DB=${POSTGRES_DB}
    volumes:
      - postgres_data_prod:/var/lib/postgresql/data
      - ./backups:/backups
    networks:
      - prod-network
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER}"]
      interval: 30s
      timeout: 10s
      retries: 5

  # ============================================
  # Redis (Production)
  # ============================================
  redis:
    image: redis:7-alpine
    container_name: app-redis-prod
    command: redis-server --appendonly yes --requirepass ${REDIS_PASSWORD}
    volumes:
      - redis_data_prod:/data
    networks:
      - prod-network
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "redis-cli", "--pass", "${REDIS_PASSWORD}", "ping"]
      interval: 30s
      timeout: 10s
      retries: 5

  # ============================================
  # MongoDB (Production)
  # ============================================
  mongo:
    image: mongo:7
    container_name: app-mongo-prod
    environment:
      - MONGO_INITDB_ROOT_USERNAME=${MONGO_USER}
      - MONGO_INITDB_ROOT_PASSWORD=${MONGO_PASSWORD}
    volumes:
      - mongo_data_prod:/data/db
    networks:
      - prod-network
    restart: unless-stopped

networks:
  prod-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16

volumes:
  postgres_data_prod:
    driver: local
    driver_opts:
      type: none
      device: /mnt/docker-volumes/postgres
      o: bind
  redis_data_prod:
  mongo_data_prod:
```

### nginx.conf for Reverse Proxy

```nginx
events {
    worker_connections 1024;
}

http {
    upstream api_servers {
        least_conn;
        server api:3000 max_fails=3 fail_timeout=30s;
        server api:3000 max_fails=3 fail_timeout=30s;  # Second replica
    }

    upstream nextjs_servers {
        least_conn;
        server nextjs:3000;
    }

    server {
        listen 80;
        server_name example.com;
        return 301 https://$server_name$request_uri;
    }

    server {
        listen 443 ssl http2;
        server_name example.com;

        ssl_certificate /etc/nginx/ssl/cert.pem;
        ssl_certificate_key /etc/nginx/ssl/key.pem;

        location /api {
            proxy_pass http://api_servers;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_cache_bypass $http_upgrade;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        location / {
            proxy_pass http://nextjs_servers;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_cache_bypass $http_upgrade;
        }
    }
}
```

### Production Commands:

```bash
# Start production
docker compose -f docker-compose.prod.yml up -d

# Scale API instances
docker compose -f docker-compose.prod.yml up -d --scale api=3

# View logs
docker compose -f docker-compose.prod.yml logs -f api

# Graceful restart
docker compose -f docker-compose.prod.yml restart api

# Update with zero downtime
docker compose -f docker-compose.prod.yml build api
docker compose -f docker-compose.prod.yml up -d --no-deps --scale api=4 api
docker compose -f docker-compose.prod.yml rm -f -s api
docker compose -f docker-compose.prod.yml up -d --no-deps --scale api=3 api

# Backup database
docker compose -f docker-compose.prod.yml exec postgres pg_dump -U postgres mydb > backup.sql
```

---

## Day 5: Advanced Docker Compose Patterns

### 1. Dependencies & Health Checks

```yaml
version: '3.8'

services:
  api:
    build: .
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
      mongo:
        condition: service_started  # Not waiting for healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  postgres:
    image: postgres:15
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
```

### 2. Profiles (Selective Service Start)

```yaml
version: '3.8'

services:
  api:
    build: .
    profiles: ["backend", "full"]

  postgres:
    image: postgres:15
    profiles: ["backend", "full", "database"]

  redis:
    image: redis:7
    profiles: ["backend", "full"]

  pgadmin:
    image: dpage/pgadmin4
    profiles: ["tools", "full"]

  redis-commander:
    image: rediscommander/redis-commander
    profiles: ["tools", "full"]

  # Start only what you need
```

```bash
# Start only backend services
docker compose --profile backend up

# Start backend + tools
docker compose --profile backend --profile tools up

# Start everything
docker compose --profile full up
```

### 3. Extends (Reuse Configurations)

```yaml
# docker-compose.base.yml
version: '3.8'

services:
  base-api:
    build: .
    networks:
      - app-network
    restart: unless-stopped

# docker-compose.dev.yml
version: '3.8'

services:
  api:
    extends:
      file: docker-compose.base.yml
      service: base-api
    environment:
      - NODE_ENV=development
    volumes:
      - .:/app
    command: npm run start:dev

# docker-compose.prod.yml
version: '3.8'

services:
  api:
    extends:
      file: docker-compose.base.yml
      service: base-api
    environment:
      - NODE_ENV=production
    command: node dist/main.js
```

### 4. External Networks (Connect Multiple Compose Files)

```yaml
# docker-compose.infrastructure.yml
version: '3.8'

services:
  postgres:
    image: postgres:15
    networks:
      - infrastructure

  redis:
    image: redis:7
    networks:
      - infrastructure

networks:
  infrastructure:
    external: true
    name: shared-network

# docker-compose.app.yml
version: '3.8'

services:
  api:
    build: .
    networks:
      - infrastructure

networks:
  infrastructure:
    external: true
    name: shared-network
```

```bash
# Create shared network first
docker network create shared-network

# Start infrastructure
docker compose -f docker-compose.infrastructure.yml up -d

# Start application
docker compose -f docker-compose.app.yml up -d
```

---

## Day 6: BullMQ + Redis Setup Complete

### Worker Setup in NestJS

```typescript
// worker.ts (separate entrypoint)
import { NestFactory } from '@nestjs/core';
import { WorkerModule } from './worker.module';

async function bootstrap() {
  const app = await NestFactory.createApplicationContext(WorkerModule);
  console.log('BullMQ Worker started');
}

bootstrap();
```

```typescript
// worker.module.ts
import { Module } from '@nestjs/common';
import { BullModule } from '@nestjs/bull';
import { EmailProcessor } from './email.processor';

@Module({
  imports: [
    BullModule.forRoot({
      redis: {
        host: process.env.REDIS_HOST || 'redis',
        port: parseInt(process.env.REDIS_PORT) || 6379,
      },
    }),
    BullModule.registerQueue({
      name: 'email',
    }),
  ],
  providers: [EmailProcessor],
})
export class WorkerModule {}
```

```yaml
# docker-compose.yml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      - REDIS_HOST=redis
    depends_on:
      - redis
    command: npm run start:dev

  worker:
    build: .
    environment:
      - REDIS_HOST=redis
    depends_on:
      - redis
    command: npm run start:worker
    # Worker doesn't need port mapping

  worker2:
    build: .
    environment:
      - REDIS_HOST=redis
    depends_on:
      - redis
    command: npm run start:worker
    # Multiple workers for parallel processing

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
```

### Monitor BullMQ Queues:

```yaml
# Add Bull Board for monitoring
services:
  bull-board:
    image: felixmosh/bull-board:latest
    ports:
      - "8080:8080"
    environment:
      - REDIS_HOST=redis
      - REDIS_PORT=6379
    depends_on:
      - redis
```

---

## Day 7: Practice & Troubleshooting

### Complete Practice Project Structure

```
project/
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   ├── src/
│   │   └── main.ts
│   └── .env
├── frontend/
│   ├── Dockerfile
│   ├── package.json
│   └── src/
├── docker-compose.yml
├── docker-compose.prod.yml
├── .env.dev
├── .env.prod
└── nginx/
    └── nginx.conf
```

### Practice Exercises:

#### Exercise 1: Basic Setup
PostgreSQL + Redis + API service containerize করো।

<details>
<summary>Solution</summary>

```yaml
version: '3.8'
services:
  api:
    build: ./backend
    ports:
      - "3000:3000"
    environment:
      DB_HOST: postgres
      REDIS_HOST: redis
    depends_on:
      - postgres
      - redis

  postgres:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: secret
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    volumes:
      - redisdata:/data

volumes:
  pgdata:
  redisdata:
```
</details>

#### Exercise 2: Hot Reload
Source code change হলে auto restart হবে।

<details>
<summary>Solution</summary>

```yaml
services:
  api:
    build: ./backend
    volumes:
      - ./backend:/app  # Mount source code
      - /app/node_modules  # Don't override node_modules
    command: npm run start:dev
```
</details>

### Common Errors & Solutions

| Error | Solution |
|-------|----------|
| `port is already allocated` | Stop other container or change port: `- "3001:3000"` |
| `connection refused` | Check `depends_on` + add `healthcheck` |
| `volume is in use` | `docker compose down -v` |
| `no such service` | Check service name spelling |
| `Can't find module` | Build first: `docker compose build` |
| `address already in use` | Kill process on host: `lsof -i :5432` |

### Debugging Commands:

```bash
# 1. Check service logs
docker compose logs -f api

# 2. Check which ports are used
docker compose ps

# 3. Execute commands in container
docker compose exec api sh
docker compose exec api npm run test

# 4. Check network connectivity
docker compose exec api ping postgres
docker compose exec api nslookup redis

# 5. View resource usage
docker compose top
docker stats

# 6. Validate compose file
docker compose config

# 7. Run one service only
docker compose up -d postgres redis

# 8. Rebuild specific service
docker compose build --no-cache api
docker compose up -d --force-recreate api
```

---

## Phase 3 Completion Checklist

### Day 1-2 Basics:
- [ ] `docker-compose.yml` syntax জানা
- [ ] Multiple services define করা
- [ ] Port mapping (`ports:`)
- [ ] Volume mounting (`volumes:`)
- [ ] Environment variables (`environment:`)
- [ ] Service dependencies (`depends_on:`)
- [ ] `docker compose up/down/logs/exec` commands জানা

### Day 3-4 Advanced:
- [ ] `env_file` use করা
- [ ] Multiple docker-compose files (dev, prod, staging)
- [ ] Healthcheck configuration
- [ ] Production patterns (restart, deploy, resources)
- [ ] Nginx reverse proxy
- [ ] Scaling (`--scale` flag)

### Day 5-6 Stack Specific:
- [ ] PostgreSQL + Redis + MongoDB compose setup
- [ ] BullMQ worker separate container
- [ ] Hot reload development environment
- [ ] Next.js + Backend together
- [ ] GUI tools (pgAdmin, Redis Commander, Mongo Express)

### Day 7 Practice:
- [ ] Complete stack start করতে পারা (`docker compose up`)
- [ ] Debug করতে পারা (logs, exec, ps)
- [ ] Multiple environments manage করা
- [ ] Volume data persist করতে পারা

---

## Real-World Test (Check করবি নিজেকে)

এই প্রশ্নগুলোর উত্তর দিতে পারলে Phase 3 complete:

1. Service নাম `postgres` কিভাবে API container এ `localhost` এর代替 use করবি?
2. `depends_on` vs `healthcheck` difference কি?
3. Development এ code change হলে container automatic restart হবে কীভাবে?
4. Multiple docker-compose files কেন use করি (dev vs prod)?
5. `docker compose up -d` vs `docker compose run` difference?
6. Scaling a service means কী? (`--scale api=3`)
7. `docker compose down -v` use করবি কখন?
8. Two different compose projects কিভাবে communicate করবে?

**সব উত্তর দিতে পারলে Full Docker Knowledge Complete!** 🎉

---

## Bonus: Quick Reference Commands

```bash
# Development workflow
docker compose up -d
docker compose logs -f
docker compose exec api bash
docker compose restart api
docker compose down

# Production workflow
docker compose -f docker-compose.prod.yml up -d
docker compose -f docker-compose.prod.yml pull
docker compose -f docker-compose.prod.yml up -d --no-deps api
docker compose -f docker-compose.prod.yml down

# Cleanup
docker compose down -v  # Remove everything including volumes
docker system prune -a  # Clean all unused images, containers
docker volume prune     # Remove unused volumes

# Debug
docker compose config   # Validate and see resolved config
docker compose events   # Stream container events
docker compose top      # Running processes inside
```

---
