# Trade Wars — Stock Trading Platform

A full-stack stock trading platform that allows users to buy, sell, and track stocks using real-time market data. Built by a 6-person team as part of a software engineering course at UW-Madison.

## Overview

Trade Wars simulates a brokerage environment where users can create accounts, browse live stock prices, execute trades, and monitor their portfolio performance. The platform integrates a real-time market data API to reflect current prices and supports a leaderboard ranking users by portfolio value.

## Tech Stack

```mermaid
flowchart RL
subgraph Frontend
    A(JavaScript: React)
end

subgraph Backend
    B(Java: Spring Boot)
end

subgraph Database
    C[(MySQL)]
end

A <-->|REST API| B
B <--> C
```

## Features

- User authentication with account creation and login
- Real-time stock price integration via external market data API
- Buy and sell stock transactions with portfolio tracking
- Leaderboard ranking users by current portfolio value
- Containerized development environment with Docker
- Automated CI/CD pipeline with linting and build validation

## Project Structure

```
stock-trading-platform/
├── frontend/        # React application
├── backend/         # Java Spring Boot REST API
├── docker-compose.yml
├── build.sh         # One-command build script
├── lint.sh          # Frontend linter
└── .gitlab-ci.yml   # CI/CD pipeline configuration
```

## Database Schema

```mermaid
erDiagram
    User {
        int id PK
        string name
        string email
        string password
        DateTime createdAt
        DateTime lastLoginAt
    }
```

## API Flow

```mermaid
sequenceDiagram
participant React Frontend
participant Spring Boot
participant MySQL

React Frontend ->> Spring Boot: POST /api/users/signup
Spring Boot ->> MySQL: INSERT INTO users
MySQL -->> Spring Boot: User object
Spring Boot -->> React Frontend: 201 Created

React Frontend ->> Spring Boot: POST /api/users/login
Spring Boot ->> MySQL: SELECT * FROM users WHERE email = ?
MySQL -->> Spring Boot: Auth token
Spring Boot -->> React Frontend: 200 OK + Auth Token
```

## Getting Started

Requires Docker and Docker Compose.

```bash
git clone https://github.com/SamKaufman24/Stock-Trading-Application
cd Stock-Trading-Application
chmod +x build.sh
./build.sh
```

Once running:
- Frontend: http://localhost:5173
- Backend: http://localhost:8080
- MySQL: localhost:3306
