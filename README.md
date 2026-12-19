# Spectra: Social Media Application

A full-stack social media app on the MERN stack. Users can sign up, share posts with images, follow other users, see a timeline, and chat in real time.

## Features

- Register and log in (passwords hashed with bcrypt)
- Create, edit, delete and like posts, with image upload
- Follow and unfollow users, view profiles and a friends list
- Home timeline built from followed users
- Real-time one-to-one messaging and online-user list over Socket.IO
- React front end with Material-UI components

## Tech stack

- **Front end:** React 18, React Router, Material-UI, Axios, socket.io-client
- **API:** Node.js, Express 4, MongoDB with Mongoose, Multer, Helmet, Morgan
- **Real time:** a separate Socket.IO server

## Screenshots

_Screenshots and a short demo video will be added here._

## Project structure

```
SocialMediaAPI/      Express + MongoDB REST API (port 8800)
SocialMediaClient/   React app (port 3000)
socket/              Socket.IO server for chat and presence (port 8900)
```

## Run it locally

Prerequisites: Node.js 18+ and a MongoDB database (local or Atlas free tier).

```bash
git clone https://github.com/MuhammadYaafay/Spectra-Social_Media_Application.git
cd Spectra-Social_Media_Application
```

1. **API**
   ```bash
   cd SocialMediaAPI
   npm install
   cp .env.example .env     # set MONGO_URL to your own database
   npm start
   ```
2. **Socket server** (new terminal)
   ```bash
   cd socket
   npm install
   npm start
   ```
3. **Client** (new terminal)
   ```bash
   cd SocialMediaClient
   npm install
   cp .env.example .env
   npm start
   ```
   Open http://localhost:3000.

## Environment variables

| File | Variable | Purpose |
|---|---|---|
| `SocialMediaAPI/.env` | `MONGO_URL` | Your MongoDB connection string |
| `SocialMediaClient/.env` | `REACT_APP_PUBLIC_FOLDER` | Base URL for images served by the API, for example `http://localhost:8800/images/` |

Real `.env` files are ignored by git. Never commit one.

## API overview

All routes are under `/api`: `auth` (register, login), `users` (update, delete, get, friends, follow, unfollow, online), `posts` (create, update, delete, like, get, timeline, profile posts), `conversations`, `messages`, plus `POST /api/upload` for images.

## Known limitations

This was built as a learning project. Login does not issue tokens or sessions yet, so the API routes are not protected. Adding JWT auth is the obvious next step.

## Project note

Personal project for practising full-stack development and real-time features.
