# LearnIT - AI-Powered Adaptive Learning Platform

A comprehensive MERN stack application delivering personalized learning experiences through AI-powered recommendations, gamification, interactive assessments, and collaborative learning features.

## 🎯 Overview

LearnIT is an intelligent adaptive learning platform that personalizes educational journeys based on user progress, skill levels, and learning goals. Powered by Google's Gemini AI and sophisticated recommendation algorithms, the platform offers dynamic lesson generation, skill tree visualization, interactive quizzes, community forums, and comprehensive progress tracking.

## ✨ Key Features

### Learning & Content
- **AI-Powered Content Generation**: Dynamic lesson creation using Google Gemini AI
- **Personalized Recommendations**: Intelligent algorithm suggests tailored learning paths
- **Skill Tree Visualization**: Interactive skill progression maps with personalized paths
- **Custom Learning Collections**: Create and organize personal learning directories
- **Interactive Quizzes**: Lesson-specific and assessment quizzes with instant feedback
- **Smart Notes System**: Take notes with bookmarking and organization features
- **AI ChatBot**: Context-aware learning assistant powered by Gemini

### Progress & Analytics
- **Comprehensive Progress Tracking**: Real-time monitoring across all topics
- **Activity Heatmap**: Visual representation of learning patterns
- **Weekly Activity Analytics**: Detailed insights into learning habits
- **Goal Management**: Set, track, and achieve learning objectives
- **Skill Mastery Levels**: Track proficiency across different topics
- **Certificate Generation**: Earn certificates upon course completion

### Gamification & Engagement
- **XP & Leveling System**: Earn experience points and level up
- **Daily Streak Tracking**: Build consistent learning habits
- **Badge System**: Unlock achievements for milestones
- **Leaderboard**: Compete with peers and track rankings
- **Points & Rewards**: Comprehensive gamification mechanics

### Community & Collaboration
- **Discussion Forum**: Category-based community discussions
- **Q&A Platform**: Ask questions, vote, and accept answers
- **Comment System**: Engage with posts and share knowledge
- **User Profiles**: View achievements and activity

### Admin & Management
- **User Management**: Create, suspend, and manage accounts
- **Role-Based Access Control**: Super Admin, Admin, Student roles
- **System Analytics**: Monitor platform health and usage
- **Bulk Operations**: Efficient batch user management
- **Content Management**: Organize courses and lessons

## 🛠️ Technology Stack

### Frontend
- **React 19** - Modern React with latest features
- **Vite** - Lightning-fast build tool and dev server
- **TailwindCSS v4** - Utility-first CSS framework
- **React Router DOM** - Client-side routing
- **Framer Motion** - Smooth animations and transitions
- **Axios** - HTTP client with interceptors
- **React Hot Toast** - Notification system
- **Lucide React** - Beautiful icon library

### Backend
- **Node.js & Express.js** - Server runtime and framework
- **MongoDB & Mongoose** - Database and ODM
- **JWT & bcryptjs** - Authentication and password hashing
- **Google Generative AI** - Gemini AI integration
- **CORS** - Cross-origin resource sharing

### AI Integration
- **Google Gemini** - Content generation and chat assistance
- **Custom Recommendation Engine** - Weighted scoring algorithm
- **Adaptive Learning Paths** - Dynamic content personalization

## 📚 User Roles & Permissions

### Super Admin
- Full system control - cannot be suspended or deleted
- Create/manage both admin and student accounts
- Access all administrative features
- Manage lessons, courses, and content
- View comprehensive analytics

### Admin
- Create and manage student accounts
- Suspend/activate student accounts
- Manage lessons and courses
- View user progress and analytics
- Cannot create other admins or modify super admin

### Student
- Access personalized dashboard
- View recommended learning paths
- Complete lessons and track progress
- View personal analytics and skill mastery
- Rate and interact with content

## 🎓 Recommendation Engine

LearnIT uses a weighted scoring algorithm to generate personalized recommendations:

- **Gap Relevance (50%)** - Addresses your learning needs
- **Difficulty Match (20%)** - Appropriate for your skill level
- **Popularity (15%)** - Community engagement metrics
- **Rating (15%)** - User satisfaction scores

Weights can be tuned in `backend/lib/recommendationEngine.js`.

## 🚀 Getting Started

### Prerequisites
- Node.js 16+ and npm
- MongoDB instance
- Google Gemini API key

### Installation

1. Clone the repository
```bash
git clone https://github.com/ayush-jangid-web/HCL-project.git
cd HCL-project
```

2. Backend Setup
```bash
cd backend
npm install
```

Create a `.env` file inside `backend/`:
```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PORT=3000
GEMINI_API_KEY=your_gemini_api_key
```

Start backend:
```bash
npm run dev
```

3. Frontend Setup
```bash
cd frontend
npm install
npm run dev
```

Access the application at `http://localhost:5173`

### First User Setup
- First registered user automatically becomes Super Admin
- Super Admin can create additional admins and students

## 📧 Contact & Support

- **Issues**: [GitHub Issues](https://github.com/ayush-jangid-web/HCL-project/issues)

---

**Built with ❤️ using the MERN stack**
