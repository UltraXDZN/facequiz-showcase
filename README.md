# FaceQuiz

> University exam platform for running controlled online assessments with role-based administration and secure student data handling.

![FaceQuiz product screenshot](docs/screenshot.png)

## Screenshots

| Welcome / exam instructions | Google-auth entry screen |
|---|---|
| ![FaceQuiz welcome and exam instructions](docs/screenshots/welcome.png) | ![FaceQuiz login screen](docs/screenshots/login.png) |

## The problem

Universities need online exams that are more controlled than generic forms and simpler to operate than heavyweight LMS plugins. The product needed to support administrators, professors, students, and exam sessions without exposing sensitive student information.

## What I built

- Role-based access control — administrators and professors see only the actions relevant to their role.
- Encrypted PII handling — sensitive student data is protected instead of stored as plain application text.
- Exam session flows — supports creating, managing, and taking exams through a dedicated web interface.
- Production deployment split — FastAPI backend, Nuxt frontend, and object storage for media-heavy assets.

## Architecture

Nuxt SPA frontend communicates with a FastAPI API. The backend handles authentication, exam/session logic, role permissions, encrypted fields, and storage integration for uploaded assets.

![Architecture overview](docs/architecture.svg)

## Stack

FastAPI · Nuxt · PostgreSQL · AWS S3 · RBAC · encryption

## Outcome

This repository is a public, client-safe showcase for private product code. It is designed to communicate the product, architecture, and engineering decisions without exposing proprietary implementation details, secrets, user data, or client-owned source code.

## Why no source code?

The implementation lives in private repositories because it contains client/product-specific code and operational details. This public repo intentionally focuses on the information that matters during vetting: what problem was solved, how the system is structured, and what kind of engineering work was involved.
