# Setup Instructions

This guide will help you set up and run the Task Manager application on your local machine.

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v14.0.0 or higher) - [Download](https://nodejs.org/)
- **npm** (comes with Node.js) or **yarn**
- **MongoDB Atlas account** (free) - [Sign up](https://www.mongodb.com/cloud/atlas) OR **Local MongoDB installation**
- **Git** - [Download](https://git-scm.com/)
- **Code Editor** (VS Code recommended) - [Download](https://code.visualstudio.com/)

## Installation Steps

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/task-manager-fullstack.git
cd task-manager-fullstack
```

### Step 2: Backend Setup

#### 2.1 Navigate to Backend Directory
```bash
cd backend
```

#### 2.2 Install Dependencies
```bash
npm install
```

This will install:
- express
- mongoose
- bcryptjs
- jsonwebtoken
- cors
- dotenv
- nodemon (dev dependency)

#### 2.3 Configure Environment Variables

Create a `.env` file in the `backend` directory:

```bash
# Windows
copy .env.example .env

# Mac/Linux
cp .env.example .env
```

Edit `.env` file with your configuration:

```env
PORT=5000
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/taskmanager?retryWrites=true&w=majority
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
NODE_ENV=development
```

**Important Notes:**
- Replace `username` and `password` with your MongoDB Atlas credentials
- If your password contains special characters (`@`, `:`, `/`, etc.), URL-encode them:
  - `@` → `%40`
  - `:` → `%3A`
  - `/` → `%2F`
- For **local MongoDB**: Use `mongodb://127.0.0.1:27017/taskmanager`
- Generate a strong JWT_SECRET: You can use an online generator or run:
  ```bash
  node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
  ```

#### 2.4 Start Backend Server

Development mode (with auto-reload):
```bash
npm run dev
```

Production mode:
```bash
npm start
```

You should see:
```
Server running on port 5000
Environment: development
MongoDB Connected: cluster0.xxxxx.mongodb.net
```

The backend API is now running at: `http://localhost:5000`

---

### Step 3: Frontend Setup

Open a **new terminal window** (keep backend running).

#### 3.1 Navigate to Frontend Directory
```bash
cd frontend
```

#### 3.2 Install Dependencies
```bash
npm install
```

This will install:
- react
- react-dom
- react-router-dom
- axios
- lucide-react
- tailwindcss
- vite

#### 3.3 Configure Environment Variables

Create a `.env` file in the `frontend` directory:

```bash
# Windows
copy .env.example .env

# Mac/Linux
cp .env.example .env
```

Edit `.env` file:

```env
VITE_API_URL=http://localhost:5000/api
```

**Note:** For production deployment, change this to your deployed backend URL.

#### 3.4 Start Frontend Development Server

```bash
npm run dev
```

You should see:
```
VITE v7.2.1  ready in 500 ms

➜  Local:   http://localhost:5173/
➜  Network: use --host to expose
```

The frontend is now running at: `http://localhost:5173`

---

## Step 4: Verify Installation

1. **Open your browser** and navigate to `http://localhost:5173`
2. You should see the **Login page**
3. Click "Register" to create a new account
4. After registration, you'll be automatically logged in to the **Dashboard**

### Test the Application

1. **Register a new user:**
   - Name: Test User
   - Email: test@example.com
   - Password: password123

2. **Create a task:**
   - Click "New Task" button
   - Fill in title and description
   - Save

3. **Test CRUD operations:**
   - Edit a task
   - Mark as completed
   - Delete a task

4. **Test search and filter:**
   - Create multiple tasks
   - Use search bar
   - Filter by status

5. **Test logout:**
   - Click logout button
   - Verify you're redirected to login page

---

## MongoDB Atlas Setup (Detailed)

If you don't have MongoDB Atlas set up:

### 1. Create Account
- Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
- Sign up for a free account

### 2. Create Cluster
- Click "Build a Database"
- Choose "FREE" (M0 Sandbox)
- Select a cloud provider and region closest to you
- Click "Create Cluster"

### 3. Create Database User
- Go to "Database Access" in left sidebar
- Click "Add New Database User"
- Choose "Password" authentication
- Username: `taskmanager`
- Password: Generate secure password (save it!)
- Database User Privileges: "Read and write to any database"
- Click "Add User"

### 4. Configure Network Access
- Go to "Network Access" in left sidebar
- Click "Add IP Address"
- Click "Allow Access from Anywhere" (for development)
- Click "Confirm"

**Security Note:** For production, restrict to specific IP addresses.

### 5. Get Connection String
- Go to "Database" in left sidebar
- Click "Connect" on your cluster
- Choose "Connect your application"
- Copy the connection string
- Replace `<password>` with your database user password
- Add `/taskmanager` before the `?` to specify database name

Example:
```
mongodb+srv://taskmanager:YourPassword123@cluster0.xxxxx.mongodb.net/taskmanager?retryWrites=true&w=majority
```

---

## Troubleshooting

### Backend Issues

#### Port Already in Use
```
Error: listen EADDRINUSE: address already in use :::5000
```

**Solution:**
```bash
# Windows
netstat -ano | findstr :5000
taskkill /PID <PID> /F

# Mac/Linux
lsof -ti:5000 | xargs kill -9

# Or change port in backend/.env
PORT=5001
```

#### MongoDB Connection Failed
```
Error: connect ECONNREFUSED
```

**Solutions:**
1. Check MongoDB URI in `.env`
2. Ensure MongoDB Atlas IP whitelist includes your IP
3. Verify database user credentials
4. Check if special characters in password are URL-encoded
5. For local MongoDB, ensure MongoDB service is running

#### JWT Secret Missing
```
Error: JWT_SECRET is not defined
```

**Solution:** Ensure `.env` file exists and has `JWT_SECRET` defined

---

### Frontend Issues

#### Module Not Found
```
Error: Cannot find module 'axios'
```

**Solution:**
```bash
cd frontend
rm -rf node_modules package-lock.json
npm install
```

#### API Connection Refused
```
Error: Network Error
```

**Solutions:**
1. Ensure backend is running on port 5000
2. Check `VITE_API_URL` in `frontend/.env`
3. Verify CORS is enabled in backend
4. Check browser console for errors

#### Build Errors
```
Error: Failed to build
```

**Solution:**
```bash
npm run build
# Check for syntax errors in code
```

---

## Project Structure

```
task-manager/
├── backend/
│   ├── config/
│   │   └── db.js              # Database connection
│   ├── middleware/
│   │   └── auth.js            # JWT authentication middleware
│   ├── models/
│   │   ├── User.js            # User model with password hashing
│   │   └── Task.js            # Task model
│   ├── routes/
│   │   ├── auth.js            # Authentication routes
│   │   └── tasks.js           # Task CRUD routes
│   ├── .env                   # Environment variables (create this)
│   ├── .gitignore            # Git ignore file
│   ├── package.json          # Backend dependencies
│   └── server.js             # Express server entry point
│
├── frontend/
│   ├── public/
│   │   └── vite.svg
│   ├── src/
│   │   ├── components/
│   │   │   ├── Login.jsx     # Login page component
│   │   │   ├── Register.jsx  # Registration page component
│   │   │   ├── Dashboard.jsx # Main dashboard component
│   │   │   └── TaskModal.jsx # Task create/edit modal
│   │   ├── utils/
│   │   │   └── api.js        # Axios API client
│   │   ├── App.jsx           # Main app component
│   │   ├── main.jsx          # React entry point
│   │   └── index.css         # Tailwind CSS imports
│   ├── .env                  # Environment variables (create this)
│   ├── .gitignore           # Git ignore file
│   ├── index.html           # HTML template
│   ├── package.json         # Frontend dependencies
│   ├── tailwind.config.js   # Tailwind configuration
│   ├── postcss.config.js    # PostCSS configuration
│   └── vite.config.js       # Vite configuration
│
├── README.md                 # Project documentation
├── API_DOCUMENTATION.md      # API endpoints documentation
├── SCALABILITY_NOTES.md      # Production deployment guide
└── SETUP_INSTRUCTIONS.md     # This file
```

---

## Running Tests

### Backend API Tests (using Postman)

1. Import `postman_collection.json` into Postman
2. Set collection variable `baseUrl` to `http://localhost:5000/api`
3. Run the collection:
   - Register User → saves token automatically
   - Login User → updates token
   - Create Task
   - Get All Tasks
   - Update Task
   - Delete Task

### Manual Testing Checklist

- [ ] User can register with valid data
- [ ] User cannot register with existing email
- [ ] User can login with correct credentials
- [ ] User cannot login with wrong credentials
- [ ] Dashboard shows user profile
- [ ] User can create a task
- [ ] User can view all tasks
- [ ] User can edit a task
- [ ] User can delete a task
- [ ] Search functionality works
- [ ] Filter by status works
- [ ] User can logout
- [ ] Protected routes require authentication
- [ ] Validation errors display correctly

---

## Building for Production

### Frontend Build

```bash
cd frontend
npm run build
```

Output will be in `frontend/dist/` directory.

### Backend Production Mode

```bash
cd backend
NODE_ENV=production npm start
```

Or use PM2 for process management:
```bash
npm install -g pm2
pm2 start server.js --name task-manager-api
```

---

## Development Tips

### Hot Reload
Both frontend and backend have hot reload enabled:
- Frontend: Vite automatically reloads on file changes
- Backend: Nodemon restarts server on file changes

### Debugging
- Backend: Add `console.log()` statements
- Frontend: Use React DevTools and browser console
- Database: Use MongoDB Compass to view data

### Code Formatting
```bash
# Format code with Prettier (if installed)
npx prettier --write "**/*.{js,jsx,json,css,md}"
```

---

## Additional Resources

- [React Documentation](https://react.dev/)
- [Express.js Guide](https://expressjs.com/)
- [MongoDB Manual](https://docs.mongodb.com/)
- [TailwindCSS Docs](https://tailwindcss.com/docs)
- [JWT.io](https://jwt.io/) - JWT debugger
- [Postman Learning](https://learning.postman.com/)

---

## Getting Help

If you encounter any issues:

1. Check the error message carefully
2. Review this setup guide
3. Check the troubleshooting section
4. Search for the error on Stack Overflow
5. Check GitHub Issues (if repository is public)

---

## Next Steps

After successful setup:

1. Read `API_DOCUMENTATION.md` for API details
2. Review `SCALABILITY_NOTES.md` for production deployment
3. Explore the codebase and understand the architecture
4. Try adding new features (task categories, due dates, etc.)
5. Deploy to production (Vercel + Render/Railway)

---

**Happy Coding! 🚀**