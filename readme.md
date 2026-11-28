# MongoDB Chat Application

A simple CRUD-based chat application built using **Node.js, Express.js, MongoDB, Mongoose, and EJS**.

This project demonstrates how to build a server-side web application with MongoDB, perform CRUD operations, and render dynamic pages using EJS.

## Features

- **View Chats:** Display all chat messages stored in MongoDB.
- **Create Chats:** Add new chat messages with sender, receiver, and message details.
- **Edit Chats:** Update existing chat messages.
- **Delete Chats:** Remove chat messages from the database.
- **Database Initialization:** Populate MongoDB with fictional sample data for testing.

## Tech Stack

| Technology      | Purpose                              |
| --------------- | ------------------------------------ |
| Node.js         | JavaScript runtime                   |
| Express.js      | Backend web framework                |
| MongoDB         | NoSQL database                       |
| Mongoose        | MongoDB object modeling              |
| EJS             | Server-side templating               |
| Method-Override | Support PUT and DELETE form requests |
| HTML / CSS      | Frontend structure and styling       |

## Project Structure

```text
mongodb-chat-app/
│
├── models/
│   └── chat.js
│
├── views/
│   ├── index.ejs
│   ├── newChat.ejs
│   └── edit.ejs
│
├── public/
│
├── app.js
├── init.js
├── package.json
├── package-lock.json
└── README.md
```

## Installation & Setup

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd mongodb-chat-app
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start MongoDB

Make sure your local MongoDB server is running.

### 4. Initialize the database

Run the initialization script to insert fictional chat records:

```bash
node init.js
```

### 5. Start the application

```bash
node app.js
```

### 6. Open in your browser

```text
http://localhost:8080
```

## Application Routes

| Method | Route             | Description           |
| ------ | ----------------- | --------------------- |
| GET    | `/`               | Home page             |
| GET    | `/chats`          | Display all chats     |
| GET    | `/chats/newchat`  | Display new chat form |
| POST   | `/chats`          | Create a new chat     |
| GET    | `/chats/:id/edit` | Display edit form     |
| PUT    | `/chats/:id`      | Update a chat         |
| DELETE | `/chats/:id`      | Delete a chat         |

## Database Model

Each chat document follows this Mongoose schema:

```javascript
{
    from: String,
    to: String,
    msg: String,
    created_at: Date
}
```

MongoDB automatically generates a unique `_id` for each document.

## Learning Outcomes

Through this project, I practiced:

- Building RESTful routes using Express.js.
- Connecting Node.js applications with MongoDB.
- Creating schemas and models using Mongoose.
- Performing Create, Read, Update, and Delete operations.
- Handling HTML form submissions.
- Using method-override for PUT and DELETE requests.
- Rendering dynamic data using EJS.
- Initializing a database with sample data for testing.

## Future Improvements

- Implement user authentication and authorization.
- Add individual chat conversations.
- Improve input validation and error handling.
- Add timestamps and message sorting.
- Deploy the application.

---

**Author:** Muhammad Faizan Fareed

**Project:** MongoDB Chat Application
