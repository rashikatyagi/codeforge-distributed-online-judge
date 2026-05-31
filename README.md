# CodeForge - Distributed Online Judge Platform

## Overview

CodeForge is a distributed online coding assessment platform inspired by modern coding platforms like LeetCode and HackerRank.

The platform enables users to solve programming problems, submit solutions, and receive automated verdicts through secure code execution and test case validation.

The project is designed to demonstrate backend engineering, distributed systems, asynchronous processing, scalable architecture, caching, and containerized code execution.

---

## Key Features

### Problem Management

* Create and manage coding problems
* Support for multiple difficulty levels
* Hidden and public test cases

### Submission System

* Submit source code solutions
* Track submission status
* View execution results and verdicts

### Automated Code Judging

* Compile and execute user code
* Run against predefined test cases
* Generate verdicts automatically

### Distributed Processing

* Asynchronous job processing
* Queue-based architecture
* Multiple worker nodes for scalability

### Performance Optimization

* Redis caching for frequently accessed data
* Efficient database queries

---

## Tech Stack

### Backend

* Java 21
* Spring Boot
* Spring Data JPA
* Hibernate

### Database

* PostgreSQL

### Caching & Messaging

* Redis

### Containerization

* Docker

### API Documentation

* Swagger / OpenAPI

### Version Control

* Git
* GitHub

---

## High-Level Architecture

```text
                    +----------------+
                    |     Client     |
                    +--------+-------+
                             |
                             v
                    +----------------+
                    | Spring Boot API|
                    +--------+-------+
                             |
                             v
                    +----------------+
                    |     Redis      |
                    |   Job Queue    |
                    +--------+-------+
                             |
                 +-----------+-----------+
                 |                       |
                 v                       v
        +----------------+     +----------------+
        | Worker Node 1  |     | Worker Node 2  |
        +--------+-------+     +--------+-------+
                 |                       |
                 +-----------+-----------+
                             |
                             v
                    +----------------+
                    | Docker Sandbox |
                    +--------+-------+
                             |
                             v
                    +----------------+
                    | PostgreSQL DB  |
                    +----------------+
```

---

## Core Entities

### User

* id
* name
* email

### Problem

* id
* title
* description
* difficulty

### TestCase

* id
* inputData
* expectedOutput
* hidden

### Submission

* id
* sourceCode
* language
* status
* executionTime

---

## Submission Workflow

```text
User submits code
        |
        v
Submission stored in database
        |
        v
Job added to Redis queue
        |
        v
Worker picks submission
        |
        v
Code executed inside Docker
        |
        v
Output compared with test cases
        |
        v
Verdict generated
        |
        v
Submission updated
```

---

## Verdict Types

* PENDING
* RUNNING
* ACCEPTED
* WRONG_ANSWER
* RUNTIME_ERROR
* COMPILATION_ERROR
* TIME_LIMIT_EXCEEDED

---

## Development Roadmap

### Phase 1: Foundation

* [ ] Spring Boot Setup
* [ ] PostgreSQL Integration
* [ ] User CRUD APIs
* [ ] Problem CRUD APIs
* [ ] Test Case CRUD APIs

### Phase 2: Submission System

* [ ] Submission APIs
* [ ] Source Code Storage
* [ ] Submission Tracking

### Phase 3: Judge Engine

* [ ] Code Compilation
* [ ] Code Execution
* [ ] Test Case Validation
* [ ] Verdict Generation

### Phase 4: Containerized Execution

* [ ] Docker Integration
* [ ] Secure Sandbox Execution
* [ ] Execution Time Limits

### Phase 5: Distributed Architecture

* [ ] Redis Queue Integration
* [ ] Worker Service
* [ ] Asynchronous Processing
* [ ] Multi-Worker Support

### Phase 6: Optimization & Scaling

* [ ] Redis Caching
* [ ] Performance Improvements
* [ ] Monitoring & Metrics

### Phase 7: Advanced Features

* [ ] Contest System
* [ ] Leaderboards
* [ ] Multi-Language Support
* [ ] User Analytics

---

## Learning Objectives

This project focuses on:

* REST API Development
* Database Design
* Distributed Systems
* Queue-Based Architectures
* Asynchronous Processing
* Docker & Containerization
* Backend Scalability
* System Design Principles
* Performance Optimization

---

## Project Status

🚧 Under Active Development

The project is being developed incrementally, starting with a monolithic Spring Boot application and gradually evolving into a fully distributed online judge platform.

---

## Author

Built as a backend engineering and distributed systems project for learning scalable application design and secure code execution workflows.
