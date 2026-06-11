# LinkedIn Clone 🚀

A full-stack LinkedIn-inspired professional networking platform built with the MERN Stack. Users can create professional profiles, share posts, connect with other professionals, browse jobs, and communicate through real-time messaging.

---

## ✨ Features

### Authentication & Security
- User Registration and Login
- JWT Authentication (Access & Refresh Tokens)
- Protected Routes
- Secure Password Hashing with bcrypt
- Rate Limiting & Helmet Security Middleware
- XSS & NoSQL Injection Protection

### User Profiles
- Create and Update Profile
- Upload Profile Pictures using Cloudinary
- Professional Bio & Headline
- Skills and Experience Management
- Education Information

### Feed & Posts
- Create Text & Image Posts
- View Real-Time Feed
- Like & Unlike Posts
- Comment on Posts
- Responsive Feed Interface with Loading Skeletons

### Connections
- Send Connection Requests
- Accept or Reject Pending Requests
- View Connected Users

### Jobs
- Browse Job Listings with Filters (Location, Type, Search)
- View Job Details
- Apply for Jobs
- Manage Posted Jobs

### Real-Time Messaging & Notifications
- One-to-One Messaging
- Socket.io Integration for Real-Time Chat
- Instant Message Delivery & Typing Indicators
- Real-Time Notifications for Likes, Comments, and Connection Requests

---

## 💻 Tech Stack

### Frontend
- **React.js** (Functional Components & Custom Hooks)
- **Redux Toolkit** (State Management)
- **React Router DOM** (Routing)
- **Axios** (API Calls)
- **Tailwind CSS** (Styling & Responsive UI)
- **Socket.io-client** (Real-Time Communication)
- **Lucide React** (Icons)

### Backend
- **Node.js & Express.js**
- **MongoDB & Mongoose**
- **Socket.io**
- **Cloudinary** (Image Storage)
- **Nodemailer** (Email Verification & Password Reset)

---

## 📂 Project Structure

```bash
linkedin-clone/
│
├── client/                 # React Frontend
│   ├── public/
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── features/       # Redux slices
│   │   ├── hooks/          # Custom React hooks
│   │   ├── pages/          # Application pages (Feed, Profile, etc.)
│   │   ├── routes/         # Protected and public routes
│   │   ├── services/       # API integration layer
│   │   └── store/          # Redux store configuration
│   └── package.json
│
├── server/                 # Node/Express Backend
│   ├── config/             # Database & Cloudinary config
│   ├── controllers/        # Request handlers
│   ├── middleware/         # Auth & Validation middleware
│   ├── models/             # Mongoose schemas
│   ├── routes/             # API routes
│   ├── sockets/            # Socket.io event handlers
│   ├── utils/              # Helper functions
│   └── server.js           # Entry point
│
└── README.md
```

---

## 🚀 Installation & Setup

### 1. Clone Repository

```bash
git clone https://github.com/your-username/linkedin-clone.git
cd linkedin-clone
```

### 2. Backend Setup

```bash
cd server
npm install
```

Create a `.env` file inside the `server` folder:

```env
# Server
PORT=5000
NODE_ENV=development

# Database
MONGO_URI=your_mongodb_connection_string

# JWT
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=15m

# Frontend URL
CLIENT_URL=http://localhost:5173

# Cloudinary
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

# Email Service (Nodemailer)
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password
```

Start the Backend:

```bash
npm run dev
# Server will run at http://localhost:5000
```

### 3. Frontend Setup

```bash
cd ../client
npm install
```

Create a `.env` file inside the `client` folder:

```env
VITE_API_URL=http://localhost:5000/api
```

Start the Frontend:

```bash
npm run dev
# Client will run at http://localhost:5173
```

---

## 📡 API Endpoints

### Authentication (`/api/auth`)
- `POST /signup` - Register a new user
- `POST /login` - Authenticate user
- `POST /send-verification-email` - Send email verification
- `GET /verify-email/:token` - Verify email
- `POST /forgot-password` - Send password reset link
- `POST /reset-password/:token` - Reset password

### Users (`/api/users`)
- `GET /:id` - Get user profile
- `PUT /:id` - Update user profile
- `POST /upload-image` - Upload profile picture

### Posts (`/api/posts`)
- `GET /` - Get feed posts (paginated)
- `POST /` - Create a new post
- `PUT /:id/like` - Like/Unlike a post
- `POST /:id/comment` - Add a comment
- `DELETE /:id` - Delete a post

### Connections (`/api/connections`)
- `GET /` - Get user's connections
- `GET /pending` - Get pending requests
- `POST /:id/request` - Send connection request
- `PUT /:id/accept` - Accept connection request

### Jobs (`/api/jobs`)
- `GET /` - Get jobs with filters
- `POST /` - Create a job posting
- `POST /:id/apply` - Apply for a job
- `DELETE /:id` - Delete a job posting

### Search (`/api/search`)
- `GET /users` - Search users
- `GET /posts` - Search posts
- `GET /jobs` - Search jobs

### Notifications (`/api/notifications`)
- `GET /` - Get all notifications
- `GET /unread-count` - Get unread count
- `PUT /mark-read` - Mark all as read

---

## 📸 Screenshots

### Home Feed
![Home Feed](./screenshots/homepage.png)

### User Profile
![User Profile](./screenshots/profile.png)

### Connections
![Connections](./screenshots/connection.png)

### Messaging
![Messaging](./screenshots/message.png)

---

## 🔮 Future Enhancements

- Comprehensive User Search & Filtering
- Group Chats & Video Calling
- AI-Based Job Recommendations
- Advanced Analytics Dashboard for Job Posts
- Post Sharing & Reposting System

---

## 📄 License

This project is licensed under the MIT License.

---

⭐ If you found this project useful, consider giving it a star on GitHub.