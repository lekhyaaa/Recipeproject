# 🍳 AI Recipe Generator

> Upload a photo of your ingredients. Get a complete, personalized, AI-generated recipe in seconds.

[![MERN Stack](https://img.shields.io/badge/Stack-MERN-green)](https://www.mongodb.com/mern-stack)
[![Groq AI](https://img.shields.io/badge/AI-Groq%20(LLaMA%204%20%2F%203.3)-orange)](https://console.groq.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

---

## 📖 Table of Contents

- [Overview](#-overview)
- [The Problem](#-the-problem)
- [Our Solution](#-our-solution)
- [Key Features](#-key-features)
- [Application Flow](#-application-flow)
- [Tech Stack](#-tech-stack)
- [Prerequisites](#-prerequisites)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [Project Structure](#-project-structure)
- [Why This Project Stands Out](#-why-this-project-stands-out)
- [Roadmap](#-roadmap)
- [License](#-license)

---

## 🎯 Overview

**AI Recipe Generator** is a full-stack MERN application that turns a single photo of your fridge, ingredients, or a cooked dish into a complete, structured, nutrition-rich recipe — no typing required.

It uses two AI models from **Groq**:

| Model | Role |
|---|---|
| **LLaMA 4 Scout (Vision)** | Detects every ingredient visible in an uploaded photo |
| **LLaMA 3.3 70B (Text)** | Generates full structured recipes (or 3 quick suggestions) from those ingredients |

This is a **single-user tool with no authentication**, intentionally kept simple so the entire codebase is easy to read, learn from, and extend.

---

## 🚩 The Problem

Home cooking has a broken decision-making loop:

- ❌ **No idea what to cook** — People stare at random fridge ingredients and give up, ordering takeout instead.
- ❌ **Food wastage** — Ingredients expire because no one knows what can be made from what's on hand.
- ❌ **Dietary restrictions go unmet** — Vegan, keto, gluten-free, or high-protein eaters can't quickly match recipes to their pantry.
- ❌ **Recipe search works backwards** — Traditional recipe sites require you to already know the dish name; they don't start from ingredients.
- ❌ **Typing ingredients is tedious** — Standing at the fridge, no one wants to type out 12 items. A photo is the natural input.
- ❌ **No nutrition data** — Recipe books don't tell you the calories or macros for *your specific* ingredient combination.

**Result:** 15–30 minutes wasted deciding, food wasted, dietary goals missed, and money spent on takeout — while good ingredients sit unused.

---

## 💡 Our Solution

| Problem | Our Solution |
|---|---|
| Don't know what to cook | AI generates a full recipe from detected ingredients |
| Food goes to waste | Recipes use exactly what you already have |
| Can't type out every ingredient | Upload a photo — AI detects everything automatically |
| Dietary restrictions | Filter by vegan, keto, gluten-free + 5 more |
| No nutrition info | Every recipe includes a full macro breakdown |
| Too many choices | Get 3 curated suggestions before committing to one |
| Recipes get forgotten | Save recipes permanently to MongoDB |

---

## ✨ Key Features

### 📸 Image-Based Ingredient Detection
Upload a photo of your fridge, raw ingredients, or a cooked dish. The image is converted to Base64 and sent to **Groq Vision (LLaMA 4 Scout)**, which returns a structured list of detected ingredients.

### ✏️ Editable Ingredient List
Detected ingredients appear as removable tags. Users can delete incorrect detections or manually add ingredients the vision model missed — keeping a human in the loop before generation.

### 🥗 Dietary Preference Filtering
Choose from **8 dietary filters**: vegan, vegetarian, keto, gluten-free, dairy-free, low-carb, high-protein, or paleo. The selection is injected directly into the AI prompt, so every recipe and its tags comply with the constraint.

### 📋 Full Recipe Generation
**Groq LLaMA 3.3 70B** returns a complete, structured JSON recipe including:
- Title & ingredient list with quantities
- Numbered step-by-step instructions
- Full nutrition breakdown (calories, protein, carbs, fat, fiber)
- Servings, prep time, cook time, difficulty
- Dietary tags & serving suggestions

### 🔀 Recipe Suggestions (Multi-Option Flow)
Not ready to commit? Request **3 quick suggestions** (title, one-line description, difficulty, cook time, dietary tags) first, then expand your favorite into a full recipe.

### 💾 Save & Manage Recipes
Save any recipe to MongoDB with one click. The **Saved Recipes** page offers:
- Search by title
- Filter by diet tag or difficulty level
- Full detail view on click
- Delete from card or detail page

---

## 🔄 Application Flow

```
┌─────────────────────┐
│  Upload Food Photo   │
└──────────┬───────────┘
           │
           ▼
┌─────────────────────────────┐
│ Groq Vision (LLaMA 4 Scout) │
│ → Detects ingredients        │
└──────────┬───────────────────┘
           │
           ▼
┌─────────────────────────────┐
│ Editable Ingredient Tags      │
│ + Optional Dietary Filter     │
└──────────┬───────────────────┘
           │
     ┌─────┴─────┐
     ▼           ▼
Option A:     Option B:
"Generate     "Get Suggestions"
 Recipe"           │
     │              ▼
     │      Groq Text (LLaMA 3.3 70B)
     │      generates 3 quick options
     │              │
     │              ▼
     │      User picks one suggestion
     │              │
     └──────┬───────┘
            ▼
┌─────────────────────────────┐
│ Groq Text (LLaMA 3.3 70B)    │
│ → Full structured recipe      │
│   (steps, nutrition, tags)    │
└──────────┬───────────────────┘
           │
           ▼
┌─────────────────────────────┐
│  Result Page → Save to MongoDB│
└──────────┬───────────────────┘
           │
           ▼
┌─────────────────────────────┐
│   Saved Recipes Page          │
│ - Search by title             │
│ - Filter by diet / difficulty │
│ - View detail / Delete        │
└───────────────────────────────┘
```

---

## 🛠 Tech Stack

### Backend
| Technology | Purpose |
|---|---|
| **Node.js** | JavaScript runtime for the server |
| **Express.js** | Web framework for REST APIs |
| **MongoDB + Mongoose** | NoSQL database + ODM for data modeling |
| **Groq SDK** | Vision AI (LLaMA 4 Scout) + Text AI (LLaMA 3.3 70B) |
| **Multer** | File upload handling (memory storage for images) |
| **dotenv** | Environment variable management |
| **CORS** | Cross-origin resource sharing |

### Frontend
| Technology | Purpose |
|---|---|
| **React 18** | Component-based UI library |
| **Vite** | Fast build tool & dev server |
| **React Router v6** | Client-side routing |
| **Axios** | HTTP client for API calls |
| **Context API** | Global state management (`RecipeContext`) |
| **CSS (custom)** | Hand-written styling, no UI framework |

---

## ✅ Prerequisites

### Software to Install
- [Node.js v18+](https://nodejs.org)
- [Git](https://git-scm.com)
- [VS Code](https://code.visualstudio.com) (recommended)

### Accounts to Create (All Free)
| Service | Where | What For |
|---|---|---|
| **MongoDB Atlas** | [cloud.mongodb.com](https://cloud.mongodb.com) | Database — free M0 tier |
| **Groq** | [console.groq.com/keys](https://console.groq.com/keys) | Vision AI + Text AI — free API key |

### Prior Knowledge Expected
- Basic JavaScript & Node.js
- React fundamentals (components, state, props, hooks)
- Understanding of REST APIs
- Basic MongoDB / Mongoose concepts
- Understanding of the React Context API

---

## 🚀 Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/ai-recipe-generator.git
cd ai-recipe-generator

# 2. Install backend dependencies
cd server
npm install

# 3. Install frontend dependencies
cd ../client
npm install

# 4. Set up environment variables (see below)

# 5. Run the backend
cd ../server
npm run dev

# 6. Run the frontend (in a new terminal)
cd ../client
npm run dev
```

The app should now be running at `http://localhost:5173` (frontend) with the API on `http://localhost:5000` (or your configured port).

---

## 🔑 Environment Variables

Create a `.env` file inside the `server` directory:

```env
PORT=5000
MONGODB_URI=your_mongodb_atlas_connection_string
GROQ_API_KEY=your_groq_api_key
```

---

## 📁 Project Structure

```
ai-recipe-generator/
├── client/                 # React frontend
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── context/        # RecipeContext (global state)
│   │   ├── pages/          # Route-level pages
│   │   └── App.jsx
│   └── vite.config.js
│
├── server/                 # Express backend
│   ├── routes/             # API route definitions
│   ├── controllers/        # Request handlers
│   ├── models/             # Mongoose schemas
│   ├── services/           # Groq Vision & Text integration
│   └── server.js
│
└── README.md
```

---

## 🌟 Why This Project Stands Out

- **Starts from a photo** — the most natural input for a kitchen context, no typing required.
- **Zero wasted ingredients** — recipes use what you actually have, not what a cookbook assumes.
- **Fully structured AI output** — prompts enforce valid JSON, so nutrition, steps, and tags are always present and parseable.
- **Dietary intelligence** — one toggle filters every AI call, and the AI auto-tags dietary categories even without an explicit preference.
- **Try-before-you-commit** — 3 lightweight suggestions let users pick a direction before generating a full recipe.
- **Persistent recipe library** — recipes are stored in MongoDB and accessible from any browser session.
- **Fast client-side filtering** — `useMemo`-based search/filter on the Saved Recipes page with zero extra API calls.
- **Completely free to build & run** — both Groq models are available on Groq's free tier.
- **No auth overhead** — a focused, single-user tool that's easy for anyone to read and understand end-to-end.

---


---

<p align="center">Made with 🍅🥑🧄 and a lot of Groq API calls.</p>
