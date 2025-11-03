# Getting Started

This guide will help you set up and run the WikiTestRepo application on your local machine.

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v14.0.0 or higher)
- **npm** (v6.0.0 or higher)
- **Git** (v2.0.0 or higher)

## Installation Steps

### 1. Clone the Repository

```bash
git clone git@github.com:rorourke688/WikiTestRepo.git
cd WikiTestRepo
```

### 2. Install Dependencies

```bash
npm install
```

This will install all required packages, including:
- Express.js (v4.18.2)
- All transitive dependencies

### 3. Start the Server

```bash
npm start
```

You should see the following output:
```
Server is running on http://localhost:3001
```

### 4. Access the Application

Open your web browser and navigate to:
```
http://localhost:3001
```

You should see the WikiTestRepo welcome page with a gradient background.

## Installation Flow Diagram

```
┌─────────────────┐
│  Clone Repo     │
│  via Git        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Navigate to    │
│  Project Dir    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  npm install    │
│                 │
│  Downloads:     │
│  • Express.js   │
│  • Dependencies │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  npm start      │
│                 │
│  Launches:      │
│  • Node.js      │
│  • Express      │
│  • Server:3001  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Application    │
│  Running!       │
└─────────────────┘
```

## Project Structure

After installation, your project directory will look like this:

```
WikiTestRepo/
├── .git/                    # Git repository data
├── .gitignore              # Git ignore rules
├── node_modules/           # Installed npm packages
│   ├── express/
│   └── ... (68 other packages)
├── index.html              # Frontend HTML file
├── package.json            # Project configuration
├── package-lock.json       # Locked dependencies
└── server.js               # Express server
```

## Quick Start Commands

| Command | Description |
|---------|-------------|
| `npm install` | Install all dependencies |
| `npm start` | Start the development server |
| `git status` | Check git repository status |
| `git pull` | Update to latest version |

## Development Workflow

```
┌──────────────────────────────────────────────────────┐
│              Development Cycle                        │
└──────────────────────────────────────────────────────┘

    1. Edit Files
         │
         ├── index.html (Frontend changes)
         ├── server.js (Backend changes)
         └── package.json (Dependencies)
         │
         ▼
    2. Test Locally
         │
         └── npm start
         │
         ▼
    3. Verify Changes
         │
         └── http://localhost:3001
         │
         ▼
    4. Commit & Push
         │
         ├── git add .
         ├── git commit -m "message"
         └── git push
```

## Troubleshooting

### Port Already in Use

If port 3001 is already in use, you'll see an error. To fix this:

1. **Find the process using port 3001:**
   ```bash
   lsof -i :3001
   ```

2. **Kill the process:**
   ```bash
   kill -9 <PID>
   ```

3. **Or change the port in `server.js`:**
   ```javascript
   const PORT = 3002; // Change to available port
   ```

### Dependencies Not Installing

If `npm install` fails:

1. **Clear npm cache:**
   ```bash
   npm cache clean --force
   ```

2. **Delete node_modules and try again:**
   ```bash
   rm -rf node_modules package-lock.json
   npm install
   ```

3. **Check Node.js version:**
   ```bash
   node --version
   npm --version
   ```

### Server Won't Start

If the server fails to start:

1. **Check for syntax errors:**
   ```bash
   node server.js
   ```

2. **Ensure all files exist:**
   ```bash
   ls -la
   ```

3. **Verify package.json is valid:**
   ```bash
   cat package.json
   ```

## Next Steps

Once you have the application running:

1. Review the [Architecture](Architecture) to understand the system design
2. Check the [API Documentation](API-Documentation) for available endpoints
3. Read the [Deployment Guide](Deployment-Guide) for production deployment

## Configuration

### Environment Variables

Currently, the application uses hard-coded configuration. For advanced setup, you can add a `.env` file:

```env
PORT=3001
NODE_ENV=development
```

Then update `server.js` to use environment variables:

```javascript
const PORT = process.env.PORT || 3001;
```

## Version Information

- **Current Version:** 1.0.0
- **Node.js Required:** >= 14.0.0
- **npm Required:** >= 6.0.0

---
[Back to Home](Home)
