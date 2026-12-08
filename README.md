# EventPlanner — Frontend (React)

The web client for **EventPlanner**, a collaborative event-management platform. Built with **React 19** and **React Router**, it talks to a Go REST API through **Axios**. For production it's served by **nginx** in a Docker image (OpenShift-compatible).

> Backend: [EventPlanner-Backend](https://github.com/Mahmoud822004/EventPlanner-Backend) (Go + Gin + MySQL)

## Features

- **Sign up and log in.** The session is kept in the browser.
- **Events dashboard.** See the events you organize and the events you're invited to.
- **Live search and filters.** Filter by title, date and location as you type.
- **Create events** with title, date, time, location and description.
- **Event details page**
  - Organizers invite people by email and see the full invitation list.
  - Attendees RSVP with **Going**, **Maybe** or **Not going**.
- **Shared layout** with a header and footer, hidden on the auth pages.

## Pages

| Route | Page |
|---|---|
| `/signup`, `/` | Create an account |
| `/login` | Log in |
| `/events` | Dashboard with search and filters |
| `/create-event` | New event form |
| `/events/:id` | Event details, invitations and RSVP |

## Tech Stack

React 19 · React Router 7 · Axios · Create React App · nginx · Docker

## Getting Started

**Requirements:** Node.js 20+ and the [backend](https://github.com/Mahmoud822004/EventPlanner-Backend) running.

```bash
npm install
npm start
```

The app opens at `http://localhost:3000`. It reads the API location from `REACT_APP_API_URL` in `.env` (default: `http://localhost:8081`, the backend's local port).

## Docker

The multi-stage `Dockerfile` builds the app with Node and serves it with nginx as a non-root user on port **8080**.

```bash
docker build --build-arg REACT_APP_API_URL=http://localhost:8080 -t eventplanner-frontend .
docker run -p 3000:8080 eventplanner-frontend
```

To run the whole stack (MySQL + backend + frontend) with Docker Compose, see the [backend README](https://github.com/Mahmoud822004/EventPlanner-Backend#running-with-docker-compose).

## Project Structure

```
src/
├── pages/        Signup, Login, Events, CreateEvent, EventDetails
├── components/   Header, Footer, Layout
├── services/     api.js (Axios instance)
└── App.js        routes
nginx.conf        SPA routing + static asset caching
Dockerfile        Node build stage → nginx runtime stage
```
