# ✨ AI Interview Preparation & Resume Builder

A Full Stack AI-powered platform that analyzes a candidate's resume against a job description and generates an **Interview Preparation Report** along with **ATS-optimized resume PDFs**.

The system uses **Gemini AI** to identify skill gaps, generate interview questions, and provide a preparation roadmap.

---

## 🚀 Features

- Upload Resume and Job Description
- AI Generated Interview Preparation Report
- Technical & Behavioral Interview Questions
- AI-Based Skill Gap Detection
- Match Score Calculation
- Resume Parsing & Skill Extraction
- ATS-Optimized Resume Generation
- Dynamic Resume PDF Generation
- Secure Authentication with JWT
- Token Blacklisting Logout Mechanism
- Recent Reports History

---

## 🛠 Tech Stack

**Frontend**
- React.js
- Vite
- React Router
- Axios
- Context API

**Backend**
- Node.js
- Express.js
- MongoDB Atlas
- JWT Authentication
- Token Blacklisting

**AI & Utilities**
- Gemini API (AI Interview Analysis)
- Puppeteer (PDF Generation)
- Multer (File Upload)
- Zod (Schema Validation)

---

## 🧠 What This Project Demonstrates

- Full Stack Web Application Architecture
- Secure Authentication using JWT
- Token Blacklisting Implementation
- AI Integration using Gemini
- Resume Parsing & Skill Extraction Logic
- AI-Based Skill Gap Detection
- ATS-Optimized Resume Generation
- Puppeteer for Dynamic PDF Creation
- Real-world Backend Architecture & API Design

---

## ⚙️ Backend Features

- Express Server Setup
- MongoDB Atlas Configuration
- User Authentication APIs
- Register / Login / Logout APIs
- Token Blacklisting Implementation
- Protected Routes using Middleware
- File Upload using Multer
- AI Interview Report Generation
- Resume PDF Generation using Puppeteer

---

## 🎨 Frontend Features

- React + Vite Setup
- Authentication Pages (Login / Register)
- Protected Routes
- Context API for Global State
- API Service Layer using Axios
- Custom Hooks for Authentication
- Interview Report Dashboard
- Recent Reports Section
- Resume PDF Download Feature

---

## 📊 AI Interview Report Includes

- Match Score with Job Description
- Technical Interview Questions
- Behavioral Interview Questions
- Identified Skill Gaps
- Interview Preparation Plan

---

## 🔐 Authentication Flow

1. User registers or logs in
2. Server generates JWT token
3. Token stored in cookies
4. Auth middleware protects private routes
5. Logout invalidates token using **Token Blacklisting**
