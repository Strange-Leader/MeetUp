server.js

Client
   ↓
Socket.IO Connection
   ↓
Authentication
   ↓
Join Meeting Room
   ↓
Send Message
   ↓
Save to MongoDB
   ↓
Broadcast to Everyone
   ↓
Send Notifications

app.js

app.js
│
├── MongoDB
├── Background Jobs
├── Static Uploads
│
├── /api/users
├── /api/messages
└── /api/meetings

        ↓

server.js

├── Socket.IO
├── Authentication Middleware
├── Chat Rooms
├── Message Storage
└── Push Notifications


middleware/verifyTokenSocket.js ⭐
Authentication
JWT/Firebase verification
Potential auth bypasses
routes/userRoutes.js
Login
Registration
User profile
models/User.js
User schema
Roles
Stored data
routes/meetingRoutes.js
Meeting creation/joining
Potential IDORs
backgroundJobs.js
Cron jobs
Automated actions


Frontend
    ↓
Firebase Login
    ↓
Get Firebase ID Token
    ↓
Socket Connection
    ↓
verifyIdToken()
    ↓
MongoDB User Lookup
    ↓
socket.user = user
    ↓
Join Rooms
    ↓
Send Messages