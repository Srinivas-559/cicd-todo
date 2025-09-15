# Todo List App

A simple, mobile-responsive todo list application with GitHub Pages deployment and CI/CD pipeline.

## Features

- ✅ Add, complete, and delete todos
- 📱 Mobile responsive design
- 💾 Local storage persistence
- 🚀 Automated deployment with GitHub Actions
- 🎨 Clean, modern UI

## Setup Instructions

### 1. Initialize Git Repository
```bash
git init
git add .
git commit -m "Initial commit: Todo list app"
```

### 2. Create GitHub Repository
1. Go to GitHub and create a new repository
2. Add remote origin:
```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git branch -M main
git push -u origin main
```

### 3. Enable GitHub Pages
1. Go to your repository settings
2. Navigate to "Pages" section
3. Select "GitHub Actions" as the source
4. The app will be deployed automatically on every push to main

### 4. Access Your App
Your todo list will be available at:
`https://YOUR_USERNAME.github.io/YOUR_REPO_NAME`

## Development

The app consists of three main files:
- `index.html` - Main HTML structure
- `style.css` - Responsive CSS styles
- `script.js` - JavaScript functionality

## CI/CD Pipeline

The GitHub Actions workflow:
1. Runs basic validation tests
2. Automatically deploys to GitHub Pages on main branch pushes
3. Validates HTML, CSS, and JavaScript files

## Mobile Responsive Features

- Flexible layout that adapts to screen size
- Touch-friendly buttons and inputs
- Optimized for mobile devices (320px and up)
- Responsive typography and spacing