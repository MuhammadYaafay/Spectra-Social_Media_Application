# Spectra Social Media Application

A full-stack social media application built with the MERN stack (MongoDB, Express.js, React, Node.js) featuring real-time messaging, post sharing, and user interactions.

## 🌟 Features

- User authentication (register/login)
- Create, edit, and delete posts
- Like and comment on posts
- Follow/Unfollow users
- Real-time messaging using Socket.IO
- Image uploads
- Responsive design with Material-UI
- Secure authentication with JWT

## 🏗️ Project Structure

```
Spectra-Social_Media_Application/
├── SocialMediaAPI/           # Backend API server
│   ├── models/              # MongoDB models
│   ├── routes/              # API routes
│   ├── uploads/             # Uploaded images
│   ├── .env                 # Environment variables
│   ├── index.js             # Main server file
│   └── package.json
│
├── SocialMediaClient/        # Frontend React application
│   ├── public/              # Static files
│   ├── src/
│   │   ├── components/      # Reusable components
│   │   ├── context/         # React context
│   │   ├── pages/           # Page components
│   │   └── App.js           # Main App component
│   └── package.json
│
└── socket/                  # Socket.IO server for real-time features
    └── index.js            # Socket server implementation
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- MongoDB Atlas account or local MongoDB instance

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd SocialMediaAPI
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the `SocialMediaAPI` directory with the following variables:
   ```
   MONGO_URL=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   PORT=8800
   ```

4. Start the backend server:
   ```bash
   npm start
   ```
   The API will be available at `http://localhost:8800`

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd SocialMediaClient
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the `SocialMediaClient` directory:
   ```
   REACT_APP_API_URL=http://localhost:8800/api
   ```

4. Start the development server:
   ```bash
   npm start
   ```
   The application will be available at `http://localhost:3000`

### Socket Server Setup

1. Navigate to the socket directory:
   ```bash
   cd socket
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the socket server:
   ```bash
   npm start
   ```
   The socket server will run on port 8900

## 🛠️ Technologies Used

### Backend
- Node.js & Express.js
- MongoDB with Mongoose
- JWT for authentication
- Multer for file uploads
- Socket.IO for real-time features

### Frontend
- React.js
- React Router for navigation
- Material-UI for UI components
- Axios for API requests
- Socket.IO client for real-time updates
- TimeAgo for relative timestamps

## 📝 API Endpoints

### Auth
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - User login

### Users
- `GET /api/users` - Get all users
- `GET /api/users/:id` - Get a specific user
- `PUT /api/users/:id` - Update user
- `PUT /api/users/:id/follow` - Follow a user
- `PUT /api/users/:id/unfollow` - Unfollow a user

### Posts
- `GET /api/posts` - Get all posts
- `GET /api/posts/:id` - Get a specific post
- `POST /api/posts` - Create a new post
- `PUT /api/posts/:id` - Update a post
- `DELETE /api/posts/:id` - Delete a post
- `PUT /api/posts/:id/like` - Like/Unlike a post

### Messages
- `GET /api/messages/:conversationId` - Get messages in a conversation
- `POST /api/messages` - Send a message

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Material-UI for the awesome UI components
- Socket.IO for real-time functionality
- All the open-source libraries that made this project possible
