# QuizBot

> 🎥 **Project Demo:** [Watch the demo on YouTube](https://youtu.be/Ik_zVSHwjSQ)

![Version](https://img.shields.io/badge/version-0.1.0-blue)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

QuizBot is a quizzing platform that helps students strengthen their knowledge of any topic and understand key concepts. Enter a topic, and QuizBot generates a quiz for you automatically.

This document will help developers understand the system. Contributions are welcome!

---

## Table of Contents

- [Project Overview](#project-overview)
- [Scope](#scope)
- [Technology Stack](#technology-stack)
- [Running Locally](#running-locally)
- [Running the Tests](#running-the-tests)
- [Project Structure](#project-structure)
- [API Documentation](#api-documentation)
- [How QuizBot Works](#how-quizbot-works)
- [Contributing](#contributing)

---

## Project Overview

| | |
|---|---|
| **Software name** | QuizBot |
| **Version** | 0.1.0 |
| **Main objective** | Automatically generate quizzes from user-provided topics, making learning easier, faster, and more interactive. |

**Background:** QuizBot makes learning more interactive and convenient by generating quizzes from topics provided by users. Instead of writing questions manually, users simply enter a topic and receive a customized quiz. It aims to make self-learning easier, save time, and help users improve their knowledge through interactive quizzes.

**Problem it solves:** Creating quizzes manually is time-consuming and requires effort to prepare relevant questions. QuizBot removes that effort by generating quizzes from the topics users enter.

## Scope

**In scope:** QuizBot lets users:

- Enter a topic
- Generate relevant multiple-choice questions
- Answer the quiz
- View their scores and results

The software focuses mainly on quiz creation and self-learning.

**Out of scope:** live multiplayer quizzes, online classes, course management, and certificate generation.

**Please note:**

- The quality and accuracy of generated questions depend on the topic provided and the AI model used.
- An internet connection is required for quiz generation.

## Technology Stack

| Layer | Technology |
|---|---|
| Backend | Spring Boot, Java 17 |
| Frontend | React JS |
| Database | PostgreSQL |
| Security | Spring Security, OpenID Connect (Google) |
| AI | OpenRouter API |
| Deployment | Docker, Docker Compose |

## Running Locally

### Prerequisites

- [Docker](https://www.docker.com/) with Docker Compose
- An [OpenRouter](https://openrouter.ai) API key
- A Google OAuth Client ID and Client Secret

### Steps

1. **Clone this repository** and open the project in IntelliJ IDEA (or your preferred IDE).

2. **Create your `.env` file.** Copy the `.env.example` template to the project root, next to `docker-compose.yml`, and fill in your values.

   ```bash
   cp .env.example .env
   ```

3. **Build and run** everything:

   ```bash
   docker compose up --build
   ```

   Wait until the backend, frontend, and database images have all been built and are running.

4. **Open the app.** Go to the frontend at <http://localhost:3000>. You should see the login page with the *Login required* message.

### Getting your keys

- **OpenRouter:** [openrouter.ai](https://openrouter.ai) provides free keys. Create a key with a 7-day expiration, with or without a credit limit.
- **Google OAuth:** Open the [Google Cloud Console](https://console.cloud.google.com/), create OAuth credentials, and set the authorized redirect URI to:

  ```
  http://localhost:8080/login/oauth2/code/google
  ```

## Running the Tests

From the project root, move into the backend folder:

```bash
cd backend
```

| Command | What it runs |
|---|---|
| `./mvnw test` | All tests |
| `./mvnw test -Dtest=AuthServiceTest` | Authentication tests |
| `./mvnw test -Dtest=OpenRouterServiceTest` | OpenRouter tests |
| `./mvnw test -Dtest=QuizHistoryTest` | Quiz record tests |
| `./mvnw test -Dtest=UserQuizService` | Logged-in user quiz tests |

## Project Structure

### Backend: `src/main/java/com/quizbot`

| Package | Purpose |
|---|---|
| `config` | Configuration for OpenRouter and Spring Security |
| `controller` | API endpoints that expose the service classes |
| `dto` | Data transfer objects used inside the app |
| `enums` | Java enums for database records |
| `exception` | Custom exceptions and a global exception handler |
| `helper` | Helper methods |
| `model` | Database models |
| `repo` | JPA repositories |
| `service` | Business logic classes |

Tests live in `src/test/java/com/quizbot/service` and cover the business logic classes.

### Frontend

| Path | Purpose |
|---|---|
| `public/images/home-images` | Three images that describe the app |
| `src/api` | Axios setup and API classes |
| `src/components` | JSX components |
| `src/hooks` | Custom hooks |
| `src/pages` | Main pages |
| `src/routes` | React routing |

## API Documentation

### `QuizController`: base path `/api/quiz`

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/generate` | Testing endpoint that works without an authenticated principal |
| `POST` | `/getquiz` | Returns quizzes for both logged-in and logged-out users |
| `POST` | `/getmarks` | Returns marks for quizzes |

### `UserController`: base path `/api/users`

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/user` | Returns the user's data |

## How QuizBot Works

### System Workflow

<img width="939" height="947" alt="QuizBot system workflow diagram" src="https://github.com/user-attachments/assets/90603324-ba8a-4ada-a1ca-2b9228e2514c" />

### Quiz Generation

1. **Input.** The user enters a topic, selects a difficulty level (Easy, Medium, or Hard), and chooses the number of questions.
2. **Validation.** The backend validates the topic to make sure it is valid and not harmful to the system.
3. **Request.** The backend builds a `QuizRequest` and sends it to OpenRouter using a `WebClient`. The request contains the user's prompt and a system prompt with instructions for the AI model, including rules that keep the response in the required JSON shape.
4. **Response cleanup.** OpenRouter replies with JSON in the requested shape. A helper method removes any triple backticks, then another method extracts the quiz data and questions into a `QuizResult` using Jackson's `ObjectMapper`.
5. **Result validation.** A helper method checks that every question is present, has four options, and has a correct answer.

### Logged-in vs. Logged-out Users

The controller chooses the generation method based on whether the user is logged in. The quiz generation logic is the same in both cases, with one difference:

- **Logged-in users:** the backend saves a database record containing the user's details and the quiz data. Once the client submits the quiz, the result is stored in the database and returned to the client. Users can view the quizzes they have taken in the past.
- **Logged-out users:** the storage steps are skipped.

The backend uses Spring Security's `@AuthenticationPrincipal` to identify the current user.

### Login

QuizBot uses OpenID Connect (OAuth2) for authentication. When an existing user returns, the backend verifies them using the OIDC user's `subject`.

Because only users with a Google account can sign in, this approach also helps prevent abuse and improves security.

## Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.