<div align="center">
  <br />
    <a href="https://youtu.be/_W3R2VwRyF4?feature=shared" target="_blank">
      <img src="https://raw.githubusercontent.com/Kellysabi/Sabigram/main/public/assets/images/banner.png" alt="Sabigram Project Banner">
    </a>
  <br />
  <div>
    <img src="https://img.shields.io/badge/-React_JS-black?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React.js" />
    <img src="https://img.shields.io/badge/-Appwrite-black?style=for-the-badge&logo=appwrite&logoColor=FD366E" alt="Appwrite" />
    <img src="https://img.shields.io/badge/-Tailwind_CSS-black?style=for-the-badge&logo=tailwindcss&logoColor=06B6D4" alt="Tailwind CSS" />
    <img src="https://img.shields.io/badge/-React_Query-black?style=for-the-badge&logo=reactquery&logoColor=FF4154" alt="React Query" />
    <img src="https://img.shields.io/badge/-TypeScript-black?style=for-the-badge&logo=typescript&logoColor=3178C6" alt="TypeScript" />
  </div>
  
  <h3 align="center">Sabigram – A Modern Social Media Application</h3>
  
  <div align="center">
    Built by <a href="https://github.com/Kellysabi" target="_blank"><b>Kelechi Emmanuel Akwara (Kellysabi)</b></a>
    <br />
    A platform designed for authentic social connections and creative sharing.
  </div>
</div>

---

## 📋 Table of Contents

1. 🤖 [Introduction](#introduction)
2. ⚙️ [Tech Stack](#tech-stack)
3. 🔋 [Features](#features)
4. 🚀 [Quick Start](#quick-start)
5. 🔐 [Environment Setup](#environment-setup)
6. 📁 [Project Structure](#project-structure)
7. 📸 [Screenshots](#screenshots)
8. 🧠 [Future Improvements](#future-improvements)
9. 🐛 [Troubleshooting](#troubleshooting)
10. 🤝 [Contributing](#contributing)
11. 📄 [License](#license)
12. 🌐 [Connect](#connect)

---

## 🤖 Introduction

**Sabigram** is a modern, full-featured social media application that allows users to connect, share, and express themselves freely in a vibrant online community.

Built with cutting-edge technologies, Sabigram focuses on **simplicity, performance, and user experience** — offering a smooth, visually appealing, and real-time social networking experience. Whether you're sharing moments, discovering new content, or connecting with friends, Sabigram provides an intuitive platform for meaningful interactions.

### Why Sabigram?

- **Fast & Responsive**: Optimized performance with React Query caching
- **Modern UI/UX**: Clean, intuitive design built with Tailwind CSS
- **Secure**: Powered by Appwrite's robust authentication system
- **Type-Safe**: Built entirely with TypeScript for reliability
- **Real-time Updates**: Instant feed updates and notifications

---

## ⚙️ Tech Stack

- ⚛️ **React.js** – Component-based frontend framework
- 🧠 **React Query (TanStack Query)** – Efficient data fetching, caching, and state management
- 📝 **TypeScript** – Type-safe development for fewer bugs
- 🎨 **Tailwind CSS** – Utility-first CSS framework for responsive design
- 🧰 **Appwrite** – Backend as a Service (BaaS) for authentication, database, and storage
- 🔀 **React Router** – Client-side routing
- 📋 **React Hook Form** – Performant form handling
- ✅ **Zod** – Schema validation

---

## 🔋 Features

### 🔐 Authentication System
- Secure sign up and login with Appwrite Auth
- Persistent sessions with automatic token refresh
- Protected routes and authorization
- Password recovery functionality

### 📱 Social Interactions
- **Create Posts**: Share your thoughts with image uploads
- **Like & Save**: Interact with posts you love
- **Comments**: Engage in conversations with the community
- **Follow System**: Build your network by following users
- **Explore Feed**: Discover trending content

### 👤 Profile Management
- Customizable user profiles with avatar uploads
- View your posts, liked posts, and saved content
- Edit profile information and bio
- View follower/following lists

### 🎨 User Experience
- **Infinite Scroll**: Seamless content loading
- **Real-time Updates**: React Query automatic refetching
- **Responsive Design**: Works on all devices and screen sizes
- **Optimized Images**: Fast loading with Appwrite storage
- **Search Functionality**: Find users and posts easily

### ⚡ Performance
- Optimistic UI updates for instant feedback
- Image lazy loading
- Efficient caching strategies
- Code splitting for faster load times

---

## 🚀 Quick Start

Follow these steps to set up Sabigram locally:

### Prerequisites

Make sure you have the following installed:
- **Node.js** (v16 or higher)
- **npm** or **yarn**
- **Appwrite** instance (cloud or self-hosted)

### Installation

```bash
# Clone the repository
git clone https://github.com/Kellysabi/Sabigram.git

# Navigate to the project directory
cd Sabigram

# Install dependencies
npm install
# or
yarn install

# Create environment file
cp .env.example .env

# Start the development server
npm run dev
# or
yarn dev
```

Open [http://localhost:5173](http://localhost:5173) to view the app in your browser.

---

## 🔐 Environment Setup

Create a `.env` file in the root directory and add your Appwrite credentials:

```env
# Appwrite Configuration
VITE_APPWRITE_URL=https://cloud.appwrite.io/v1
VITE_APPWRITE_PROJECT_ID=your_project_id
VITE_APPWRITE_DATABASE_ID=your_database_id
VITE_APPWRITE_STORAGE_ID=your_storage_bucket_id

# Collection IDs
VITE_APPWRITE_USER_COLLECTION_ID=your_users_collection_id
VITE_APPWRITE_POST_COLLECTION_ID=your_posts_collection_id
VITE_APPWRITE_SAVES_COLLECTION_ID=your_saves_collection_id
```

### Setting up Appwrite

1. Create an account at [Appwrite Cloud](https://cloud.appwrite.io) or self-host
2. Create a new project
3. Set up the database with the following collections:
   - **Users**: Store user profiles
   - **Posts**: Store post data
   - **Saves**: Store saved posts
4. Configure storage bucket for image uploads
5. Set up authentication methods (Email/Password)
6. Copy your project credentials to `.env`

---

## 📁 Project Structure

```
Sabigram/
├── public/                 # Static assets
│   └── assets/
│       ├── icons/         # SVG icons
│       └── images/        # Images
├── src/
│   ├── _auth/             # Authentication pages
│   │   ├── forms/         # Sign up, Sign in forms
│   │   └── AuthLayout.tsx
│   ├── _root/             # Main app pages
│   │   ├── pages/         # Home, Explore, Profile, etc.
│   │   └── RootLayout.tsx
│   ├── components/        # Reusable UI components
│   │   ├── shared/        # Shared components
│   │   └── ui/            # UI primitives
│   ├── context/           # React Context
│   │   └── AuthContext.tsx
│   ├── lib/               # Configuration & utilities
│   │   ├── appwrite/      # Appwrite setup
│   │   ├── react-query/   # Query client config
│   │   ├── validation/    # Zod schemas
│   │   └── utils.ts       # Helper functions
│   ├── types/             # TypeScript type definitions
│   ├── constants/         # App constants
│   ├── App.tsx            # Main App component
│   └── main.tsx           # Entry point
├── .env.example           # Environment variables template
├── package.json           # Dependencies
├── tsconfig.json          # TypeScript config
├── tailwind.config.js     # Tailwind configuration
└── vite.config.ts         # Vite configuration
```

---

## 📸 Screenshots

<div align="center">
  <h3>Home Feed</h3>
  <img src="./screenshots/home.png" width="80%" alt="Home Feed" />
  
  <h3>User Profile</h3>
  <img src="./screenshots/profile.png" width="80%" alt="User Profile" />
  
  <h3>Create Post</h3>
  <img src="./screenshots/create-post.png" width="80%" alt="Create Post" />
  
  <h3>Explore</h3>
  <img src="./screenshots/explore.png" width="80%" alt="Explore Page" />
</div>

---

## 🧠 Future Improvements

Here are some exciting features planned for future releases:

- 🔹 **Real-time Chat & Direct Messaging**
- 🔹 **Push Notifications**
- 🔹 **Video Uploads and Reels**
- 🔹 **Stories Feature**
- 🔹 **Advanced Profile Customization**
- 🔹 **Hashtag System**
- 🔹 **AI Content Moderation**
- 🔹 **Multi-language Support**
- 🔹 **Dark/Light Theme Toggle**
- 🔹 **Advanced Search Filters**
- 🔹 **Post Analytics**
- 🔹 **Verified Badges**

---

## 🐛 Troubleshooting

### Common Issues

**Issue: Appwrite connection error**
- Verify your `.env` variables are correct
- Ensure your Appwrite instance is running
- Check API endpoint accessibility
- Verify project ID matches your Appwrite project

**Issue: Images not uploading**
- Verify storage bucket permissions in Appwrite Console
- Check file size limits (default 50MB in Appwrite)
- Ensure storage bucket ID is correct in `.env`
- Check browser console for specific error messages

**Issue: Authentication not working**
- Clear browser cache and cookies
- Check Appwrite authentication settings
- Verify email/password authentication is enabled
- Check network tab for API errors

**Issue: Posts not loading**
- Check collection permissions in Appwrite
- Verify database and collection IDs in `.env`
- Check React Query DevTools for query status
- Ensure you have proper read permissions set

**Need more help?**  
Open an issue on [GitHub](https://github.com/Kellysabi/Sabigram/issues) with detailed information about your problem.

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**!

### How to Contribute

1. **Fork** the repository
2. **Clone** your fork locally
   ```bash
   git clone https://github.com/YOUR_USERNAME/Sabigram.git
   ```
3. Create your feature branch
   ```bash
   git checkout -b feature/AmazingFeature
   ```
4. Make your changes and commit
   ```bash
   git commit -m 'Add some AmazingFeature'
   ```
5. Push to the branch
   ```bash
   git push origin feature/AmazingFeature
   ```
6. Open a **Pull Request**

### Contribution Guidelines

- Follow the existing code style
- Write meaningful commit messages
- Add comments for complex logic
- Update documentation if needed
- Test your changes thoroughly
- Ensure all existing tests pass

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 🌐 Connect with Me

<div align="center">
  <a href="https://github.com/Kellysabi">
    <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a href="https://linkedin.com/in/YOUR_LINKEDIN">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://twitter.com/YOUR_TWITTER">
    <img src="https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white" alt="Twitter" />
  </a>
  <a href="mailto:your.email@example.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</div>

<br />

<p align="center">
  <b>Kelechi Emmanuel Akwara (Kellysabi)</b>
  <br />
  Full Stack Developer | React Enthusiast | Open Source Contributor
  <br />
  <br />
  Made with ❤️ and ☕
</p>

<p align="center">
  <sub>If you find this project helpful, please consider giving it a ⭐️</sub>
</p>

---

<div align="center">
  <p>
    <a href="#top">Back to top ⬆️</a>
  </p>
</div>
