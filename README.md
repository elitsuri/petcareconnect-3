# PetCareConnect

> A pet services platform connecting owners with vets, groomers, and dog walkers

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
Svelte, Flask, SQLite, TypeScript, Tailwind CSS

## 🏗️ Architecture
Backend service with Svelte, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/petcareconnect
cd petcareconnect

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
