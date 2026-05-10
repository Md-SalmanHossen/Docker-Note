# Phase 1: Docker Fundamentals (বিস্তারিত গাইড)

## প্রতিদিন যা শিখবে (Day-by-Day Breakdown)

---

## Day 1: Docker Basics & Installation

### Docker কি?

Docker হচ্ছে একটা **containerization platform** যা app কে তার সব dependency সহ একটা isolated environment এ চালায়।

**Real-life analogy:** 
Docker = একটা shipping container। এর ভিতরে app + সব প্রয়োজনীয় জিনিস (Node.js, library, etc.) রাখা হয়। এই container যে কোনো জাহাজে (Windows/Mac/Linux server) বসালেই কাজ করবে।

### Container vs Image (সবচেয়ে গুরুত্বপূর্ণ concept)

```
Image (Blueprint)          Container (Running Instance)
-----------------          -------------------------
Class                      Object
Recipe                     Cooked Food
Dockerfile build হলে       docker run করলে তৈরি হয়
Read-only                  Read-write
```

**Hands-on example:**

```bash
# Image download করা
docker pull node:22

# Image list দেখা
docker images

# Container তৈরি ও run করা
docker run node:22

# Container list (running)
docker ps

# Container list (all + stopped)
docker ps -a
```

### কেন Docker use করব?

তোর stack এর জন্য:

1. **Environment consistency:** "আমার laptop এ কাজ করে, server এ করে না" — এই problem solves
2. **Multiple services:** PostgreSQL, Redis, MongoDB সব একসাথে manage করা
3. **Team onboarding:** নতুন teammate শুধু `docker compose up` দিবে, সব ready
4. **Isolation:** এক project Node 18, আরেক project Node 22 — conflict নেই

### Docker Lifecycle (Commands মনে রাখার নিয়ম)

```
docker pull    → image download
docker build   → image create (Dockerfile থেকে)
docker run     → container start
docker stop    → container stop
docker rm      → container delete
docker rmi     → image delete
```

**Memory trick:** pull → build → run → stop → rm → rmi (alphabetical order)

---

## Day 2: First Container + Port Mapping

### প্রথম container run করা

```bash
# Simple Node.js container
docker run -it node:22

# এরপর terminal এ node REPL আসবে, লিখে দেখো:
console.log("Hello from Docker");

# Exit করতে: Ctrl+D বা type .exit
```

### Port Mapping (অতি গুরুত্বপূর্ণ)

Container এর inside port কে host machine এ map করা।

```bash
# Syntax: -p host_port:container_port

# Node.js app (যে 3000 port এ listens)
docker run -p 3000:3000 -it node:22

# একাধিক port
docker run -p 3000:3000 -p 9229:9229 -it node:22

# Dynamic port (host automatic choose করবে)
docker run -P -it node:22
```

**Real example with Express:**

প্রথমে একটা simple Express app বানাই:

```javascript
// app.js
const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.json({ message: 'Hello from Docker!' });
});

app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

Docker এ run করার সঠিক way (পরে Dockerfile শিখবে):

```bash
# Volume mount করে run (temporary, development এর জন্য)
docker run -p 3000:3000 -v $(pwd):/app -w /app node:22 node app.js
```

**Why port mapping necessary?**
- Container এর নিজস্ব network namespace আছে
- Outside থেকে access করতে host port map করা লাগে
- একই port multiple container এ use করা যায় (ভিন্ন host port map করে)

---

## Day 3: Environment Variables + Volumes

### Environment Variables

Docker container এ env variable pass করার ৩টা way:

```bash
# 1. Direct (-e flag)
docker run -e NODE_ENV=production -e PORT=3000 node:22

# 2. .env file থেকে
docker run --env-file .env node:22

# 3. Docker compose এ (পরে শিখবে)
```

**Real use case (PostgreSQL):**

```bash
docker run -e POSTGRES_USER=myuser -e POSTGRES_PASSWORD=mypass -e POSTGRES_DB=mydb postgres:15
```

**NestJS example:**
```typescript
// ConfigService ব্যবহার করে
console.log(process.env.DATABASE_URL); // container এ pass করা variable
```

### Volumes (Persistent Data)

Docker container delete হলে সব data চলে যায়। Volumes দিয়ে data save করা যায়।

```bash
# Named volume
docker volume create mydata
docker run -v mydata:/app/data node:22

# Bind mount (host directory mount)
docker run -v /host/path:/container/path node:22

# Anonymous volume (docker manages)
docker run -v /app/data node:22
```

**Why volumes matter for তোর stack:**

| Service | Volume দরকার? | কেন? |
|---------|--------------|------|
| PostgreSQL | ✅ হ্যাঁ | database files |
| MongoDB | ✅ হ্যাঁ | database files |
| Redis | ⚠️ optional | cache data (production এ volume দেয়া ভালো) |
| Node.js (dev) | ❌ না | কোড bind mount就够了 |
| Node.js (prod) | ❌ না | stateless |

**Hands-on practice:**

```bash
# PostgreSQL with volume
docker run -d \
  --name mypg \
  -e POSTGRES_PASSWORD=secret \
  -v pgdata:/var/lib/postgresql/data \
  -p 5432:5432 \
  postgres:15

# Data insert করো
docker exec -it mypg psql -U postgres -c "CREATE DATABASE testdb;"

# Container delete করো
docker stop mypg && docker rm mypg

# আবার নতুন container run করো same volume দিয়ে
docker run -d --name mypg2 -e POSTGRES_PASSWORD=secret -v pgdata:/var/lib/postgresql/data postgres:15

# Data এখনও আছে কি? Check করো:
docker exec -it mypg2 psql -U postgres -c "\l"  # testdb থাকবে!
```

---

## Day 4: Docker Networking

### Container Communication (তোর stack এর জন্য অতি গুরুত্বপূর্ণ)

Container গুলোকে communicate করতে **network** দরকার।

```bash
# Network তৈরি করা
docker network create myapp-network

# Container network এ attach করা
docker run -d --name postgres --network myapp-network -e POSTGRES_PASSWORD=secret postgres:15
docker run -d --name redis --network myapp-network redis:7

# App container (postgres কে hostname হিসেবে "postgres" use করতে পারবে)
docker run --network myapp-app --network myapp-network -e DATABASE_URL=postgresql://postgres:secret@postgres:5432 myapp
```

### Network Types (basic জানলেই হবে)

| Type | Use Case |
|------|----------|
| bridge | default, single host এ containers |
| host | performance critical (rarely used) |
| none | isolated container |
| overlay | multi-host (Kubernetes করে) |

### তোর stack এর জন্য typical network setup:

```bash
# Development এ Docker compose নিজেই network তৈরি করে
# Production এ custom network use করবি

docker network create backend
docker network create frontend

# Database containers (backend network)
docker network connect backend postgres
docker network connect backend redis

# API container (both networks)
docker network connect backend api
docker network connect frontend api

# Nginx/Next.js (frontend network)
docker network connect frontend nextjs
```

### DNS Resolution Magic

Docker এর internal DNS works automatically:

```javascript
// Node.js app থেকে PostgreSQL connect:
const client = new Client({
  host: 'postgres',  // container name use করতে পারে!
  port: 5432,
  user: 'postgres',
  password: 'secret'
});
```

**Hands-on debugging:**

```bash
# Container এর IP দেখা
docker inspect postgres | grep IPAddress

# Container থেকে ping (if ping installed)
docker exec -it api ping postgres

# Network inspect করে containers দেখা
docker network inspect myapp-network
```

---

## Day 5-7: Practice Project

### Task: ৩টা service run করা manually

Goal: PostgreSQL + Redis + Node.js app manually run করা Docker commands দিয়ে।

```bash
# Step 1: Network তৈরি
docker network create practice-net

# Step 2: PostgreSQL run
docker run -d \
  --name postgres \
  --network practice-net \
  -e POSTGRES_PASSWORD=secret \
  -e POSTGRES_DB=appdb \
  -v pgdata:/var/lib/postgresql/data \
  -p 5432:5432 \
  postgres:15

# Step 3: Redis run
docker run -d \
  --name redis \
  --network practice-net \
  -v redisdata:/data \
  -p 6379:6379 \
  redis:7 --appendonly yes

# Step 4: Simple Node.js app
# Create app.js:
```

```javascript
// app.js
const { Client } = require('pg');
const Redis = require('ioredis');
const express = require('express');

const app = express();

const pgClient = new Client({
  host: 'postgres',  // DNS resolution via network
  user: 'postgres',
  password: 'secret',
  database: 'appdb'
});

const redis = new Redis({
  host: 'redis'  // container name
});

pgClient.connect();

app.get('/users', async (req, res) => {
  // Check cache first
  const cached = await redis.get('users');
  if (cached) {
    return res.json(JSON.parse(cached));
  }
  
  const result = await pgClient.query('SELECT * FROM users');
  await redis.set('users', JSON.stringify(result.rows), 'EX', 60);
  res.json(result.rows);
});

app.listen(3000, () => console.log('Running on port 3000'));
```

```bash
# Step 5: Node.js app run (with volume mount for code changes)
docker run -d \
  --name app \
  --network practice-net \
  -p 3000:3000 \
  -v $(pwd):/app \
  -w /app \
  node:22 \
  node app.js

# Step 6: Check all running
docker ps

# Step 7: Test connection
curl localhost:3000/users

# Step 8: Stop everything
docker stop app postgres redis
docker rm app postgres redis
docker network rm practice-net
docker volume rm pgdata redisdata
```

### Common Issues & Solutions (তোকে দেখতেই হবে)

| Issue | Solution |
|-------|----------|
| `ECONNREFUSED` | container start order (postgres ready না হওয়া পর্যন্ত wait) |
| `address already in use` | host port already used (change -p or stop other container) |
| container restarts | `docker logs <container>` check করো |
| can't connect to postgres | check network: `docker network inspect` |

---

## Daily Practice Checklist (Track করার জন্য)

### Day 1:
- [ ] Docker installed (`docker --version`)
- [ ] প্রথম container run (`docker run hello-world`)
- [ ] `docker ps` vs `docker ps -a` difference বুঝা
- [ ] container stop/start/rm করা

### Day 2:
- [ ] `-p` flag use করে port mapping করা
- [ ] `-it` flag use করে interactive mode
- [ ] Express app manually run করা volume mount করে

### Day 3:
- [ ] `-e` flag use করে env variable pass করা
- [ ] volume তৈরি (`docker volume create`)
- [ ] PostgreSQL container এ volume attach করা
- [ ] container delete করার পর data persist হচ্ছে কিনা check করা

### Day 4:
- [ ] custom network তৈরি (`docker network create`)
- [ ] ২টা container same network এ attach করা
- [ ] container name use করে ping করা
- [ ] `docker network inspect` command use করা

---

## Terminal Commands Cheatsheet (পাশে রেখে practice করবি)

```bash
# Basic
docker --version
docker info

# Image management
docker images
docker pull node:22
docker rmi node:22

# Container management
docker ps
docker ps -a
docker run -d nginx
docker stop <container>
docker start <container>
docker restart <container>
docker rm <container>
docker logs <container>
docker exec -it <container> bash

# Port & Env
docker run -p 8080:80 nginx
docker run -e MY_VAR=value alpine env

# Volumes
docker volume ls
docker volume create myvol
docker volume rm myvol
docker run -v myvol:/data alpine

# Networks
docker network ls
docker network create mynet
docker network connect mynet container1
docker network inspect mynet
```

---

## কীভাবে বুঝব Phase 1 শেষ?

নিচের প্রশ্নগুলোর উত্তর নিজে নিজে দিতে পারলেই বুঝবে:

1. "Container vs Image" difference কি?
2. PostgreSQL container delete করলেও data থাকে কীভাবে?
3. ২টা container communicate করবে কীভাবে?
4. `docker run -p 3000:3000` মানে কি?
5. Container log দেখা command টা কি?
6. Running container এ bash এ ঢুকার command কি?

সব উত্তর দিতে পারলে **Phase 2 তে jump** করবি (Dockerfile)।

---

## Time টেবিল (Daily 2-3 hours)

| Day | Topic | Practice Time |
|-----|-------|---------------|
| 1 | Installation, basic commands | 2 hours |
| 2 | Port mapping, first real container | 2.5 hours |
| 3 | Environment variables, volumes | 3 hours |
| 4 | Networking + communication | 2.5 hours |
| 5 | PostgreSQL + Redis practice | 3 hours |
| 6 | Node.js integration | 2 hours |
| 7 | Review + debugging scenarios | 2 hours |

**Total:** ~17 hours (7 days এ comfortably শেষ করা যাবে)

---

## পরবর্তী Phase এ কী আসবে?

Phase 2 তে শিখবি:
- Dockerfile লেখা (FROM, COPY, RUN, CMD)
- Multi-stage builds
- Production optimized images
- NestJS app containerize করা

**Phase 1 শেষ করে আমাকে জানালে Phase 2 এর বিস্তারিত দিব।** 🚀