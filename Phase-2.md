# Phase 2: Dockerfile (বিস্তারিত গাইড)

## Phase 2 শেষে যা যা করতে পারবি:

- [ ] যেকোনো Node.js/NestJS app এর জন্য Dockerfile লিখতে পারবি
- [ ] Production-grade optimized image বানাতে পারবি
- [ ] Multi-stage build use করতে পারবি
- [ ] Docker ignore correctly use করতে পারবি

---

## Day 1: Dockerfile Basics & First Dockerfile

### Dockerfile কি?

Dockerfile হচ্ছে একটা **recipe/book** যাতে লেখা থাকে কিভাবে image বানাতে হবে।

**Analogy:**
```
Recipe Card (Dockerfile)     →     Cook (docker build)     →     Dish (Image)
Ingredients + Instructions         Follow recipe                Ready to serve
```

### Dockerfile Instructions (মাস্ট নলেজ)

| Instruction | Purpose | Example |
|-------------|---------|---------|
| `FROM` | Base image choose করে | `FROM node:22` |
| `WORKDIR` | Working directory set করে | `WORKDIR /app` |
| `COPY` | Files copy করে host থেকে container এ | `COPY package*.json ./` |
| `RUN` | Build time এ command run করে | `RUN npm install` |
| `EXPOSE` | কোন port এ app চলবে (documentation) | `EXPOSE 3000` |
| `CMD` | Container start হলে কি run হবে | `CMD ["node", "app.js"]` |
| `ENV` | Environment variable set করে | `ENV NODE_ENV=production` |

### First Dockerfile (Simple Node.js App)

```dockerfile
# Stage 1: Base image
FROM node:22

# Stage 2: Set working directory
WORKDIR /app

# Stage 3: Copy package files
COPY package*.json ./

# Stage 4: Install dependencies
RUN npm install

# Stage 5: Copy source code
COPY . .

# Stage 6: Document port
EXPOSE 3000

# Stage 7: Run command
CMD ["npm", "start"]
```

### Build & Run করা

```bash
# 1. Image build করা (dot মানে текущий directory)
docker build -t myapp:1.0 .

# 2. Build output দেখা
[+] Building 15.2s (10/10) FINISHED
 => [internal] load build definition from Dockerfile
 => [internal] load .dockerignore
 => [internal] load metadata for docker.io/library/node:22
 => [1/5] FROM docker.io/library/node:22
 => [2/5] WORKDIR /app
 => [3/5] COPY package*.json ./
 => [4/5] RUN npm install
 => [5/5] COPY . .
 => exporting to image
 => => naming to docker.io/library/myapp:1.0

# 3. Image list check
docker images | grep myapp

# 4. Container run
docker run -p 3000:3000 myapp:1.0

# 5. Background এ run
docker run -d -p 3000:3000 --name myapp-container myapp:1.0
```

### Common Dockerfile Mistakes (তোকে দেখতেই হবে)

```dockerfile
# ❌ ভুল
FROM node:22
COPY . .
RUN npm install  # node_modules host থেকে copy হবে, cache hit কমে যাবে
CMD npm start

# ✅ ঠিক (Layer caching optimize করা)
FROM node:22
WORKDIR /app
COPY package*.json ./
RUN npm install     # package.json change না হলে layer cache hit করবে
COPY . .
CMD ["npm", "start"]
```

---

## Day 2: .dockerignore (অনেকেই skip করে, কিন্তু অতি গুরুত্বপূর্ণ)

### কেন .dockerignore লাগে?

`.gitignore` যেমন git এর জন্য, `.dockerignore` তেমন docker build এর জন্য।

```bash
# .dockerignore file create করো
```

```dockerignore
# Dependencies
node_modules/
npm-debug.log

# Development files
.git/
.env
.env.local
.vscode/
.idea/

# Build outputs
dist/
build/
.next/
out/

# Logs
logs/
*.log

# OS files
.DS_Store
Thumbs.db

# Test files
coverage/
.nyc_output/
test/

# Docker files (recursive)
Dockerfile
.dockerignore
```

### Benefits:

1. **Build context ছোট হয়** → build speed বাড়ে
2. **Security** → credentials (`.env`) image এ যায় না
3. **No cache issues** → unnecessary files layer cache নষ্ট করে না

### Best Practice:

```dockerfile
# সবসময় .dockerignore use করবি
# Build context check করার command:
docker build --no-cache -t test . 2>&1 | grep "COPY"

# Build context দেখার জন্য:
docker build -t test --no-cache --progress=plain . 2>&1 | head -20
```

---

## Day 3: Node.js Production Grade Dockerfile

### Development vs Production Dockerfile

| Aspect | Development | Production |
|--------|-------------|-------------|
| Base image | `node:22` | `node:22-alpine` |
| Dependencies | সব dependencies | শুধু production |
| Source code | bind mount (hot reload) | COPY inside image |
| Command | `npm run start:dev` | `node dist/main.js` |
| Size | ~1GB | ~200MB |

### Production Dockerfile (NestJS/Express এর জন্য)

```dockerfile
# Stage 1: Build stage
FROM node:22-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./
COPY prisma ./prisma/  # যদি Prisma use করিস

# Install dependencies (dev dependencies সহ)
RUN npm ci

# Copy source code
COPY . .

# Build TypeScript code
RUN npm run build

# Generate Prisma client (if using Prisma)
RUN npx prisma generate

# Stage 2: Production stage
FROM node:22-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install production dependencies only
RUN npm ci --only=production && npm cache clean --force

# Copy built application from builder stage
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules/.prisma ./node_modules/.prisma  # if Prisma

# Create non-root user (security)
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

USER nodejs

EXPOSE 3000

CMD ["node", "dist/main.js"]
```

### Optimized Production Dockerfile Explanation:

```dockerfile
# 1. Alpine Linux use করি (size ছোট)
FROM node:22-alpine  # ~170MB vs node:22 ~1GB

# 2. Multi-stage build (build tools production image এ যায় না)
FROM node:22-alpine AS builder  # build stage
FROM node:22-alpine              # production stage

# 3. Copy from builder (elegant way)
COPY --from=builder /app/dist ./dist

# 4. Non-root user (security best practice)
RUN addgroup -g 1001 -S nodejs && adduser -S nodejs -u 1001
USER nodejs

# 5. Production only dependencies
RUN npm ci --only=production
```

### Comparing Image Sizes:

```bash
# Without optimization
docker build -t myapp:fat -f Dockerfile.fat .
# Size: 1.2GB

# With optimization
docker build -t myapp:lean -f Dockerfile.lean .
# Size: 180MB

# Check size
docker images | grep myapp
```

---

## Day 4: Layer Caching & Optimization

### Docker Layer System

প্রতি instruction একটা layer তৈরি করে। Layer cache হয়।

```dockerfile
FROM node:22           # Layer 1 (changes rarely)
WORKDIR /app           # Layer 2 (never changes)
COPY package*.json ./  # Layer 3 (changes when package.json changes)
RUN npm install        # Layer 4 (re-runs if Layer 3 changes)
COPY . .              # Layer 5 (changes frequently)
CMD ["npm", "start"]   # Layer 6 (never changes)
```

### Cache Optimization Techniques

```dockerfile
# ❌ Bad (cache always invalidated)
FROM node:22
WORKDIR /app
COPY . .
RUN npm install
RUN npm run build
CMD ["npm", "start"]

# ✅ Good (cache dependencies separately)
FROM node:22
WORKDIR /app

# Copy only package files first
COPY package*.json ./
COPY yarn.lock ./  # if using yarn

# Install dependencies (cached until package.json changes)
RUN npm ci

# Copy source code (cache invalidate করলে শুধু এটা rebuild হবে)
COPY . .

# Build (cache invalidate করলে শুধু এটা rebuild হবে)
RUN npm run build

CMD ["npm", "start"]
```

### Layer Caching Check করা:

```bash
# Build first time
docker build -t myapp:latest --progress=plain .

# দেখবি সব layer build হচ্ছে

# আবার build করবি (without any changes)
docker build -t myapp:latest --progress=plain .

# দেখবি "CACHED" লেখা আসবে layers এ

# Change করবি package.json এর version number
# Then build again
docker build -t myapp:latest --progress=plain .

# দেখবি FROM layer পর্যন্ত cached, তারপর থেকে rebuild
```

### Cache Busting (যখন force rebuild লাগে)

```bash
# No cache build
docker build --no-cache -t myapp .

# Specific arg change করে cache bust
docker build --build-arg BUILD_DATE=$(date -u +'%Y-%m-%dT%H:%M:%SZ') -t myapp .
```

---

## Day 5: Environment Variables in Dockerfile

### ENV vs ARG (বুঝতেই হবে)

| | ARG | ENV |
|---|-----|-----|
| Build time available | ✅ হ্যাঁ | ✅ হ্যাঁ |
| Run time available | ❌ না | ✅ হ্যাঁ |
| Override করতে পারবি | `--build-arg` দিয়ে | `-e` দিয়ে |

```dockerfile
# Dockerfile
ARG NODE_VERSION=22
FROM node:${NODE_VERSION}

ARG APP_ENV=development
ENV NODE_ENV=${APP_ENV}

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

# Build time argument
ARG BUILD_DATE
ENV BUILD_DATE=${BUILD_DATE}

EXPOSE 3000

CMD ["node", "app.js"]
```

### Build & Run with different envs:

```bash
# Build with custom ARG
docker build \
  --build-arg NODE_VERSION=20 \
  --build-arg APP_ENV=production \
  --build-arg BUILD_DATE=$(date) \
  -t myapp:prod .

# Run with ENV override
docker run -e NODE_ENV=development -p 3000:3000 myapp:prod
```

### NestJS Environment Setup:

```dockerfile
# Dockerfile
FROM node:22-alpine AS development

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "run", "start:dev"]

# Production stage
FROM node:22-alpine AS production

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY --from=development /app/dist ./dist

# Multiple env vars
ENV NODE_ENV=production
ENV PORT=3000

EXPOSE ${PORT}

CMD ["node", "dist/main.js"]
```

```bash
# Development
docker build --target development -t myapp:dev .
docker run -p 3000:3000 -v $(pwd):/app myapp:dev

# Production
docker build --target production -t myapp:prod .
docker run -e DATABASE_URL=postgresql://... -p 3000:3000 myapp:prod
```

---

## Day 6: NestJS + Prisma Production Dockerfile

### Complete Production-Ready Dockerfile for NestJS

```dockerfile
# ====================================
# Stage 1: Development
# ====================================
FROM node:22-alpine AS development

WORKDIR /usr/src/app

# Install dependencies
COPY package*.json ./
COPY prisma ./prisma/

RUN npm ci

# Copy source
COPY . .

# Generate Prisma client
RUN npx prisma generate

EXPOSE 3000

CMD ["npm", "run", "start:dev"]

# ====================================
# Stage 2: Build
# ====================================
FROM node:22-alpine AS build

WORKDIR /usr/src/app

COPY package*.json ./
COPY prisma ./prisma/

RUN npm ci

COPY . .

RUN npx prisma generate
RUN npm run build

# ====================================
# Stage 3: Production
# ====================================
FROM node:22-alpine AS production

WORKDIR /usr/src/app

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

# Copy package files
COPY package*.json ./

# Install production dependencies only
RUN npm ci --only=production && npm cache clean --force

# Copy built application
COPY --from=build /usr/src/app/dist ./dist
COPY --from=build /usr/src/app/node_modules/.prisma ./node_modules/.prisma
COPY --from=build /usr/src/app/prisma ./prisma

# Change ownership
RUN chown -R nodejs:nodejs /usr/src/app

USER nodejs

EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node -e "require('http').get('http://localhost:3000/health', (r) => {r.statusCode === 200 ? process.exit(0) : process.exit(1)})"

CMD ["node", "dist/main.js"]
```

### docker-compose for development (tomorrow's topic teaser)

```yaml
# docker-compose.dev.yml
version: '3.8'
services:
  api:
    build:
      context: .
      target: development
    ports:
      - "3000:3000"
    volumes:
      - .:/usr/src/app
      - /usr/src/app/node_modules
    environment:
      - DATABASE_URL=postgresql://postgres:secret@postgres:5432/mydb
    depends_on:
      - postgres
      - redis

  postgres:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: mydb
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7
    volumes:
      - redisdata:/data

volumes:
  pgdata:
  redisdata:
```

---

## Day 7: Practice & Common Debugging

### Practice Exercises

#### Exercise 1: Simple Express App
```javascript
// app.js
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.json({ message: 'Docker is awesome!' });
});

app.listen(3000);
```

**Task:** Dockerfile লিখে image build করে run কর।

<details>
<summary>Solution</summary>

```dockerfile
FROM node:22
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "app.js"]
```
</details>

#### Exercise 2: Production Optimization
নিচের Dockerfile টা optimize কর:

```dockerfile
FROM node:22
COPY . .
RUN npm install
RUN npm run build
CMD ["npm", "start"]
```

<details>
<summary>Solution</summary>

```dockerfile
FROM node:22-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY --from=builder /app/dist ./dist
EXPOSE 3000
CMD ["node", "dist/main.js"]
```
</details>

### Common Errors & Solutions

| Error | Cause | Solution |
|-------|-------|----------|
| `COPY failed: file not found` | পথ ভুল | `WORKDIR` check করো |
| `npm ERR! code ENOENT` | package.json নেই | COPY order check করো |
| `Cannot find module` | dist folder নেই | Build stage check করো |
| `Permission denied` | root user | Non-root user create করো |
| `Connection refused` | env variable set নেই | `-e` flag use করো |

### Debugging Commands

```bash
# 1. Layer wise build দেখবি
docker build --progress=plain --no-cache -t debug .

# 2. Intermediate container explore
docker run -it --entrypoint sh myapp:intermediate

# 3. Image layer inspect
docker history myapp:latest

# 4. Running container এ ঢুকে দেখা
docker exec -it container_name sh

# 5. Build context দেখবি
docker build --no-cache -t test . 2>&1 | grep -A 5 "COPY"

# 6. Image size analysis
docker run --rm -it wagoodman/dive myapp:latest
```

---

## Phase 2 Completion Checklist

### Dockerfile Basics:
- [ ] FROM instruction use করতে পারা
- [ ] WORKDIR সেট করা
- [ ] COPY ব্যবহার (একাধিক files)
- [ ] RUN instruction (npm install, build)
- [ ] CMD vs ENTRYPOINT difference বুঝা
- [ ] EXPOSE use করা

### Optimization:
- [ ] .dockerignore file তৈরি করা
- [ ] Layer caching বুঝা
- [ ] Alpine base image use করা
- [ ] Multi-stage build করা
- [ ] Production vs development separation

### Best Practices:
- [ ] Non-root user create করা
- [ ] HEALTHCHECK add করা
- [ ] npm ci use করা (npm install না)
- [ ] `--only=production` use করা

### Testing:
- [ ] `docker build` command use করা
- [ ] `docker run` with port mapping
- [ ] Environment variable override করা
- [ ] Container log check করা (`docker logs`)

---

## Real-World Test (Check করবি নিজেকে)

এই প্রশ্নগুলোর উত্তর দিতে পারলে Phase 2 ready:

1. "Cache layer" মানে কি? কেন package.json আলাদা করে COPY করি?
2. Alpine use করার advantage কি?
3. `COPY --from=builder` কেন use করি?
4. .dockerignore এ কী কী রাখবি?
5. Dockerfile এ ARG vs ENV difference কি?
6. Prisma client generation কোথায় করবি (build না production stage)?
7. Non-root user create না করলে কী problem হতে পারে?
8. `npm ci` vs `npm install` difference কি?

**সব উত্তর দিতে পারলে Phase 3 (Docker Compose) তে যাওয়ার জন্য ready তুই!** 🚀

---

## Next: Phase 3 Preview

Phase 3 তে শিখবি:
- Docker Compose (সবচেয়ে important for তোর stack)
- PostgreSQL, Redis, MongoDB একসাথে
- BullMQ worker setup
- Hot reload development environment
- Production compose setup

**কোনো doubt থাকলে জিগ্গেস করবি।**