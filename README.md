# Private Parts

A modern, privacy‑first web application for managing and sharing private content securely.

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![React](https://img.shields.io/badge/React-18.2.0-61DAFB.svg)
![Vite](https://img.shields.io/badge/Vite-5.0.0-646CFF.svg)

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running the Development Server](#running-the-development-server)
- [Project Structure](#project-structure)
- [Available Scripts](#available-scripts)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)

## Overview

**Private Parts** is a React‑based single‑page application that lets users store, view, and share sensitive documents with end‑to‑end encryption. The UI is built with responsive design, smooth animations, and accessible components.

## Features

- 🔐 **End‑to‑end encryption** – Only you have the decryption key.
- 📄 **Multiple format support** – PDF, DOCX, TXT, and images.
- 🔍 **Full‑text search** – Quickly find content inside encrypted files.
- 👥 **Secure sharing** – Generate one‑time links with expiration.
- 📱 **Responsive layout** – Works on mobile, tablet, and desktop.
- 🌙 **Dark mode** – Automatically follows the system preference.

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (>= 18.x)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)

### Installation

```bash
# Clone the repository
git clone https://github.com/vishwas37/Private-Parts.git

# Change into the project directory
cd Private-Parts

# Install dependencies
npm install
# or
yarn install
```

### Running the Development Server

```bash
npm run dev
# or
yarn dev
```

The app will be available at `http://localhost:5173` (or the port Vite assigns).

## Project Structure

```
src/
├─ components/      # Reusable UI components
├─ pages/           # Page components
├─ App.tsx          # Main app entry point
├─ main.tsx         # ReactDOM render
├─ index.css        # Global styles (including Tailwind)
└─ ...
public/
├─ favicon.ico
└─ ...
```

## Available Scripts

| Script            | Description                |
| ----------------- | -------------------------- |
| `npm run dev`     | Start Vite dev server      |
| `npm run build`   | Build for production       |
| `npm run lint`    | Run ESLint                 |
| `npm run preview` | Preview the production build |

## Deployment

The easiest way to deploy is via [Vite's GitHub Pages integration] or any static host (Netlify, Vercel, Cloudflare Pages).

```bash
npm run build
# Then deploy the dist/ folder
```

## Contributing

1. Fork the repository
2. Create a new branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

Please follow the code style and run `npm run lint` before submitting.

## License

This project is licensed under the **MIT License** – see the [LICENSE](LICENSE) file for details.