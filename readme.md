# VideoTube Backend

A complete RESTful backend for a video-sharing platform (YouTube-style), built with Node.js, Express, and MongoDB. It handles everything you'd expect from a real video platform's API layer: user authentication, video uploads, comments, likes, subscriptions, playlists, community posts (tweets), and channel dashboards.

- [Model link](https://app.eraser.io/workspace/YtPqZ1VogxGy1jzIDkzj?origin=share)

## Features

- **Authentication & Users**
  - Register/login with hashed passwords (bcrypt)
  - JWT-based access & refresh token auth (with token refresh endpoint)
  - Avatar & cover image upload (Cloudinary)
  - Update account details and password
  - Channel profile (subscriber counts, subscription status)
  - Watch history tracking

- **Videos**
  - Upload video files + thumbnails (Multer + Cloudinary)
  - Get, update, delete, and paginate videos
  - Toggle publish/unpublish status

- **Engagement**
  - Comments on videos (CRUD)
  - Likes for videos, comments, and tweets (toggle-based)
  - Subscriptions between users/channels

- **Community & Organization**
  - Tweets (short text posts per user)
  - Playlists (create, update, delete, add/remove videos)
  - Channel dashboard (aggregate stats: views, subscribers, videos, likes)

- **Misc**
  - Healthcheck endpoint
  - Centralized error handling and standardized API responses
  - Request logging via Morgan

## Tech Stack

| Layer            | Technology                          |
|-------------------|--------------------------------------|
| Runtime           | Node.js (>=18)                       |
| Framework         | Express.js                           |
| Database          | MongoDB with Mongoose                |
| Authentication    | JWT (access + refresh tokens), bcrypt|
| File Storage      | Cloudinary                           |
| File Uploads      | Multer                               |
| Pagination        | mongoose-aggregate-paginate-v2       |
| Logging           | Morgan                               |
| Dev Tools         | Nodemon, Prettier                    |

## Project Structure

```
src/
├── controllers/        # Request handlers / business logic
│   ├── user.controller.js
│   ├── video.controller.js
│   ├── comment.controller.js
│   ├── like.controller.js
│   ├── subscription.controller.js
│   ├── playlist.controller.js
│   ├── tweet.controller.js
│   ├── dashboard.controller.js
│   └── healthcheck.controller.js
├── models/              # Mongoose schemas
│   ├── user.model.js
│   ├── video.model.js
│   ├── comment.model.js
│   ├── like.model.js
│   ├── subscription.model.js
│   ├── playlist.model.js
│   └── tweet.model.js
├── routes/              # API route definitions
├── middlewares/         # Auth (JWT) and file upload (Multer) middleware
├── db/                  # MongoDB connection setup
├── utils/               # ApiError, ApiResponse, asyncHandler, Cloudinary helper
├── app.js               # Express app configuration
├── constants.js         # App-wide constants (DB name, etc.)
└── index.js             # Entry point
```

## Getting Started

### Prerequisites

- Node.js >= 18
- A MongoDB database (e.g. MongoDB Atlas)
- A Cloudinary account (for media storage)

### Installation

```bash
git clone https://github.com/<your-username>/backend-project.git
cd backend-project
npm install
```

### Environment Variables

Create a `.env` file in the root directory based on `.env.sample`:

```env
PORT=3000
MONGODB_URL=mongodb+srv://your_username:your_password@your_cluster_url
CORS_ORIGIN=*

ACCESS_TOKEN_SECRET=your_access_token_secret
ACCESS_TOKEN_EXPIRY=1d
REFRESH_TOKEN_SECRET=your_refresh_token_secret
REFRESH_TOKEN_EXPIRY=10d

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

### Running the Server

```bash
# Development (with auto-reload)
npm run dev

# Production
npm start
```

The server will start on `http://localhost:<PORT>`.

## API Overview

All routes are prefixed with `/api/v1`.

| Resource        | Base Route              | Description                                  |
|------------------|--------------------------|------------------------------------------------|
| Users            | `/users`                 | Register, login, logout, profile, watch history |
| Videos           | `/video`                 | Upload, fetch, update, delete, publish videos   |
| Comments         | `/comment/:videoId`      | Add, update, delete video comments              |
| Likes            | `/likes`                 | Toggle likes on videos, comments, and tweets    |
| Subscriptions    | `/subscriptions`         | Subscribe/unsubscribe, view subscribers         |
| Playlists        | `/playlist`              | Create and manage playlists                     |
| Tweets           | `/tweet`                 | Create and manage user posts                    |
| Dashboard        | `/dashboard`             | Channel stats and video list                    |
| Healthcheck      | `/healthcheck`           | Server status check                             |

### Example: Auth Flow

```
POST /api/v1/users/register   → create account (with avatar + cover image)
POST /api/v1/users/login       → returns access & refresh tokens
POST /api/v1/users/refresh-token → get a new access token
POST /api/v1/users/logout      → invalidate refresh token
```

Most routes beyond authentication require a valid access token, sent via cookies or the `Authorization` header.

## Scripts

| Command       | Description                          |
|----------------|----------------------------------------|
| `npm run dev`  | Start server with Nodemon (auto-reload)|
| `npm start`    | Start server in production mode        |

## License

ISC
