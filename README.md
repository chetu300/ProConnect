# ProConnect

## About ProConnect

ProConnect is a professional networking platform where people can showcase their experience, build meaningful connections, share industry updates, and collaborate on projects. With professional profiles, a social feed, real-time messaging, and a dedicated collaboration space, it brings networking and teamwork together in one place.

**Connect professionally. Share knowledge. Build together.**

**Developer:** Chetna Singh

**Live app:** [ProConnect](https://proconnect-livid.vercel.app/login) · **Demo video:** [Watch the demo](./videos/proconnect-demo.mp4)

**Source code:** [GitHub repository](https://github.com/chetu300/ProConnect)

[![React](https://img.shields.io/badge/React-19.1.0-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-7.0.4-646CFF?logo=vite&logoColor=white)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.1.11-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-5.1.0-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Mongoose](https://img.shields.io/badge/Mongoose-8.16.4-880000?logo=mongoose&logoColor=white)](https://mongoosejs.com/)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-4.8.1-010101?logo=socketdotio&logoColor=white)](https://socket.io/)
[![Google OAuth](https://img.shields.io/badge/Google_OAuth-4285F4?logo=google&logoColor=white)](https://developers.google.com/identity)
[![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?logo=cloudinary&logoColor=white)](https://cloudinary.com/)
[![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white)](https://nginx.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

## Tech Stack

- **Frontend:** React, React Router, Vite, Tailwind CSS, DaisyUI, TanStack Query, Axios, Socket.IO Client, Google OAuth, Lucide, and jsPDF.
- **Backend:** Node.js, Express, MongoDB, Mongoose, Socket.IO, Google Auth Library, JWT, bcryptjs, CORS, cookie-parser, express-rate-limit, and dotenv.
- **Image uploads:** Cloudinary stores profile, banner, and post images.
- **Tooling:** npm, Vite React/Tailwind plugins, and Nodemon for development.
- **Docker images:** `mongo:8` for MongoDB, `node:22-alpine` for the API and frontend build stage, and `nginx:alpine` to serve the frontend and proxy API/Socket.IO traffic. Docker Compose orchestrates the services; MongoDB data persists in a named volume.
- **Deployment:** Vercel for the frontend and Render for the API.

## Features

- **Authentication:** email/password signup and login, Google Sign-In, JWT sessions in an HttpOnly cookie, and logout.
- **Professional profiles:** editable headline, bio, skills, experience, education, and projects; profile and banner image uploads; client-generated PDF resume.
- **Network:** suggested people, connection requests, and accept/reject flows.
- **Social feed:** paginated posts with text and optional Cloudinary-hosted images, likes, and comments.
- **Messaging:** REST message history and delivery, with Socket.IO events for new messages; messaging is limited to accepted connections.
- **Notifications:** persisted notifications for connection activity, likes, comments, and messages, with real-time delivery and navigation dots for new messages and notifications.
- **Build With Me:** create collaboration projects, request to join, review requests, and update project status.

## Screenshots

### Home

<img src="./screenshots/proconnect-home-full.png" alt="ProConnect Home" width="800">

### Network

<img src="./screenshots/proconnect-network-full.png" alt="ProConnect Network" width="800">

### Build With Me

<img src="./screenshots/proconnect-build-full.png" alt="ProConnect Build With Me" width="800">

### Messages

<img src="./screenshots/proconnect-messages-full.png" alt="ProConnect Messages" width="800">

### Notifications

<img src="./screenshots/proconnect-notifications-full.png" alt="ProConnect Notifications" width="800">

### Profile

<img src="./screenshots/proconnect-profile-full.png" alt="ProConnect Profile" width="800">

### Resume Download

<img src="./screenshots/proconnect-resume-download-full.png" alt="Downloaded ProConnect resume preview" width="800">

## Database Schema

MongoDB documents use ObjectIds and timestamps. Collection names use Mongoose's default pluralization.

```mermaid
erDiagram
    USER {
        ObjectId id PK
        String name
        String username UK
        String email UK
        String password
        String headline
        String about
        Array skills
        Array experience
        Array education
        Array projects
        String profileImage
        String bannerImage
    }
    POST {
        ObjectId id PK
        ObjectId author FK
        String text
        String image
        Array likes
        Array comments
    }
    COMMENT {
        ObjectId user FK
        String text
    }
    CONNECTION {
        ObjectId id PK
        ObjectId sender FK
        ObjectId receiver FK
        String status
    }
    MESSAGE {
        ObjectId id PK
        ObjectId sender FK
        ObjectId receiver FK
        String text
        Boolean isRead
    }
    NOTIFICATION {
        ObjectId id PK
        ObjectId recipient FK
        ObjectId sender FK
        String type
        String message
        ObjectId relatedPost FK
        Boolean isRead
    }
    TEAM_PROJECT {
        ObjectId id PK
        ObjectId owner FK
        String title
        String description
        Array rolesNeeded
        Array skills
        String status
        Array teamMembers
        Array requests
    }
    JOIN_REQUEST {
        ObjectId user FK
        String message
        String status
    }
    USER ||--o{ POST : authors
    USER }o--o{ POST : likes
    POST ||--o{ COMMENT : embeds
    USER ||--o{ COMMENT : writes
    USER ||--o{ CONNECTION : sends
    USER ||--o{ CONNECTION : receives
    USER ||--o{ MESSAGE : sends
    USER ||--o{ MESSAGE : receives
    USER ||--o{ NOTIFICATION : receives
    USER ||--o{ NOTIFICATION : sends
    POST o|--o{ NOTIFICATION : related_post
    USER ||--o{ TEAM_PROJECT : owns
    USER }o--o{ TEAM_PROJECT : team_member
    TEAM_PROJECT ||--o{ JOIN_REQUEST : embeds
    USER ||--o{ JOIN_REQUEST : requests
```

`COMMENT` and `JOIN_REQUEST` are embedded subdocuments. Connection status is `pending`, `accepted`, or `rejected`; project status is `idea`, `building`, or `launched`.

## API Reference

All endpoints are prefixed with `/api/v1`. Protected endpoints require the JWT `token` HttpOnly cookie.

| Method | Endpoint | Auth | Description |
| --- | --- | :---: | --- |
| `GET` | `/api/v1/health` | No | API health check. |
| `POST` | `/api/v1/auth/signup` | No | Create an account. |
| `POST` | `/api/v1/auth/login` | No | Log in with email and password. |
| `POST` | `/api/v1/auth/google` | No | Sign in with Google OAuth. |
| `POST` | `/api/v1/auth/logout` | No | End the session. |
| `GET` | `/api/v1/auth/me` | Yes | Get the current user's profile. |
| `GET` | `/api/v1/users/suggestions` | Yes | Get connection suggestions. |
| `GET` | `/api/v1/users/:username` | Yes | Get a user profile. |
| `PATCH` | `/api/v1/users/me` | Yes | Update profile and images. |
| `GET` | `/api/v1/posts` | Yes | Get a paginated feed. |
| `POST` | `/api/v1/posts` | Yes | Create a post. |
| `POST` | `/api/v1/posts/:postId/like` | Yes | Toggle a like. |
| `POST` | `/api/v1/posts/:postId/comments` | Yes | Add a comment. |
| `DELETE` | `/api/v1/posts/:postId` | Yes | Delete an owned post. |
| `GET` | `/api/v1/connections` | Yes | List connections and requests. |
| `POST` | `/api/v1/connections/:userId/request` | Yes | Send a connection request. |
| `PATCH` | `/api/v1/connections/:requestId/accept` | Yes | Accept a request. |
| `PATCH` | `/api/v1/connections/:requestId/reject` | Yes | Reject a request. |
| `GET` | `/api/v1/messages/:userId` | Yes | Get messages with a connection. |
| `POST` | `/api/v1/messages/:userId` | Yes | Send a message. |
| `GET` | `/api/v1/notifications` | Yes | List notifications. |
| `PATCH` | `/api/v1/notifications/:notificationId/read` | Yes | Mark a notification as read. |
| `GET` | `/api/v1/team-projects` | Yes | List collaboration projects. |
| `POST` | `/api/v1/team-projects` | Yes | Create a project. |
| `PATCH` | `/api/v1/team-projects/:projectId` | Yes | Update a project. |
| `DELETE` | `/api/v1/team-projects/:projectId` | Yes | Delete a project. |
| `POST` | `/api/v1/team-projects/:projectId/requests` | Yes | Request to join a project. |
| `PATCH` | `/api/v1/team-projects/:projectId/status` | Yes | Update project status. |
| `PATCH` | `/api/v1/team-projects/:projectId/requests/:requestId` | Yes | Review a join request. |

## Environment Variables

Copy `backend/.env.example` to `backend/.env`. Set `MONGO_URI` and a strong `JWT_SECRET`; `CLIENT_URL` should match the frontend origin. Google OAuth is supported: set `GOOGLE_CLIENT_ID` in the backend and the same value as `VITE_GOOGLE_CLIENT_ID` in the frontend to enable sign-in. Cloudinary credentials enable image uploads. Frontend `VITE_` values are public in the built client and must not contain secrets.

## Local Development

Requires Node.js, npm, and MongoDB.

```bash
git clone https://github.com/chetu300/ProConnect.git
cd ProConnect
cp backend/.env.example backend/.env
```

Set `MONGO_URI` and `JWT_SECRET` in `backend/.env`.

Install dependencies:

```bash
cd backend && npm ci
cd ../frontend && npm ci
```

Run the API and frontend in separate terminals:

```bash
cd backend && npm run dev
```

```bash
cd frontend && npm run dev
```

The frontend runs at `http://localhost:5173`; the API health check is at `http://localhost:5001/api/v1/health`.

### Run with Docker Compose

Docker Compose starts MongoDB, the API, and a production-built frontend. Install Docker with the Compose plugin and make sure the Docker daemon is running.

Create the backend environment file and replace the placeholder `JWT_SECRET` with a strong, unique value. Compose supplies the MongoDB URL and frontend origin:

```bash
cp backend/.env.example backend/.env
```

Start the services from the repository root:

```bash
docker compose up --build
```

Open the app at `http://localhost:5173`. Check the API at `http://localhost:5001/api/v1/health`.

MongoDB data persists in the `mongo-data` volume. Stop the services with `docker compose down`; remove the database volume as well with `docker compose down --volumes`.

To enable Google Sign-In in Docker, set `VITE_GOOGLE_CLIENT_ID` in a root `.env` file and the matching `GOOGLE_CLIENT_ID` in `backend/.env`, then rebuild. Set Cloudinary credentials in `backend/.env` to enable image uploads.

## Deployment

The repo includes a Vercel SPA rewrite and Render Blueprint (`render.yaml`).

1. Deploy `frontend/` to Vercel with build command `npm run build` and output directory `dist`.
2. Deploy `render.yaml` to Render. Set `MONGO_URI` and the Vercel origin as `CLIENT_URL`; Render generates `JWT_SECRET`.
3. Set these Vercel production variables, then redeploy:

   | Variable | Value |
   | --- | --- |
   | `VITE_API_URL` | `https://<render-service>.onrender.com/api/v1` |
   | `VITE_SOCKET_URL` | `https://<render-service>.onrender.com` |
   | `VITE_GOOGLE_CLIENT_ID` | Google OAuth client ID (optional) |

Add optional Google and Cloudinary credentials to Render. Allow the Render service to connect to MongoDB. Production cookies require HTTPS; custom frontend/API domains under the same parent domain are recommended.

## Security

Passwords are hashed; JWTs use HttpOnly cookies. Protected routes verify sessions, CORS and rate limits are configured, and image uploads use Cloudinary. Review production security headers before public deployment.

## License

This project is licensed under the [MIT License](./LICENSE).
