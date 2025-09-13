# MeZoom - Video Conferencing Application

A modern video conferencing web application built with React, Node.js, WebRTC, and Socket.IO, similar to Google Meet or Zoom.

## Features

- 🎥 **Real-time Video & Audio** - WebRTC peer-to-peer communication
- 💬 **Live Chat** - Real-time messaging during meetings
- 🔗 **Easy Meeting Creation** - Generate unique meeting links
- 👥 **Guest Access** - Join meetings without registration
- 🎛️ **Meeting Controls** - Mute/unmute, video toggle, leave meeting
- 📱 **Responsive Design** - Works on desktop and mobile devices

## Tech Stack

### Frontend
- React.js
- TailwindCSS
- Socket.IO Client
- WebRTC APIs

### Backend
- Node.js
- Express.js
- Socket.IO
- PostgreSQL/MySQL
- JWT Authentication

## Quick Start

### Prerequisites
- Node.js (v16 or higher)
- PostgreSQL or MySQL database
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd mezoom
   ```

2. **Install dependencies**
   ```bash
   npm run install-all
   ```

3. **Set up environment variables**
   
   Create `.env` files in both `server/` and `client/` directories:
   
   **server/.env:**
   ```env
   PORT=5000
   DB_HOST=localhost
   DB_PORT=5432
   DB_NAME=mezoom
   DB_USER=your_username
   DB_PASSWORD=your_password
   JWT_SECRET=your_jwt_secret_key
   NODE_ENV=development
   ```
   
   **client/.env:**
   ```env
   REACT_APP_SERVER_URL=http://localhost:5000
   REACT_APP_SOCKET_URL=http://localhost:5000
   ```

4. **Set up the database**
   ```bash
   cd server
   npm run db:setup
   ```

5. **Start the application**
   ```bash
   npm run dev
   ```

   This will start both the backend server (port 5000) and frontend client (port 3000).

6. **Open your browser**
   Navigate to `http://localhost:3000`

## Usage

### Creating a Meeting
1. Click "Create Meeting" on the homepage
2. Copy the generated meeting link
3. Share the link with participants

### Joining a Meeting
1. Click "Join Meeting" on the homepage
2. Enter the meeting ID or paste the meeting link
3. Allow camera and microphone permissions
4. Start video conferencing!

## API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user

### Meetings
- `POST /api/meetings/create` - Create a new meeting
- `GET /api/meetings/:id` - Get meeting details
- `POST /api/meetings/:id/join` - Join a meeting

### Chat
- WebSocket events for real-time chat
- `message` - Send a chat message
- `join-room` - Join meeting chat room
- `leave-room` - Leave meeting chat room

## Development

### Project Structure
```
mezoom/
├── client/                 # React frontend
│   ├── public/
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── pages/         # Page components
│   │   ├── hooks/         # Custom hooks
│   │   ├── services/      # API services
│   │   └── utils/         # Utility functions
│   └── package.json
├── server/                 # Node.js backend
│   ├── controllers/       # Route controllers
│   ├── models/           # Database models
│   ├── routes/           # API routes
│   ├── middleware/       # Custom middleware
│   ├── services/         # Business logic
│   └── package.json
└── package.json          # Root package.json
```

### Available Scripts

- `npm run dev` - Start both client and server in development mode
- `npm run server` - Start only the backend server
- `npm run client` - Start only the frontend client
- `npm run build` - Build the frontend for production
- `npm run install-all` - Install dependencies for all packages

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

If you encounter any issues or have questions, please open an issue on GitHub or contact the development team.

---

Built with ❤️ by the MeZoom Team
