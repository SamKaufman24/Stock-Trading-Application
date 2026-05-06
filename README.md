# Trade Wars — Stock Trading Platform

A full-stack stock trading platform where users can buy and sell stocks using real-time market data, compete in tournaments, and track their portfolio performance. Built by a 6-person team as part of a software engineering course at UW-Madison.

## Overview

Trade Wars simulates a brokerage environment with a competitive twist. Users create accounts, browse live stock prices, execute trades, and monitor portfolio performance — then compete against other users in time-limited tournaments with dedicated accounts and a live leaderboard ranked by portfolio value. Real-time price data is sourced from Finnhub and historical chart data from the Massive API, with round-robin key rotation implemented to manage rate limits across multiple API keys.

## Screenshots

### Landing Page
![Landing Page](screenshots/Landing_Page.png)

### Dashboard
![Dashboard](screenshots/Dashboard.png)

### Stock Page
![Stock Page](screenshots/Stock_Page.png)

### Tournament
![Tournament](screenshots/Tournaments_Page.png)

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

subgraph External APIs
    D[Finnhub]
    E[Massive]
end

A <-->|REST API| B
B <--> C
B --> D
B --> E
```

## Features

**Trading & Portfolio**
- Buy and sell stocks with real-time price quotes via Finnhub
- Cash balance tracking with transaction validation
- Holdings management with average cost basis calculation
- Portfolio value calculated live using current market prices
- Trade history with timestamped buy/sell records

**Dashboard**
- Live portfolio value and P&L vs starting balance
- Interactive area chart showing portfolio performance
- Current positions panel with live price and daily change
- Real-time market news feed

**Tournaments**
- Create and join time-limited trading competitions
- Each tournament creates a dedicated account with configurable starting cash
- Live leaderboard ranked by total portfolio value using real-time prices
- Enter and leave tournaments independently of primary accounts

**Stock Discovery**
- Search any US-listed ticker via Finnhub symbol search
- Typeahead search bar for quick navigation
- Stock detail pages with company profile and key financial metrics
- Historical price charts with selectable ranges (1W to 2Y) via Massive API
- Popular page with curated ETFs and equities and filterable market news by category

**Accounts & Auth**
- BCrypt password hashing
- Multiple accounts per user with independent portfolios
- Account renaming and deletion
- Display name and password change in settings

**Engineering**
- Containerized with Docker Compose — one command to run the full stack
- GitLab CI/CD pipeline with automated linting and build validation
- Round-robin API key rotation across multiple Finnhub and Massive keys to manage rate limits
- RESTful API with 25+ endpoints across 6 resource groups

## Project Structure

```
stock-trading-platform/
├── frontend/          # React application
├── backend/           # Java Spring Boot REST API
├── screenshots/       # App screenshots
├── docker-compose.yml
├── build.sh           # One-command build script
├── lint.sh            # Frontend linter
└── .gitlab-ci.yml     # CI/CD pipeline configuration
```

## Database Schema

```mermaid
erDiagram
    User {
        Long id PK
        string name
        string email
        string password
        DateTime createdAt
        DateTime lastLoginAt
    }

    Account {
        Long id PK
        Long user_id FK
        Long tournament_id FK
        string name
        double cash
    }

    Holding {
        Long id PK
        Long account_id FK
        string stockTicker
        double shares
        double averagePrice
    }

    Transaction {
        Long id PK
        Long account_id FK
        string action
        string stockTicker
        double shares
        double price
        DateTime timestamp
    }

    Tournament {
        Long id PK
        string name
        int maxParticipants
        double initialCash
        DateTime startDate
        DateTime endDate
        string image
    }

    User ||--o{ Account : "has"
    Account ||--o{ Holding : "contains"
    Account ||--o{ Transaction : "records"
    Tournament ||--o{ Account : "includes"
```

## API Endpoints

### Users
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/users/signup` | Register a new user, creates a primary account with $10,000 |
| POST | `/api/users/login` | Authenticate user with BCrypt password check |
| PATCH | `/api/users/changename` | Update display name |
| PATCH | `/api/users/changepassword` | Change password with old password verification |
| GET | `/api/users/all` | List all users |
| POST | `/api/users/{userId}/accounts` | Create an additional account for a user |
| GET | `/api/users/{userId}/accounts` | Get all accounts for a user |

### Accounts
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/accounts?userId=` | Get all accounts for a user |
| GET | `/api/accounts/{accountId}` | Get a single account with holdings |
| POST | `/api/accounts/{accountId}/trade` | Execute a buy or sell trade |
| GET | `/api/accounts/dashboard?userId=` | Aggregated cash and holdings summary |
| PATCH | `/api/accounts/{accountId}/rename` | Rename an account |
| DELETE | `/api/accounts/{accountId}` | Delete an account |
| GET | `/api/accounts/all` | List all accounts |

### Holdings
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/holdings/account/{accountId}` | Get all holdings for an account |
| DELETE | `/api/holdings/{holdingId}` | Delete a holding |

### Transactions
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/transactions?accountId=` | Get all transactions for an account, ordered by timestamp |
| GET | `/api/transactions/{id}` | Get a single transaction |

### Tournaments
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/tournaments` | Create a new tournament |
| GET | `/api/tournaments` | List all tournaments |
| POST | `/api/tournaments/{tournamentId}/enter` | Join a tournament, creates tournament-specific account |
| DELETE | `/api/tournaments/{tournamentId}/leave` | Leave a tournament |
| GET | `/api/tournaments/{tournamentId}/leaderboard` | Live leaderboard ranked by portfolio value using real-time prices |
| GET | `/api/tournaments/user/{userId}` | Get tournaments a user is enrolled in |
| PATCH | `/api/tournaments/{tournamentId}` | Update tournament details |
| DELETE | `/api/tournaments/{tournamentId}` | Delete a tournament |

### Stocks
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/stock/quote?ticker=` | Real-time quote from Finnhub |
| GET | `/api/stock/search?query=` | Symbol search returning first match |
| GET | `/api/stock/searchbar?query=` | Typeahead search returning multiple results |
| GET | `/api/stock/news?category=` | Market news by category |
| GET | `/api/stock/profile2?symbol=` | Company profile |
| GET | `/api/stock/metrics?ticker=` | Key financial metrics |
| GET | `/api/stock/historical?ticker=&range=` | Historical price data via Massive API |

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

## My Contributions

This was a 6-person team project. My work focused on the backend and infrastructure:

- **MySQL database design** — designed the full schema including users, accounts, holdings, transactions, and tournaments with appropriate foreign key relationships
- **REST API implementation** — implemented the majority of the Spring Boot endpoints across all 6 resource groups, including trade execution, tournament leaderboard with live pricing, and round-robin API key rotation
- **Docker infrastructure** — wrote the `docker-compose.yml` and related container configuration to containerize the full stack (React, Spring Boot, MySQL) into a single `./build.sh` command
