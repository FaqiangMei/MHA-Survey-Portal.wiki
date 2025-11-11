# Getting Started

## Prerequisites

- Docker (and Docker Compose)
- No need to install Ruby, Rails, or PostgreSQL locally

## Setup Instructions

1. **Clone the repository:**

   ```sh
   git clone https://github.com/FaqiangMei/Health.git
   cd Health
   ```

2. **Build and start the application:**

   ```sh
   docker-compose up --build
   ```

3. **Set up the database:**

   ```sh
   docker-compose exec web rails db:setup
   ```

4. **Configure environment variables:**

   - Copy `config/credentials.yml.enc` and `config/master.key` if needed.
   - Set up secrets in `.env` or credentials.

## Running the Application

- Access at [http://localhost:3000](http://localhost:3000)
- To run Rails or other commands:

  ```sh
  docker-compose exec web [command]
  ```

## Troubleshooting

- Common Docker issues and solutions
- How to reset the database
- How to update dependencies
