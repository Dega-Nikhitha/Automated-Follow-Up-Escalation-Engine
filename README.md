Automated Follow-Up & Escalation Engine

A full-stack system to automate follow-up reminders, escalations, and notifications across multiple channels. Built with Node.js + Express, Bull (Redis queues), MongoDB, and React.

Features

Multi-step follow-up workflow creation and management.

Automatic scheduling and escalation handling.

Quiet-hours awareness with timezone support.

REST API for backend operations.

Worker service for job scheduling and notification sending.

React frontend for workflow and instance management.

Dockerized setup for easy deployment.

Tech Stack

Backend: Node.js, Express, Mongoose, JWT

Worker: Node.js, Bull, Redis

Frontend: React, Axios

Database: MongoDB

Messaging: Email/SMS (extensible)

1.Deployment: Docker, docker-compose
    git clone <your-repo-url>
    cd automated-followup-escalation-engine
2. Environment Variables
Create .env files in backend/ and worker/:
        MONGO_URI=mongodb://mongo:27017/followup
        REDIS_HOST=redis
        JWT_SECRET=your-secret-key
        PORT=5000
3. Run with Docker
    docker-compose up --build
4. Access the App
    Frontend: http://localhost:3000
    Backend API: http://localhost:5000/api

**API Example**
    curl -X POST http://localhost:5000/api/workflows \
    -H "Content-Type: application/json" \
    -d '{"name":"Test Workflow"}'
**Testing**
    cd backend && npm test
**License**
    MIT
    


Getting Started

1. Clone the Repo
