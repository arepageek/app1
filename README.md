# App1

A full-stack web application built with modern technologies.

## Tech Stack

| Layer          | Technology                  |
|----------------|-----------------------------|
| Frontend       | React + Next.js (TypeScript)|
| Backend        | Node.js + Express (TypeScript)|
| Database       | PostgreSQL                  |
| Infrastructure | Docker, AWS                 |

## Prerequisites

Before you begin, ensure you have the following installed:

- [Node.js](https://nodejs.org/) (v18 or later)
- [Docker](https://www.docker.com/)
- [PostgreSQL](https://www.postgresql.org/) (v14 or later)

## Getting Started

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd app1
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Set up environment variables:

   ```bash
   cp .env.example .env
   ```

4. Start the database:

   ```bash
   docker compose up -d db
   ```

5. Run the development server:

   ```bash
   npm run dev
   ```

## Project Structure

```
app1/
├── frontend/       # React + Next.js application
├── backend/        # Node.js + Express API
├── docker/         # Docker configuration files
└── README.md
```
