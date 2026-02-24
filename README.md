# Meet Your Neighbour

A Ruby on Rails web application for communities to organize and manage local events. Currently under active development, with a planned launch in mid-2026.

---

## Overview

Meet Your Neighbour is a full-stack community event platform that helps neighbors connect through shared activities and gatherings. The application provides a centralized place for residents to create, discover, and manage events in their local area. It is built with a server-side rendered architecture using Ruby on Rails and is containerized with Docker for consistent development and production environments.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Ruby on Rails |
| Language | Ruby |
| Frontend | HTML, CSS, JavaScript (ERB templates) |
| Database | PostgreSQL |
| Containerization | Docker |
| Deployment | Render |
| Deploy Tooling | Kamal |
| Linting | RuboCop |

---

## Project Structure

```
meet_your_neighbour/
├── app/                 # Models, views, controllers, helpers, mailers
├── bin/                 # Executable scripts
├── config/              # Application configuration and routes
├── db/                  # Database schema and migrations
├── lib/tasks/           # Custom Rake tasks
├── public/              # Static files
├── storage/             # Active Storage files
├── test/                # Test suite
├── .github/             # GitHub Actions workflows
├── .kamal/              # Kamal deployment configuration
├── Dockerfile
├── Gemfile
├── Procfile.dev         # Development process definitions
└── render.yaml          # Render deployment configuration
```

---

## Features

- Community event creation and management
- Browse and discover local events
- Server-rendered views for fast, accessible page loads
- Docker-based development environment for consistency across machines
- Deployment-ready configuration for Render

> This project is under active development. Features are subject to change prior to the mid-2026 launch.

---

## Getting Started

### Prerequisites

- [Ruby](https://www.ruby-lang.org/) (see `.ruby-version` for the required version)
- [Bundler](https://bundler.io/)
- [PostgreSQL](https://www.postgresql.org/)
- [Docker](https://www.docker.com/) (optional, for containerized setup)

### Local Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/Kemal-Sogut/meet_your_neighbour.git
   cd meet_your_neighbour
   ```

2. **Install dependencies**
   ```bash
   bundle install
   ```

3. **Configure the database**

   Update `config/database.yml` with your local PostgreSQL credentials, then run:
   ```bash
   rails db:create
   rails db:migrate
   ```

4. **Start the development server**
   ```bash
   bin/dev
   ```

   The app will be available at `http://localhost:3000`.

### Docker Setup

1. **Build the image**
   ```bash
   docker build -t meet_your_neighbour .
   ```

2. **Run the container**
   ```bash
   docker run -p 3000:3000 meet_your_neighbour
   ```

---

## Running Tests

```bash
rails test
```

---

## Linting

This project uses RuboCop for Ruby style enforcement:

```bash
bundle exec rubocop
```

---

## Deployment

The app is configured for deployment on [Render](https://render.com/) via `render.yaml`. To deploy, connect the repository to your Render account and the service configuration will be applied automatically.

For container-based deployments, [Kamal](https://kamal-deploy.org/) configuration is available in the `.kamal/` directory.

---

## License

This project is open source and available under the [MIT License](LICENSE).

---

*Built by [Kemal Sogut](https://github.com/Kemal-Sogut)*
