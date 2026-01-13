# Sleepy App

A simple person names CRUD application built with Node.js, Express, MongoDB, and Mongoose.

## Features

- Add new person names
- Edit existing names
- Delete names
- View list of all names
- Single-page interface with form and list

## Prerequisites

- Node.js (v14 or higher)
- MongoDB installed locally (for development)

## Local Development Setup

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Configure environment variables**
   
   Copy `.env.example` to `.env`:
   ```bash
   copy .env.example .env
   ```
   
   The default `.env` settings:
   ```
   MONGODB_URI=mongodb://localhost:27017/sleepy-app
   NODE_ENV=development
   PORT=3000
   ```

3. **Start MongoDB**
   
   Make sure MongoDB is running on your local machine:
   ```bash
   mongod
   ```

4. **Run the application**
   
   For development with auto-restart:
   ```bash
   npm run dev
   ```
   
   For production:
   ```bash
   npm start
   ```

5. **Access the application**
   
   Open your browser and navigate to:
   ```
   http://localhost:3000
   ```

## Railway Deployment

1. **Add MongoDB service**
   
   In your Railway project:
   - Click "New" → "Database" → "Add MongoDB"
   - Railway will provision a MongoDB instance and provide connection details

2. **Set environment variables**
   
   In Railway project settings, add the following environment variables:
   ```
   MONGODB_URI=<Railway MongoDB connection string>
   NODE_ENV=production
   ```
   
   Note: Railway automatically sets the `PORT` variable, so you don't need to configure it.

3. **Deploy**
   
   Connect your GitHub repository to Railway or use Railway CLI:
   ```bash
   railway up
   ```

## Project Structure

```
sleepy-app/
├── models/
│   └── Person.js          # Mongoose schema for Person
├── public/
│   └── index.html         # Frontend HTML with form and list
├── .env                   # Environment variables (not in version control)
├── .env.example           # Environment variables template
├── .gitignore             # Git ignore file
├── package.json           # Project dependencies and scripts
├── server.js              # Express server and API routes
└── README.md              # This file
```

## API Endpoints

- `GET /api/persons` - Get all persons
- `POST /api/persons` - Create a new person
- `PUT /api/persons/:id` - Update a person by ID
- `DELETE /api/persons/:id` - Delete a person by ID

## Technologies Used

- **Node.js** - JavaScript runtime
- **Express** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **dotenv** - Environment variable management
