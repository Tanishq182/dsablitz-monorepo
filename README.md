# DSAblitz ⚡

> A real-time multiplayer DSA racing platform where coders compete head-to-head to solve problems faster.

DSABlitz transforms traditional coding practice into a competitive, social, and highly engaging experience. Instead of solving problems alone, users challenge friends in live coding races, track progress in real time, climb leaderboards, and build consistency through gamification.

---

## 🚀 Vision

Most coding platforms like LeetCode and Codeforces focus on problem solving and contests.

DSABlitz is **not trying to replace them**.

Instead, it targets a new niche:

* Real-time **multiplayer coding races**
* Competitive **friend-vs-friend battles**
* Faster pattern recognition
* Speed debugging
* Time-pressure problem solving
* Social accountability and consistency

The goal is to make DSA preparation feel like a game.

### One-line Pitch

**DSABlitz helps college students and coding communities stay consistent in DSA by making problem solving competitive, social, and fun.**

---

## 🎯 Problem Statement

Many students struggle with:

* Inconsistent DSA practice
* Lack of accountability
* Low motivation
* Solving alone without competition
* Poor speed under interview pressure

Traditional platforms optimize for learning.

DSABlitz optimizes for:

* Speed
* Pressure handling
* Competitive instincts
* Fast debugging
* Pattern matching

---

## 💡 Why Users Will Care

Competition creates retention.

When two friends race:

* Winner wants dominance
* Loser wants revenge
* Both keep coming back

This creates a strong engagement loop similar to multiplayer games.

---

## 🌟 Core Differentiators

* Real-time coding races
* Live progress tracking
* Multiplayer rooms
* Elo-based ranking system
* Friend challenges
* Gamified learning
* Low-latency race engine
* Social coding ecosystem

Future differentiation:

* AI-generated questions
* AI coach
* Tournament mode
* Spectator mode
* Voice chat
* Performance analytics

---

# 🏗 Architecture Choice

DSABlitz is designed as a **Modular Monolith** for MVP.

Why?

* Faster development
* Easier debugging
* Lower infrastructure cost
* Clear module boundaries
* Easy migration to microservices later

Architecture style:

```text
Modular Monolith → Microservices (future)
```

---

# 🛠 Tech Stack

## Frontend

* React
* Tailwind CSS / Bootstrap (TBD)
* Zustand (planned)
* WebSockets

## Backend

* Go (Golang)
* Gin / Fiber (TBD)
* REST APIs
* WebSocket server

## Database

* PostgreSQL

## Cache

* Redis

Used for:

* active rooms
* leaderboards
* sessions
* presence tracking
* rate limiting

## Event Streaming

* Apache Kafka

Used for:

* rating updates
* notifications
* achievements
* analytics

## Infrastructure

* Docker
* AWS
* Vercel (frontend)

## Monitoring

* Prometheus
* Grafana

---

# 🏛 High-Level Architecture

```text
React Client
    |
REST + WebSockets
    |
Load Balancer / API Gateway
    |
Go Backend (Modular Monolith)
 ├── Auth Module
 ├── User Module
 ├── Friend Module
 ├── Room Module
 ├── Match Engine
 ├── Problem Module
 ├── Submission Module
 ├── Rating Module
 └── Leaderboard Module
    |
----------------------------------------
| PostgreSQL | Redis | Kafka | Judge |
----------------------------------------
```

---

# 📦 Core Modules

## Authentication Module

Handles:

* signup
* login
* OAuth
* JWT/session management

---

## User Module

Handles:

* profiles
* stats
* badges
* streaks
* achievements

---

## Friend Module

Handles:

* friend requests
* accept/reject
* online presence

---

## Room Module

Handles:

* room creation
* invites
* join flow
* lobby state

Room states:

```text
WAITING → READY → COUNTDOWN → ACTIVE → COMPLETED
```

---

## Match Engine (Core)

Responsible for:

* countdown timer
* race synchronization
* live progress updates
* leaderboard updates
* winner detection

This is the heart of DSAblitz.

---

## Problem Module

Handles:

* problem retrieval
* metadata
* filtering by topic/difficulty
* AI-generated problems (future)

---

## Submission Module

Handles:

* code submissions
* language support
* judge integration
* verdict generation

Supported languages:

* C++
* Java
* Python
* JavaScript
* Go

---

## Rating Module

Uses Elo rating system.

Factors:

* player rating
* opponent rating
* match result

Planned tiers:

* Beginner
* Knight
* Expert
* Master

---

# ⚙ Functional Requirements (MVP)

### User System

* Signup/Login
* Profile management
* Match history

### Social System

* Friend requests
* Friend list
* Presence tracking

### Matchmaking

* Create room
* Invite friend
* Join room
* Room lifecycle management

### Race Engine

* Countdown
* Shared problem
* Global timer
* Live progress
* Live leaderboard

### Submission

* Code submission
* Verdict checking
* Multiple attempts

### Ranking

* Elo rating
* Leaderboards
* Tiers

### Gamification

* Streaks
* XP
* Badges
* Coins
* Missions

---

# 📈 Non-Functional Requirements

## Availability

* 99.9% uptime

## Performance

* API latency: p95 < 300 ms
* WebSocket latency: < 150 ms
* Submission result: < 3 sec average

## Scalability

Support growth from:

* 100 DAU → 100k DAU
* 20 matches → 10k concurrent matches

---

## Security

Must support:

* password hashing
* JWT security
* secure sandbox execution
* anti-cheat
* rate limiting
* DDoS protection

---

## Fairness

All players in the same match must experience:

* same problem
* same timer
* same constraints
* synchronized start

This is mission critical.

---

# 🗄 Planned Database Entities

Core entities:

* users
* friendships
* rooms
* room_players
* matches
* problems
* submissions
* ratings
* achievements

---

# 🔴 Real-Time Communication

DSABlitz uses **WebSockets** for low-latency updates.

Examples:

* player joined
* countdown started
* progress updated
* leaderboard changed
* winner declared

---

# 🧠 Engineering Challenges

This project is intentionally difficult.

Major challenges:

* Real-time synchronization
* Concurrency handling
* Distributed state management
* Secure code execution
* Anti-cheat systems
* Leaderboard scaling
* Low-latency websocket broadcasting

---

# 🎯 Why This Project Is Technically Impressive

DSABlitz demonstrates strong understanding of:

* Backend engineering
* Distributed systems
* Concurrency
* System design
* WebSockets
* Caching
* Event-driven architecture
* Product thinking

This is not a CRUD project.

It is closer to a **real-time game backend + coding platform hybrid**.

---

# 🛣 Development Roadmap

## Phase 0

* [x] Product ideation
* [x] Requirements gathering
* [x] Functional requirements
* [x] Non-functional requirements
* [x] High-level system design

## Phase 1

* [ ] Database schema design
* [ ] API specification
* [ ] Redis key design
* [ ] LLD for Match Engine

## Phase 2

* [ ] Repository scaffolding
* [ ] Backend bootstrap
* [ ] PostgreSQL setup
* [ ] Redis integration

## Phase 3

* [ ] Authentication module
* [ ] User module
* [ ] Friend system
* [ ] Room system

## Phase 4

* [ ] WebSocket infrastructure
* [ ] Match engine
* [ ] Live leaderboard

## Phase 5

* [ ] Judge integration
* [ ] Rating system
* [ ] Achievements

## Phase 6

* [ ] Production deployment
* [ ] Monitoring
* [ ] Load testing

---

# 🏁 Long-Term Vision

DSABlitz aims to become the competitive social layer for coding.

Future possibilities:

* College tournaments
* Company hiring contests
* AI-based coaching
* Resume-worthy global ratings
* Campus coding leagues
* Competitive coding esports

---

# 👨‍💻 Author

Built by **Tanishq Kolluri**
B.Tech CSE, NIT Silchar

Focused on:

* Backend Engineering
* Distributed Systems
* System Design
* High-performance infrastructure

---

> “Solve fast. Debug faster. Dominate the leaderboard.”
