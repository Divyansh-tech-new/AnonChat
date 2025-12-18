<div align="center">

# 🔐 AnonChat

### *Where Anonymity Meets Security*

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-Visit_Now-blueviolet?style=for-the-badge)](https://anon-chat-frontend-ten.vercel.app/)
[![React](https://img.shields.io/badge/React-19.0.0-61DAFB?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-Real_Time-010101?style=for-the-badge&logo=socket.io&logoColor=white)](https://socket.io/)

<br/>

<img src="https://img.shields.io/badge/AES--256--CBC-Encrypted-red?style=flat-square&logo=shield" alt="Encrypted"/>
<img src="https://img.shields.io/badge/Anonymous-Identity-purple?style=flat-square" alt="Anonymous"/>
<img src="https://img.shields.io/badge/JWT-Authentication-orange?style=flat-square&logo=jsonwebtokens" alt="JWT"/>
<img src="https://img.shields.io/badge/Cloudinary-Media_Storage-blue?style=flat-square&logo=cloudinary" alt="Cloudinary"/>

---

**AnonChat** is a privacy-first real-time messaging platform that enables users to communicate anonymously with **end-to-end encryption**. Express your thoughts freely through direct messages, group channels, and anonymous confessions—all while keeping your identity protected.

[**🚀 Try it Live**](https://anon-chat-frontend-ten.vercel.app/) · [**📖 Documentation**](#-getting-started) · [**🐛 Report Bug**](https://github.com/Divyansh-tech-new/AnonChat/issues)

</div>

---

## ✨ Key Features

<table>
<tr>
<td width="50%">

### 🔒 **Military-Grade Encryption**
All messages are encrypted using **AES-256-CBC** with unique IV per message before storage—ensuring complete privacy even at database level.

### 🎭 **True Anonymity**
Auto-generated unique pseudonyms using adjective-color-animal patterns. No real names, no traces.

### 💬 **Multi-Channel Communication**
- **Direct Messages** — Private 1-on-1 encrypted conversations
- **Group Channels** — Public discussion rooms
- **Confessions** — Anonymous confession board with categories

</td>
<td width="50%">

### ⚡ **Real-Time Everything**
Powered by **Socket.IO** for instant message delivery, online presence indicators, and live typing status.

### 🎨 **Beautiful UI/UX**
Modern dark-themed interface with Tailwind CSS, smooth animations, emoji picker, and responsive design.

### 📸 **Rich Media Support**
Share images and videos seamlessly via **Cloudinary** integration with secure signed uploads.

</td>
</tr>
</table>

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              AnonChat Architecture                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────────────────┐          WebSocket          ┌──────────────────┐  │
│  │                      │◄─────────────────────────────►│                │  │
│  │   React Frontend     │         (Socket.IO)          │  Express API   │  │
│  │   ─────────────      │                               │  ──────────    │  │
│  │  • Vite + React 19   │◄───────REST API (HTTPS)──────►│  • Node.js     │  │
│  │  • Tailwind CSS      │                               │  • JWT Auth    │  │
│  │  • Redux/Zustand     │                               │  • AES-256     │  │
│  │  • Socket.IO Client  │                               │  • Socket.IO   │  │
│  │                      │                               │                │  │
│  └──────────────────────┘                               └───────┬────────┘  │
│           │                                                      │          │
│           │ Vercel                                     │        │          │
│           │ Deployment                                 │ Render │          │
│           ▼                                            │ Deploy │          │
│  ┌──────────────────────┐                              │        ▼          │
│  │   Cloudinary CDN     │                    ┌─────────┴────────────────┐  │
│  │   ──────────────     │                    │     MongoDB Atlas        │  │
│  │  • Image Storage     │                    │     ──────────────       │  │
│  │  • Video Hosting     │                    │    • User Documents      │  │
│  │  • Signed Uploads    │                    │    • Encrypted Messages  │  │
│  └──────────────────────┘                    │    • Channel Data        │  │
│                                              │    • Confession Posts    │  │
│                                              └──────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

<div align="center">

| Layer | Technologies |
|-------|-------------|
| **Frontend** | React 19, Vite, Tailwind CSS, Redux Toolkit, Zustand, Socket.IO Client, Radix UI |
| **Backend** | Node.js, Express.js, Socket.IO, JWT, bcrypt, Mongoose |
| **Database** | MongoDB Atlas |
| **Security** | AES-256-CBC Encryption, HTTP-Only Cookies, CORS, Secure WebSocket |
| **Storage** | Cloudinary (Images/Videos) |
| **Deployment** | Vercel (Frontend), Render/Railway (Backend) |

</div>

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed:
- **Node.js** v18+ ([Download](https://nodejs.org/))
- **npm** or **yarn**
- **MongoDB** instance (local or [Atlas](https://www.mongodb.com/cloud/atlas))
- **Cloudinary** account ([Sign up](https://cloudinary.com/))

---

### 📦 Installation

#### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Divyansh-tech-new/AnonChat.git
cd AnonChat
```

---

#### 2️⃣ Backend Setup

```bash
# Navigate to backend directory
cd AnonChatBackend

# Install dependencies
npm install

# Create environment file
cp .env.example .env
```

**Configure `.env` file:**

```env
# Server Configuration
PORT=5000
FRONTEND_URL=http://localhost:5173

# MongoDB Connection
DATABASE_URL=mongodb+srv://<username>:<password>@cluster.mongodb.net/anonchat

# JWT Secret (generate a secure random string)
JWT_SECRET=your-super-secret-jwt-key-min-32-chars

# Message Encryption Key (keep this secret!)
MESSAGE_KEY=your-aes-256-encryption-key

# Cloudinary Configuration
CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret
```

**Start the Backend:**

```bash
# Development mode (with hot reload)
npm run dev

# Production mode
npm start
```

✅ Backend will run on `http://localhost:5000`

---

#### 3️⃣ Frontend Setup

```bash
# Navigate to frontend directory (from root)
cd AnonChatFrontend

# Install dependencies
npm install

# Create environment file
touch .env
```

**Configure `.env` file:**

```env
VITE_SERVER_URL=http://localhost:5000
```

**Start the Frontend:**

```bash
# Development mode
npm run dev

# Build for production
npm run build
```

✅ Frontend will run on `http://localhost:5173`

---

### 🎉 Access the Application

Open your browser and navigate to:

```
http://localhost:5173
```

---

## 📁 Project Structure

```
AnonChat/
├── 📂 AnonChatBackend/
│   ├── 📂 config/           # Cloudinary configuration
│   ├── 📂 controllers/      # Route handlers (Auth, Channel, Contacts)
│   ├── 📂 database/         # Database connection utilities
│   ├── 📂 helpers/          # Utility functions
│   ├── 📂 middlewares/      # JWT authentication middleware
│   ├── 📂 models/           # Mongoose schemas
│   │   ├── UserModel.js     # User schema with password hashing
│   │   ├── Message.js       # Channel message schema
│   │   ├── ConversationModel.js  # DM conversation schema
│   │   └── ConfessionMessage.js  # Confession post schema
│   ├── 📂 routes/           # API route definitions
│   ├── 📂 socket/           # Socket.IO event handlers
│   │   └── socket.js        # Real-time messaging with encryption
│   └── server.js            # Express app entry point
│
├── 📂 AnonChatFrontend/
│   ├── 📂 src/
│   │   ├── 📂 components/   # Reusable UI components
│   │   ├── 📂 pages/        # Page components
│   │   │   ├── auth/        # Login/Signup pages
│   │   │   ├── chat/        # Main chat interface
│   │   │   └── profile/     # User profile management
│   │   ├── 📂 store/        # Redux/Zustand state management
│   │   ├── 📂 lib/          # Utility libraries
│   │   └── App.jsx          # Root component with routing
│   ├── tailwind.config.js   # Tailwind CSS configuration
│   └── vite.config.js       # Vite build configuration
│
└── README.md
```

---

## 🔐 Security Features

<div align="center">

| Feature | Implementation |
|---------|----------------|
| **Message Encryption** | AES-256-CBC with random IV per message |
| **Password Hashing** | bcrypt with salt rounds |
| **Authentication** | JWT tokens in HTTP-only cookies |
| **Session Security** | Secure, SameSite=None cookies for CORS |
| **API Protection** | Token verification middleware |
| **CORS Policy** | Whitelisted origins only |

</div>

---

## ⚠️ Important Warnings & Disclaimer

<div align="center">

> **🚨 ETHICAL USE POLICY 🚨**

</div>

### ❌ **DO NOT USE THIS PLATFORM FOR:**

- 🚫 **Harassment, bullying, or threatening** messages
- 🚫 **Hate speech** or discriminatory content
- 🚫 **Sharing illegal content** (piracy, CSAM, drugs, weapons)
- 🚫 **Doxxing** or sharing personal information without consent
- 🚫 **Spam, phishing, or scam** activities
- 🚫 **Impersonation** or identity fraud
- 🚫 **Coordinating harmful activities** or violence

### ⚖️ **Legal Notice:**

> **Anonymity ≠ Immunity.** All activities may be logged and can be traced with appropriate legal authority. The platform operators reserve the right to cooperate with law enforcement for serious offenses. Users are solely responsible for their actions.

### 🛡️ **Best Practices:**

- ✅ Use for **positive, constructive** conversations
- ✅ Share **appreciation and support** anonymously
- ✅ Report any **suspicious or harmful** activity
- ✅ Respect other users' **privacy and boundaries**
- ✅ Use strong, unique passwords for your account

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](./AnonChatFrontend/LICENSE) file for details.

---

<div align="center">

### 🌟 Star this repo if you found it helpful!

Made with ❤️ by [Divyansh](https://github.com/Divyansh-tech-new)

[![GitHub followers](https://img.shields.io/github/followers/Divyansh-tech-new?label=Follow&style=social)](https://github.com/Divyansh-tech-new)

</div>
