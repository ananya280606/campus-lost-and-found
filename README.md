# Campus Lost & Found

A full-stack web application that helps students report lost and found items on campus, browse listings, and manage item claims.

## Tech Stack

**Frontend**
- React
- Vite
- Tailwind CSS
- React Router

**Backend**
- Node.js
- Express.js
- MongoDB Atlas
- Mongoose

## Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/) (LTS version recommended)
- npm (comes with Node.js)
- A MongoDB Atlas account
- Git

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/ananya280606/campus-lost-and-found.git
cd campus-lost-and-found
```

### 2. Install frontend dependencies

```bash
cd client
npm install
```

Create a `.env` file inside `client/` and configure:

```env
VITE_API_URL=http://localhost:3000
```

### 3. Install backend dependencies

Open another terminal:

```bash
cd server
npm install
```

Create a `.env` file inside `server/` and configure:

```env
PORT=3000
MONGODB_URI=your_mongodb_connection_string
API_KEY=your_admin_api_key
CLIENT_URL=http://localhost:5173
```

Replace the placeholder values with your own configuration. Never commit `.env` files.

### 4. Run the application

**Start the backend:**

```bash
cd server
npm run dev
```

**Start the frontend in another terminal:**

```bash
cd client
npm run dev
```

Open `http://localhost:5173/` in your browser.

## Project Structure

```text
campus-lost-and-found/
├── client/       # React frontend
├── server/       # Express backend
├── postman/      # API testing collection
├── screenshots/  # Project screenshots
├── .gitignore
└── README.md
```

## Author

Ananya