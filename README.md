# TinDev

TinDev is a Tinder-inspired application for developers. It allows developers to register with their GitHub account and swipe through other developers — liking or disliking them. When two developers mutually like each other, a real-time **match** notification is sent to both using WebSockets.

## Features

- Register a developer using their GitHub username (name, bio, and avatar are fetched automatically from the GitHub API)
- Browse other developers in a card-stack view
- Like or dislike developers
- Real-time match notifications via Socket.IO

## Tech Stack

### Backend
- **Node.js** with **Express** – REST API
- **MongoDB** with **Mongoose** – data persistence
- **Socket.IO** – real-time bidirectional event communication
- **Axios** – HTTP client for the GitHub API

### Frontend (Web)
- **React** – single-page application
- **React Router DOM** – client-side routing
- **Axios** – HTTP requests to the backend API
- **Socket.IO Client** – real-time match notifications

### Mobile
- **React Native** – cross-platform mobile application
- **React Navigation** – screen navigation
- **Axios** – HTTP requests to the backend API
- **Socket.IO Client** – real-time match notifications

## Project Structure

```
TinDev/
├── backend/      # Node.js + Express REST API
├── frontend/     # React web application
└── mobile/       # React Native mobile application
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/)
- [MongoDB](https://www.mongodb.com/) (local or cloud instance, e.g. MongoDB Atlas)

### Backend

```bash
cd backend
npm install
# Set your MongoDB connection string in source/server.js
npm run dev
```

The API will be available at `http://localhost:3333`.

### Frontend

```bash
cd frontend
npm install
npm start
```

The web app will be available at `http://localhost:3000`.

### Mobile

```bash
cd mobile
npm install
# Update the API base URL in src/services/api.js to your machine's local IP
npx react-native run-android   # or run-ios
```

## API Endpoints

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/devs` | List developers (excludes already liked/disliked) |
| POST | `/devs` | Register a developer by GitHub username |
| POST | `/devs/:devId/likes` | Like a developer |
| POST | `/devs/:devId/dislikes` | Dislike a developer |

The `user` header must be included in all requests with the logged-in developer's MongoDB `_id`.

## License

This project is licensed under the MIT License.
