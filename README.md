# TalentBridge - MERN Stack Job Portal

A comprehensive job portal application built using the MERN (MongoDB, Express.js, React.js, Node.js) stack. TalentBridge connects job seekers and employers through a seamless platform where users can explore job opportunities, apply for positions, and manage hiring processes efficiently.

## Features

- **User Authentication:** Secure authentication using JWT (JSON Web Tokens) with role-based access for Job Seekers and Employers.
- **Job Listings:** Browse and explore available job opportunities stored in MongoDB.
- **Job Application Management:** Job seekers can apply for jobs and track their applications, while employers can manage job postings and review applicants.
- **Employer Dashboard:** Employers can create, update, delete, and manage job postings.
- **Responsive Design:** Optimized user experience across desktop, tablet, and mobile devices.
- **Cloud Image Storage:** Integrated with Cloudinary for secure file and image management.

## Technologies Used

### Frontend
- React.js
- React Router
- Axios
- Bootstrap / CSS

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose

### Authentication & Security
- JWT (JSON Web Tokens)
- Bcrypt Password Hashing
- Cookies

### Other Services
- Cloudinary (File/Image Storage)
- MongoDB Atlas (Database)

## Getting Started

Follow these steps to run the project locally.

## Prerequisites

Make sure you have:

- Node.js installed
- MongoDB Atlas account (or local MongoDB)
- Cloudinary account

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yashmane15/TalentBridge.git
```

### 2. Install Backend Dependencies

```bash
cd TalentBridge
cd backend
npm install
```

### 3. Install Frontend Dependencies

```bash
cd ../frontend
npm install
```

## Environment Variables

Create a `.env` file inside the backend folder.

Add:

```env
PORT=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
CLOUDINARY_CLOUD_NAME=
FRONTEND_URL=
DB_URL=
JWT_SECRET_KEY=
JWT_EXPIRE=
COOKIE_EXPIRE=
NODE_ENV=
```

Replace the values with your own configuration.

## Running the Application

### Start Backend Server

Inside backend folder:

```bash
npm start
```

or

```bash
node server.js
```

### Start Frontend

Inside frontend folder:

```bash
npm run dev
```

Open:

```
http://localhost:5173
```

## Project Structure

```
TalentBridge
│
├── backend
│   ├── controllers
│   ├── database
│   ├── middlewares
│   ├── models
│   ├── routes
│   └── server.js
│
└── frontend
    ├── public
    └── src
```

## Contributing

Contributions are welcome.

Steps:

1. Fork the repository
2. Create a new branch

```bash
git checkout -b feature/NewFeature
```

3. Commit changes

```bash
git commit -m "Added new feature"
```

4. Push changes

```bash
git push origin feature/NewFeature
```

5. Create a Pull Request

## Author

**Yash Mane**

GitHub:
https://github.com/yashmane15


## Project Link

https://github.com/yashmane15/TalentBridge

---

⭐ If you like this project, consider giving it a star.
