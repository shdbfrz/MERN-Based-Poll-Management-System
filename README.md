# MERN-Based Poll Management System

A full-stack polling application built with the **MERN Stack (MongoDB, Express.js, React, and Node.js)**. The application enables users to create, manage, share, and vote on polls through a clean and responsive interface. It includes secure authentication, real-time vote aggregation, and dynamic poll management.

---

## Features

- User authentication using JWT
- Create and manage custom polls
- Add multiple voting options
- Vote on public polls
- View live poll results with charts
- Delete owned polls
- Share polls with others
- Add new options to existing polls
- Responsive user interface

---

## User Stories

- Authenticated users can create and manage polls.
- Authenticated users can access their previously created polls.
- Authenticated users can share polls with others.
- Authenticated users can view aggregated voting results.
- Authenticated users can delete their own polls.
- Users can create polls with multiple voting options.
- Both authenticated and guest users can vote on public polls.
- Poll results are displayed using interactive charts.
- Poll owners can add new voting options whenever needed.

---

## Tech Stack

### Frontend
- React
- HTML5
- CSS3
- JavaScript

### Backend
- Node.js
- Express.js

### Database
- MongoDB
- Mongoose

### Authentication
- JSON Web Token (JWT)
- bcrypt

### Charts
- Chart.js

---

## Project Structure

```text
MERN-Based-Poll-Management-System
│
├── client/
│   ├── public/
│   └── src/
│
├── server/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── config/
│   └── server.js
│
├── README.md
└── package.json
```

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/shdbfrz/MERN-Based-Poll-Management-System.git

cd MERN-Based-Poll-Management-System
```

---

### 2. Install Dependencies

Install backend dependencies

```bash
cd server
npm install
```

Install frontend dependencies

```bash
cd ../client
npm install
```

---

### 3. Configure Environment Variables

Create a **.env** file inside the **server** directory.

```env
PORT=4000
DATABASE=mongodb://localhost/<DATABASE_NAME>
SECRET=ThisIsATemporarySecretKey
```

Replace `<DATABASE_NAME>` with your MongoDB database name.

---

### 4. Start MongoDB

Make sure your local MongoDB server is running.

---

### 5. Run the Backend

```bash
cd server
npm start
```

---

### 6. Run the Frontend

Open a new terminal.

```bash
cd client
npm start
```

---

### 7. Open the Application

```
http://localhost:3000
```

---

## Application Workflow

1. Register or log in to your account.
2. Create a new poll with multiple voting options.
3. Share the poll with others.
4. Users can cast their votes.
5. View poll statistics and live results.
6. Edit or delete your own polls anytime.

---

## Future Improvements

- OAuth authentication (Google/GitHub)
- Email notifications
- Poll expiration dates
- Anonymous voting
- Search and filter polls
- Real-time updates using Socket.IO
- Dark mode
- Admin dashboard

---

## License

This project is developed for educational and portfolio purposes.

---

## Author

**Shadab Firoz**

- GitHub: https://github.com/shdbfrz
- LinkedIn: https://www.linkedin.com/in/shadab-firoz-38031a30b/
