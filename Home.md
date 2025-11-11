# Project Wiki: Health

Welcome to the Health project Wiki! This documentation will help you get started, understand the project's features, contribute to development, and find answers to common questions.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Getting Started](#getting-started)
   - [Prerequisites](#prerequisites)
   - [Setup Instructions](#setup-instructions)
   - [Running the Application](#running-the-application)
3. [Development Guide](#development-guide)
   - [Project Structure](#project-structure)
   - [Code Style & Conventions](#code-style--conventions)
   - [Testing](#testing)
   - [Deployment](#deployment)
4. [Features](#features)
5. [Code Documentation](#code-documentation)
   - [Controllers](#controllers)
   - [Models](#models)
   - [Views](#views)
   - [Services](#services)
6. [FAQ](#faq)
7. [Contributing](#contributing)
8. [Resources](#resources)

---

## Project Overview

Health is a web application designed to [briefly describe the purpose, e.g., "manage student health records, surveys, and feedback for Texas A&M University"]. It is built with Ruby on Rails and follows best practices for maintainability and scalability.

---

## Getting Started

### Prerequisites

- Docker (for local development)
- [Optional] Docker Compose (if not included with Docker Desktop)
- All Ruby and system dependencies are managed via Docker; see the `Gemfile` for a list of Ruby gems used by the project.

### Setup Instructions

1. **Clone the repository:**
   ```sh
   git clone https://github.com/FaqiangMei/Health.git
   cd Health
   ```

2. **Build and start the application using Docker:**
   ```sh
   docker-compose up --build
   ```
   This will build the application image, install all dependencies (as specified in the `Gemfile`), and start all required services (including the database).

3. **Set up the database (inside the running container):**
   Open a new terminal and run:
   ```sh
   docker-compose exec web rails db:setup
   ```

4. **Configure environment variables:**
   - Copy `config/credentials.yml.enc` and `config/master.key` if needed.
   - Set up any required secrets in `.env` or credentials.

### Running the Application

- The Rails server will be running inside the Docker container. By default, it is accessible at `http://localhost:3000`.

If you need to run Rails or other commands inside the container, use:
```sh
docker-compose exec web [command]
```
For example, to run tests:
```sh
docker-compose exec web rails test
```

---

## Development Guide

### Project Structure

- `app/controllers/` – Application controllers
- `app/models/` – Data models
- `app/views/` – View templates
- `app/services/` – Service objects
- `db/` – Database schema and seeds
- `config/` – Configuration files
- `test/` – Test suite

### Code Style & Conventions

- Follow the [Ruby Style Guide](https://rubystyle.guide/)
- Use RuboCop for linting: `bundle exec rubocop`
- Write descriptive commit messages

### Testing

- Run all tests:
  ```sh
  rails test
  ```
- System tests are in `test/system/`

### Deployment

- For local development, use Docker and Docker Compose as described above.
- For production or staging deployment, refer to your cloud provider or deployment platform documentation. You may use Docker images built from this repository.

---

## Features

- User authentication (OmniAuth, Devise, etc.)
- Student profile management
- Surveys and feedback collection
- Dashboard and reporting
- Notifications system
- Admin and advisor roles

---

## Code Documentation

### Controllers

- Handle HTTP requests and responses
- Located in `app/controllers/`
- Example: `accounts_controller.rb` manages user accounts

### Models

- Represent data and business logic
- Located in `app/models/`
- Example: `StudentProfile` model stores student information

### Views

- Render HTML templates
- Located in `app/views/`
- Use ERB or other templating engines

### Services

- Encapsulate business logic
- Located in `app/services/`
- Example: `NotificationService` for sending notifications

---

## FAQ

**Q: How do I reset the database?**  
A: Run `rails db:reset` to drop, create, and seed the database.

**Q: How do I run tests?**  
A: Use `rails test` for all tests or `rails test test/models/` for model tests.

**Q: Where are environment variables set?**  
A: Use `config/credentials.yml.enc` or a `.env` file for local development.

**Q: How do I contribute?**  
A: See the [Contributing](#contributing) section below.

---

## Contributing

- Fork the repository and create a feature branch
- Follow code style guidelines
- Write tests for new features
- Submit a pull request with a clear description

---

## Resources

- [Ruby on Rails Guides](https://guides.rubyonrails.org/)
- [Project README](../README.md)
- [API Documentation](link-to-api-docs-if-any)
- [Issue Tracker](../issues)

---

Feel free to expand each section with more details as your project evolves!

---

**Note:** All Ruby gem dependencies are listed in the `Gemfile`. System dependencies and service orchestration are managed by Docker Compose. You do not need to install Ruby, Rails, or PostgreSQL directly on your host machine for local development.
