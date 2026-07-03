# 🏡 Nestora

A full-stack **Airbnb-inspired** accommodation booking platform built with the **MERN stack** (MongoDB, Express, React, Node.js). Users can browse listings, search by location, view detailed property pages, book stays, and manage their own listings.

---

## ✨ Features

- 🔐 **User Authentication** — Secure signup/login with JWT-based auth and HTTP-only cookies
- 🏠 **Property Listings** — Create, view, update, and delete rental listings
- 🔍 **Search** — Find listings by city, landmark, or category
- 📸 **Image Uploads** — Property images hosted via Cloudinary
- 📅 **Bookings** — Book a stay and view your booking history
- 📋 **My Listings** — Manage listings you've added as a host
- 👤 **User Profiles** — View and manage your account details

---

## 🛠️ Tech Stack

**Frontend**
- React (Vite)
- React Router DOM
- Tailwind CSS
- Axios
- React Toastify (notifications)
- Context API (state management)

**Backend**
- Node.js
- Express.js
- MongoDB with Mongoose
- JWT (JSON Web Tokens) for authentication
- Cloudinary (image storage)
- bcrypt (password hashing)
- Cookie-parser & CORS

**Dev Tools**
- Nodemon
- Git & GitHub

---

## 📁 Project Structure

```
Nestora/
├── backend/
│   ├── config/          # DB and Cloudinary configuration
│   ├── controllers/     # Route logic (auth, listings, bookings)
│   ├── middleware/      # Auth middleware, error handling
│   ├── model/           # Mongoose schemas (User, Listing, Booking)
│   ├── routes/          # API route definitions
│   ├── index.js         # App entry point
│   └── .env              # Environment variables (not committed)
│
└── frontend/
    ├── src/
    │   ├── Component/    # Reusable UI components
    │   ├── Context/      # Global state (Auth, Listing, Booking, User)
    │   ├── pages/         # Page-level views (Home, Login, SignUp, etc.)
    │   ├── assets/         # Images, logos
    │   ├── App.jsx
    │   └── main.jsx
    ├── index.html
    └── vite.config.js
```

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- npm (comes with Node.js)
- A [MongoDB Atlas](https://www.mongodb.com/atlas) account (free tier works)
- A [Cloudinary](https://cloudinary.com/) account (free tier works)

### 1. Clone the repository

```bash
git clone https://github.com/mtsssrinivas/Nestora.git
cd Nestora
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend/` folder with the following variables:

```env
PORT = 8000
MONGODB_URL = "your_mongodb_connection_string"
JWT_SECRET = "your_jwt_secret_key"
NODE_ENVIRONMENT = "development"
CLOUDINARY_CLOUD_NAME = "your_cloudinary_cloud_name"
CLOUDINARY_API_KEY = "your_cloudinary_api_key"
CLOUDINARY_API_SECRET = "your_cloudinary_api_secret"
```

> ⚠️ **Never commit your `.env` file.** It's already excluded via `.gitignore`.

Start the backend server:

```bash
npm run dev
```

The backend will run on `http://localhost:8000` (or your configured `PORT`).

### 3. Frontend Setup

Open a new terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend will start on `http://localhost:5173` (Vite's default port).

Visit that URL in your browser to use the app.

---

## 🔑 Environment Variables Reference

| Variable | Description |
|---|---|
| `PORT` | Port the backend server runs on |
| `MONGODB_URL` | MongoDB Atlas connection string |
| `JWT_SECRET` | Secret key used to sign JWT tokens |
| `NODE_ENVIRONMENT` | `development` or `production` |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary account cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |

---

## 📡 API Overview

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/signup` | Register a new user |
| `POST` | `/api/auth/login` | Log in a user |
| `POST` | `/api/listing/add` | Create a new listing |
| `GET` | `/api/listing/get` | Get all listings |
| `GET` | `/api/listing/findlistingbyid/:id` | Get a single listing by ID |
| `GET` | `/api/listing/search?query=` | Search listings |

*(Exact routes may vary based on your `routes/` implementation — update this table to match your actual API.)*

---

## 🗺️ Roadmap / Ideas for Future Improvements

- [ ] Add payment integration (Stripe/Razorpay)
- [ ] Add reviews and ratings for listings
- [ ] Add map-based search (Google Maps / Mapbox)
- [ ] Deploy to production (Render/Vercel + MongoDB Atlas)
- [ ] Add email verification on signup
- [ ] Add wishlist/favorites feature

---

## 🤝 Contributing

This is currently a personal learning project. Suggestions and feedback are welcome via Issues or Pull Requests.

---

## 📄 License

This project is for educational purposes. Feel free to fork and build on it.

---

## 👤 Author

**Sampath Srinivas**
[GitHub](https://github.com/mtsssrinivas)
