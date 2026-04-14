# Docker Apache Basic

A simple Docker setup running an Apache web server.

This project was developed for learning purposes, focusing on the basics of Docker and containerization.

---

## Purpose

The goal of this project is to understand how Docker works by creating and running a basic container with an Apache server.

---

## Tech Stack

* Docker
* Apache

---

## What I Practiced

* Creating and running Docker containers
* Understanding Dockerfile basics
* Working with containerized environments
* Running a local web server using Docker

---

## Project Structure

```text
Dockerfile
docker-compose.yml
```

---

## How to Run

### Build and run the container

```bash
docker build -t apache-container .
docker run -p 8080:80 apache-container
```

Then open your browser at:

```text
http://localhost:8080
```

---

### Using Docker Compose (if available)

```bash
docker compose up --build
```

---

## Notes

This project was built for learning purposes and focuses on understanding the fundamentals of Docker and containers.

---
