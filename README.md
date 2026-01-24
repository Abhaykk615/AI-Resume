# AI Resume Builder

AI Resume Builder is a sophisticated web application that leverages artificial intelligence to help users craft professional resumes. The application features an intuitive interface, robust backend services for secure data management, and AI-powered content generation to create standout resumes.

## 📌 Index  

- [Tech Stack](#tech-stack)  
- [Demo](#demo)  
- [Features](#features)
- [Project Structure](#project-structure)
- [API Documentation](#api-documentation)
- [Installation](#installation)  
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [Running the Application](#running-the-application)
- [Environment Variables](#environment-variables)
- [Contributing](#contributing)
- [License](#license)

---

## Tech Stack

### Frontend
- **Framework:** React.js 18
- **State Management:** Redux Toolkit
- **Styling:** TailwindCSS with Tailwind Merge
- **UI Components:** Radix UI, Lucide Icons
- **Form Handling:** React Hook Form
- **Routing:** React Router DOM v6
- **AI Integration:** Google Generative AI
- **PDF Generation:** @react-pdf/renderer, jsPDF
- **Notifications:** Sonner
- **Animations:** Framer Motion
- **Build Tool:** Vite

### Backend
- **Runtime:** Node.js
- **Framework:** Express.js
- **Authentication:** JWT, Bcrypt
- **Database:** MongoDB with Mongoose ODM
- **Security:** CORS, CSP Headers
- **Environment:** dotenv

### Development Tools
- **Package Manager:** npm
- **Bundler:** Vite
- **Linting:** ESLint
- **Code Formatting:** Prettier
- **Version Control:** Git

## Demo

🌐 Live demo: [AI Resume Builder](https://main--ai-resume-builder-07.netlify.app/)

---

## ✨ Features

### AI-Powered Resume Building
- **Smart Summary Generation**: AI-generated professional summaries based on job title and experience level
- **Content Enhancement**: AI suggestions for improving resume content
- **Experience Level Customization**: Tailored resume suggestions for different experience levels (Entry, Mid, Senior)

### User Experience
- **Real-time Preview**: See changes to your resume as you make them
- **Multiple Templates**: Choose from various professional resume templates
- **Drag-and-Drop Interface**: Intuitive resume section management
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Dark Theme**: Modern dark theme interface with glassmorphism effects

### Resume Management
- **Save & Export**: Save multiple resume versions and export as PDF
- **Sections Management**: Easily add, remove, or reorder resume sections
- **Skills & Endorsements**: Highlight key skills with rating system
- **Project Showcase**: Display personal and professional projects
- **Experience Tracking**: Track work experience with current/past positions

### Security & Authentication
- **Secure User Accounts**: JWT-based authentication with bcrypt password hashing
- **Data Privacy**: Your resume data is stored securely
- **Custom Authentication**: Built-in sign-up/sign-in system

---

## 📁 Project Structure

```
AI-Resume-Builder/
├── Backend/
│   ├── src/
│   │   ├── controller/          # Request handlers
│   │   ├── db/                 # Database connection
│   │   ├── middleware/         # Custom middleware
│   │   ├── models/             # Mongoose schemas
│   │   │   ├── user.model.js
│   │   │   ├── resume.model.js
│   │   │   ├── education.model.js
│   │   │   ├── experience.model.js
│   │   │   ├── skill.model.js
│   │   │   └── project.model.js
│   │   ├── routes/             # API routes
│   │   ├── utils/              # Utility functions
│   │   ├── app.js              # Express app configuration
│   │   └── index.js            # Server entry point
│   ├── .env                    # Environment variables
│   └── package.json
├── Frontend/
│   ├── src/
│   │   ├── components/         # Reusable UI components
│   │   ├── pages/              # Page components
│   │   │   ├── home/           # Landing page
│   │   │   ├── dashboard/      # Main dashboard
│   │   │   └── auth/           # Authentication pages
│   │   ├── Services/           # API service functions
│   │   ├── features/           # Redux slices
│   │   ├── hooks/              # Custom React hooks
│   │   ├── store/              # Redux store configuration
│   │   ├── utils/              # Utility functions
│   │   ├── assets/             # Static assets
│   │   └── styles/             # CSS files
│   ├── public/                 # Public assets
│   ├── .env.local              # Frontend environment variables
│   └── package.json
└── README.md
```

---

## 🔌 API Documentation

### Authentication Endpoints
- `POST /api/users/signup` - Register a new user
- `POST /api/users/signin` - User login
- `POST /api/users/logout` - User logout
- `GET /api/users/start` - Get current user status

### Resume Endpoints
- `GET /api/resumes` - Get all resumes for a user
- `POST /api/resumes` - Create a new resume
- `GET /api/resumes/:id` - Get a specific resume
- `PUT /api/resumes/:id` - Update a resume
- `DELETE /api/resumes/:id` - Delete a resume

### Data Models

#### User Model
```javascript
{
  fullName: String (required),
  email: String (required, unique),
  password: String (required, hashed)
}
```

#### Resume Model
```javascript
{
  firstName: String,
  lastName: String,
  email: String,
  title: String (required),
  summary: String,
  jobTitle: String,
  phone: String,
  address: String,
  user: ObjectId (ref: User),
  experience: [Experience],
  education: [Education],
  skills: [Skill],
  projects: [Project],
  themeColor: String (required)
}
```

---

## 🚀 Installation

### Prerequisites
- Node.js (v16 or higher)
- npm (v8 or higher) or Yarn
- MongoDB (local or cloud instance)
- Google Generative AI API Key (for AI features)

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd Backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the Backend directory with the following variables:
   ```env
   PORT=5000
   MONGODB_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   JWT_EXPIRE=30d
   NODE_ENV=development
   ALLOWED_SITE=http://localhost:5173
   ```

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd Frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env.local` file in the Frontend directory with:
   ```env
   VITE_API_BASE_URL=http://localhost:5000
   VITE_GOOGLE_AI_KEY=your_google_ai_api_key
   ```

---

## 🏃 Running the Application

### Development Mode

1. Start the backend server:
   ```bash
   cd Backend
   npm run dev
   ```

2. Start the frontend development server:
   ```bash
   cd Frontend
   npm run dev
   ```

3. Open your browser and navigate to `http://localhost:5173`

### Production Build

1. Build the frontend:
   ```bash
   cd Frontend
   npm run build
   ```

2. Start the backend in production mode:
   ```bash
   cd Backend
   npm start
   ```

---

## ⚙️ Environment Variables

### Backend (.env)
- `PORT` - Server port (default: 5000)
- `MONGODB_URI` - MongoDB connection string
- `JWT_SECRET` - Secret key for JWT tokens
- `JWT_EXPIRE` - JWT token expiration time
- `NODE_ENV` - Environment (development/production)
- `ALLOWED_SITE` - Allowed CORS origins

### Frontend (.env.local)
- `VITE_API_BASE_URL` - Backend API URL
- `VITE_GOOGLE_AI_KEY` - Google Generative AI API key

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the ISC License - see the package.json file for details.

---

## 🙏 Acknowledgments

- Google Generative AI for powering the resume content generation
- React and Vite for the modern frontend framework
- Express.js and MongoDB for the robust backend
- All the open-source libraries that made this project possible
#   A I - R e s u m e  
 