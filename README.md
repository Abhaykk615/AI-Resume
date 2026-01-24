<p align="center">
  <img src="https://raw.githubusercontent.com/Abhaykk615/AI-Resume/main/Frontend/public/logo.webp" alt="AI Resume Builder Logo" width="120"/>
</p>

<h1 align="center">🚀 AI Resume Builder</h1>

<p align="center">
  <strong>Craft Professional Resumes with AI-Powered Intelligence</strong>
</p>

<p align="center">
  <a href="https://github.com/Abhaykk615/AI-Resume/blob/main/README.md">
    <img src="https://img.shields.io/github/license/Abhaykk615/AI-Resume?style=for-the-badge" alt="GitHub license">
  </a>
  <a href="https://github.com/Abhaykk615/AI-Resume/stargazers">
    <img src="https://img.shields.io/github/stars/Abhaykk615/AI-Resume?style=for-the-badge&color=yellow" alt="GitHub stars">
  </a>
  <a href="https://github.com/Abhaykk615/AI-Resume/network">
    <img src="https://img.shields.io/github/forks/Abhaykk615/AI-Resume?style=for-the-badge&color=blue" alt="GitHub forks">
  </a>
  <a href="https://main--ai-resume-builder-07.netlify.app/">
    <img src="https://img.shields.io/badge/Live%20Demo-Online-success?style=for-the-badge&logo=netlify" alt="Live Demo">
  </a>
</p>

<p align="center">
  A sophisticated web application that leverages artificial intelligence to help users craft professional resumes with an intuitive interface and robust backend services.
</p>

<p align="center">
  <a href="https://main--ai-resume-builder-07.netlify.app/">▶️ Live Demo</a> · 
  <a href="#-quick-start">🚀 Quick Start</a>
</p>

---

## ✨ Key Features

- **🤖 AI-Powered Content Generation** - Smart summaries and content suggestions
- **👀 Real-time Preview** - See changes as you make them
- **📱 Responsive Design** - Works perfectly on all devices
- **🌙 Modern Dark Theme** - Beautiful glassmorphism interface
- **💾 Save & Export** - Multiple resume versions with PDF export
- **🔐 Secure Authentication** - JWT-based user accounts

---

## 🛠️ Tech Stack

### Frontend
<p align="center">
  <a href="https://reactjs.org/">
    <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React">
  </a>
  <a href="https://redux.js.org/">
    <img src="https://img.shields.io/badge/Redux-593D88?style=for-the-badge&logo=redux&logoColor=white" alt="Redux">
  </a>
  <a href="https://tailwindcss.com/">
    <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="TailwindCSS">
  </a>
  <a href="https://vitejs.dev/">
    <img src="https://img.shields.io/badge/Vite-B73BFE?style=for-the-badge&logo=vite&logoColor=FFD62E" alt="Vite">
  </a>
</p>

### Backend
<p align="center">
  <a href="https://nodejs.org/">
    <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js">
  </a>
  <a href="https://expressjs.com/">
    <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express.js">
  </a>
  <a href="https://www.mongodb.com/">
    <img src="https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB">
  </a>
  <a href="https://jwt.io/">
    <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=JSON%20web%20tokens&logoColor=white" alt="JWT">
  </a>
</p>

---

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ & npm 8+
- MongoDB
- Google Generative AI API Key

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Abhaykk615/AI-Resume.git
   cd AI-Resume
   ```

2. **Backend Setup**
   ```bash
   cd Backend
   npm install
   # Create .env file with MONGODB_URI, JWT_SECRET, etc.
   npm run dev
   ```

3. **Frontend Setup**
   ```bash
   cd Frontend
   npm install
   # Create .env.local file with VITE_API_BASE_URL, VITE_GOOGLE_AI_KEY
   npm run dev
   ```

4. **Open your browser**
   ```
   http://localhost:5173
   ```

---

## 📁 Project Structure

```
AI-Resume-Builder/
├── Backend/                 # Express.js server
│   ├── src/
│   │   ├── models/         # Mongoose schemas
│   │   ├── routes/         # API routes
│   │   └── controllers/    # Request handlers
│   └── package.json
├── Frontend/               # React.js application
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── pages/          # Page components
│   │   ├── Services/       # API service functions
│   │   └── store/          # Redux store
│   └── package.json
└── README.md
```

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/users/signup` | Register new user |
| `POST` | `/api/users/signin` | User login |
| `GET` | `/api/resumes` | Get user resumes |
| `POST` | `/api/resumes` | Create new resume |
| `PUT` | `/api/resumes/:id` | Update resume |
| `DELETE` | `/api/resumes/:id` | Delete resume |

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  <strong>🚀 Made with ❤️ by <a href="https://github.com/Abhaykk615">Abhaykk615</a></strong>
</p>