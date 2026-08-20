<<<<<<< HEAD
# Pneumonia-detector-frontend
=======
# PneumoniaAI — Chest X-Ray Analysis

AI-powered pneumonia detection frontend with an interactive 3D particle lungs visualization.

## Overview

This project provides a web-based interface for uploading chest X-ray images, running AI predictions for pneumonia detection, and tracking prediction history. The UI features a real-time Three.js particle simulation of human lungs with a space-time fabric background.

## Features

- **User Authentication** — Login and registration with JWT token-based sessions
- **X-Ray Upload** — Drag-and-drop or click-to-browse for JPEG/PNG files (max 10 MB)
- **AI Prediction** — Sends uploaded images to a backend API for pneumonia classification (Normal / Pneumonia)
- **Prediction History** — Displays recent predictions with labels, confidence scores, and timestamps
- **3D Visualization** — Animated particle-based lungs model with a scanning beam and warping background fabric
- **Glassmorphism UI** — Frosted-glass panels with a cyan/pink accent theme

## Tech Stack

- **HTML/CSS/JS** — Single-page app, no build step
- **Three.js** — Instanced meshes, bloom post-processing, orbit controls
- **Backend API** — Expects a REST API at `http://localhost:8000` with auth, image upload, and prediction endpoints

## Files

| File | Description |
|---|---|
| `index.html` | Main app with auth, dashboard, upload, prediction, and 3D background |
| `lungs(5).html` | Standalone Three.js lungs particle demo |

## Getting Started

1. Start the backend API server on port 8000
2. Open `index.html` in a browser (or serve via a local HTTP server)
3. Register an account, sign in, and upload a chest X-ray

## API Endpoints (expected)

| Method | Path | Purpose |
|---|---|---|
| POST | `/auth/register` | Create account |
| POST | `/auth/login` | Authenticate, returns JWT |
| GET | `/auth/me` | Get current user |
| POST | `/images/upload` | Upload X-ray image |
| POST | `/predict/:imageId` | Run prediction on uploaded image |
| GET | `/predictions` | Fetch prediction history |
>>>>>>> 35bec66 (Initial commit)
