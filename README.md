# Memories

A full-stack MERN (MongoDB, Express, React, Node.js) application for sharing and managing memories as posts. Users can create, view, edit, delete, and like posts with images and tags.

## Features

- **Create, Edit, Delete Posts:** Users can add new memories, update existing ones, or remove them.
- **Like Posts:** Users can like posts to show appreciation.
- **Image Upload:** Upload images as part of a memory.
- **Tagging:** Add tags to categorize memories.
- **Responsive UI:** Built with Material-UI for a modern look.

## Project Structure

```
Memories/
├── client/   # React frontend
│   ├── src/
│   │   ├── components/
│   │   │   ├── Posts/      # List and display posts
│   │   │   └── Form/       # Form for creating/editing posts
│   │   ├── actions/        # Redux actions
│   │   ├── reducers/       # Redux reducers
│   │   ├── api/            # Axios API calls
│   │   ├── images/         # App images
│   │   └── App.js          # Main app component
│   └── public/
├── server/   # Node.js/Express backend
│   ├── controllers/        # Route logic
│   ├── models/             # Mongoose models
│   ├── routes/             # API routes
│   └── index.js            # Server entry point
└── README.md
```

## Getting Started

### Prerequisites

- Node.js & npm
- MongoDB (local or Atlas)

### Installation

1. **Clone the repository:**
   ```sh
   git clone <repo-url>
   cd Memories
   ```

2. **Install dependencies:**
   - Frontend:
     ```sh
     cd client
     npm install
     ```
   - Backend:
     ```sh
     cd ../server
     npm install
     ```

3. **Configure MongoDB:**
   - Update the `CONNECTION_URL` in `server/index.js` with your MongoDB URI.

### Running the App

- **Start the backend:**
  ```sh
  cd server
  npm start
  ```
- **Start the frontend:**
  ```sh
  cd ../client
  npm start
  ```
- The frontend runs on `http://localhost:3000` and connects to the backend at `http://localhost:5000`.

## API Endpoints

- `GET /posts` - Fetch all posts
- `POST /posts` - Create a new post
- `GET /posts/:id` - Fetch a single post
- `PATCH /posts/:id` - Update a post
- `DELETE /posts/:id` - Delete a post
- `PATCH /posts/:id/likePost` - Like a post

## Technologies Used

- **Frontend:** React, Redux, Material-UI, Axios
- **Backend:** Node.js, Express, MongoDB, Mongoose
- **Dev Tools:** Nodemon, ESLint (Airbnb style)


