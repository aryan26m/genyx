# Genyx – AI Movement Intelligence Platform

Genyx is India's first AI Movement Intelligence Platform, built with React, TypeScript, and Vite. It features an AI-powered fitness coaching assistant powered by Google's Gemini API.

## Features

- **AI Coaching Assistant** – Chat with the Genyx AI Coach for personalized fitness advice, form correction, injury prevention, and training optimization.
- **Smooth Animations** – Built with Motion (Framer Motion) for fluid page transitions and scroll effects.
- **Responsive Design** – Fully responsive with Tailwind CSS v4.
- **Scroll Progress Bar** – Visual scroll indicator at the top of the page.

## Tech Stack

- **React 19** + **TypeScript**
- **Vite** – Fast dev server and build tool
- **Tailwind CSS v4** – Utility-first styling
- **Motion** (Framer Motion) – Animations
- **Google Gemini API** – AI-powered coaching
- **React Router v7** – Client-side routing
- **Lucide React** – Icon library

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- A Google Gemini API key ([Get one here](https://aistudio.google.com/apikey))

### Installation

```bash
# Install dependencies
npm install
```

### Environment Setup

Create a `.env` file in the project root:

```env
VITE_GEMINI_API_KEY="your_gemini_api_key_here"
```

### Development

```bash
# Start dev server on port 3000
npm run dev
```

### Build

```bash
# Build for production
npm run build

# Preview production build
npm run preview
```

## Project Structure

```
src/
├── App.tsx                    # Main app with routing
├── main.tsx                   # Entry point
├── index.css                  # Global styles
├── components/
│   ├── AdaptiveCoaching.tsx   # AI Coach chat interface
│   ├── Features.tsx           # Features section
│   ├── Footer.tsx             # Footer
│   ├── Hero.tsx               # Hero section
│   ├── Navbar.tsx             # Navigation bar
│   ├── Partners.tsx           # Partners section
│   ├── ScrollingBackground.tsx# Animated background
│   ├── Testimonials.tsx       # Testimonials section
│   └── ui/
│       ├── Button.tsx         # Reusable button
│       ├── Card.tsx           # Reusable card
│       └── SectionHeader.tsx  # Section header
└── lib/
    ├── ThemeContext.tsx        # Theme provider
    └── utils.ts               # Utility functions
```

## Routes

| Path | Page |
|---|---|
| `/` | Landing page |
| `/adaptive-coaching` | AI Coaching chat |

## License

This project is private.
