# Chat App

A modern, full-stack real-time chat application built with React and Node.js, featuring instant messaging, user authentication, profile management, and real-time notifications.

## 🚀 Features

### Core Functionality

- **Real-time Messaging**: Instant message delivery using Socket.io
- **User Authentication**: Secure signup, login, and logout with JWT-based authentication
- **Profile Management**: Update profile pictures with Cloudinary integration
- **Contact Management**: View all users and chat history
- **Image Sharing**: Send and receive images in conversations
- **Online Status**: See which users are currently online
- **Message History**: Persistent message storage with MongoDB

### User Experience

- **Modern UI**: Beautiful, responsive design with Tailwind CSS and DaisyUI
- **Sound Effects**: Keyboard typing sounds and notification alerts (toggleable)
- **Optimistic Updates**: Instant UI feedback for better user experience
- **Loading States**: Skeleton loaders and loading indicators
- **Toast Notifications**: User-friendly error and success messages

### Security & Performance

- **Rate Limiting**: Arcjet protection against abuse
- **Secure Cookies**: HttpOnly, SameSite cookies for JWT tokens
- **Password Hashing**: bcryptjs for secure password storage
- **Email Verification**: Welcome emails sent via Resend
- **CORS Protection**: Configured for secure cross-origin requests

## 📁 Project Structure

```
chat-app/
├── Backend/
│   ├── src/
│   │   ├── controllers/        # Request handlers
│   │   │   ├── auth.controller.js
│   │   │   └── message.controller.js
│   │   ├── emails/             # Email templates and handlers
│   │   │   ├── emailHandlers.js
│   │   │   └── emailTemplate.js
│   │   ├── lib/                # Utility libraries
│   │   │   ├── arcjet.js       # Rate limiting
│   │   │   ├── cloudinary.js   # Image upload service
│   │   │   ├── db.js           # MongoDB connection
│   │   │   ├── env.js          # Environment variables
│   │   │   ├── resend.js       # Email service
│   │   │   ├── socket.js       # Socket.io setup
│   │   │   └── utils.js        # Helper functions
│   │   ├── middleware/         # Express middleware
│   │   │   ├── arcjet.middleware.js
│   │   │   ├── auth.middleware.js
│   │   │   └── socket.auth.middleware.js
│   │   ├── models/             # Mongoose schemas
│   │   │   ├── Message.js
│   │   │   └── user.model.js
│   │   ├── routes/             # API routes
│   │   │   ├── auth.route.js
│   │   │   └── messages.route.js
│   │   └── server.js           # Express server entry point
│   ├── package.json
│   └── package-lock.json
├── Frontend/
│   ├── public/
│   │   ├── sounds/             # Sound effects
│   │   └── images/             # Static assets
│   ├── src/
│   │   ├── components/         # React components
│   │   │   ├── ActiveTabSwitch.jsx
│   │   │   ├── BorderAnimatedContainer.jsx
│   │   │   ├── ChatContainer.jsx
│   │   │   ├── ChatHeader.jsx
│   │   │   ├── ChatsList.jsx
│   │   │   ├── ContactList.jsx
│   │   │   ├── MessageInput.jsx
│   │   │   ├── MessagesLoadingSkeleton.jsx
│   │   │   ├── NoChatHistoryPlaceholder.jsx
│   │   │   ├── NoChatsFound.jsx
│   │   │   ├── NoConversationPlaceholder.jsx
│   │   │   ├── PageLoader.jsx
│   │   │   ├── ProfileHeader.jsx
│   │   │   └── UsersLoadingSkeleton.jsx
│   │   ├── hooks/              # Custom React hooks
│   │   │   └── useKeyboardSound.js
│   │   ├── lib/                # Frontend utilities
│   │   │   └── axios.js        # HTTP client configuration
│   │   ├── pages/              # Page components
│   │   │   ├── ChatPage.jsx
│   │   │   ├── LoginPage.jsx
│   │   │   └── SignUpPage.jsx
│   │   ├── store/              # Zustand state management
│   │   │   ├── useAuthStore.js
│   │   │   └── useChatStore.js
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── postcss.config.js
├── package.json                # Root package.json
└── README.md
```

## 🛠️ Tech Stack

### Backend

- **Node.js** (v20+)
- **Express.js** - Web framework
- **Socket.io** - Real-time communication
- **MongoDB** with **Mongoose** - Database
- **JWT** - Authentication
- **bcryptjs** - Password hashing
- **Cloudinary** - Image storage
- **Resend** - Email service
- **Arcjet** - Rate limiting and security
- **Cookie-parser** - Cookie management
- **CORS** - Cross-origin resource sharing

### Frontend

- **React 19** - UI library
- **Vite** - Build tool
- **React Router** - Navigation
- **Zustand** - State management
- **Socket.io Client** - Real-time communication
- **Axios** - HTTP client
- **Tailwind CSS** - Styling
- **DaisyUI** - UI components
- **Lucide React** - Icons
- **React Hot Toast** - Notifications

## 📋 Prerequisites

- Node.js >= 20.0.0
- MongoDB database (local or cloud)
- Cloudinary account (for image uploads)
- Resend account (for email service)
- Arcjet account (for rate limiting)

## 🔧 Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/ahmedhamdinooo/chat-app.git
   cd chat-app
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

   This will install dependencies for both Backend and Frontend.

3. **Set up environment variables**

   Create a `.env` file in the `Backend` directory:

   ```env
   PORT=3000
   NODE_ENV=development
   MONGO_URL=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   CLIENT_URL=http://localhost:5173

   # Cloudinary
   CLOUD_NAME=your_cloudinary_cloud_name
   API_KEY=your_cloudinary_api_key
   API_SECRET=your_cloudinary_api_secret

   # Resend
   RESEND_API_KEY=your_resend_api_key
   EMAIL_FROM=your_email@domain.com
   EMAIL_FROM_NAME=Chat App

   # Arcjet
   ARCJET_KEY=your_arcjet_key
   ARCJET_ENV=development
   ```

4. **Start the development servers**

   **Option 1: Run separately**

   ```bash
   # Terminal 1 - Backend
   cd Backend
   npm run dev

   # Terminal 2 - Frontend
   cd Frontend
   npm run dev
   ```

   **Option 2: Use concurrently (if configured)**

   ```bash
   npm run dev
   ```

## 🚀 Deployment

### Build for Production

```bash
npm run build
```

This command will:

1. Install dependencies for both Backend and Frontend
2. Build the Frontend for production

### Start Production Server

```bash
npm start
```

The production server will:

- Serve the built Frontend from the Backend server
- Run on the port specified in `PORT` environment variable (default: 3000)

### Environment Variables for Production

Make sure to update your production `.env` file:

- Set `NODE_ENV=production`
- Update `CLIENT_URL` to your production domain
- Set `ARCJET_ENV=production`
- Ensure all API keys and secrets are set correctly

## 📡 API Endpoints

### Authentication Routes (`/api/auth`)

- `POST /api/auth/signup` - Create a new user account
- `POST /api/auth/login` - Login with email and password
- `POST /api/auth/logout` - Logout current user
- `PUT /api/auth/update-profile` - Update user profile (requires authentication)
- `GET /api/auth/check` - Check authentication status (requires authentication)

### Message Routes (`/api/messages`)

- `GET /api/messages/contacts` - Get all users (requires authentication)
- `GET /api/messages/chats` - Get chat partners (requires authentication)
- `GET /api/messages/:id` - Get messages with a specific user (requires authentication)
- `POST /api/messages/send/:id` - Send a message to a user (requires authentication)

## 🔐 Authentication

The application uses JWT tokens stored in HttpOnly cookies for authentication. The token expires after 7 days.

### Security Features

- Passwords are hashed using bcryptjs
- JWT tokens are stored in secure, HttpOnly cookies
- SameSite cookie policy prevents CSRF attacks
- Rate limiting via Arcjet protects against abuse
- CORS is configured to allow only trusted origins

## 💬 Real-time Features

### Socket.io Events

**Client → Server:**

- Connection automatically authenticated via middleware

**Server → Client:**

- `getOnlineUsers` - List of currently online user IDs
- `newMessage` - New message received

## 🎨 UI Features

- **Responsive Design**: Works on desktop and mobile devices
- **Dark Theme**: Modern dark UI with gradient backgrounds
- **Animated Borders**: Eye-catching border animations
- **Loading States**: Skeleton loaders for better UX
- **Sound Effects**:
  - Keyboard typing sounds (4 variations)
  - Mouse click sounds
  - Notification alerts
  - Toggleable sound settings

## 📝 Data Models

### User Model

```javascript
{
  email: String (unique, required),
  fullName: String (required),
  password: String (required, min 6 characters),
  profilepic: String (default: ""),
  timestamps: true
}
```

### Message Model

```javascript
{
  senderId: ObjectId (ref: User, required),
  receiverId: ObjectId (ref: User, required),
  text: String (max 2000 characters),
  image: String,
  timestamps: true
}
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

ISC

## 👤 Author

[ahmedhamdy](https://github.com/ahmedhamdinooo)

## 🔗 Links

- **Repository**: [https://github.com/ahmedhamdinooo/chat-app](https://github.com/ahmedhamdinooo/chat-app)
- **Issues**: [https://github.com/ahmedhamdinooo/chat-app/issues](https://github.com/ahmedhamdinooo/chat-app/issues)

## 📌 Notes

- The application requires Node.js version 20.0.0 or higher
- Make sure MongoDB is running before starting the server
- All API endpoints (except signup/login) require authentication
- Image uploads are limited to 5MB (configured in server.js)
- Messages have a maximum text length of 2000 characters
