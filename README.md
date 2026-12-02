# Expense Tracker

A full-stack personal finance web app built with the MERN stack. Sign up, log your income and expenses, and see where your money goes through a dashboard with interactive charts. Export your records to Excel whenever you need them.


## Features

**Account**
- Sign up and log in with JWT-based authentication
- Protected routes: only logged-in users can see their data
- Each user sees only their own records

**Dashboard**
- Summary cards for Total Balance, Total Income and Total Expenses
- Recent transactions list combining the latest income and expense entries
- Charts for income and expense trends (bar, pie and line)

**Income and Expenses**
- Add, view and delete income sources
- Add, view and delete categorized expenses
- Hover-to-delete on every card
- Export income and expense records to Excel (`.xlsx`)

**Experience**
- Fully responsive layout for phones, tablets and desktops
- Sidebar navigation: Dashboard, Income, Expenses, Logout

## Tech Stack

| Layer          | Technology                      |
| -------------- | ------------------------------- |
| Frontend       | React, Vite, Tailwind CSS       |
| Backend        | Node.js, Express.js             |
| Database       | MongoDB Atlas (Mongoose ODM)    |
| Authentication | JSON Web Tokens (JWT), bcrypt   |
| Charts         | Recharts                        |
| Excel export   | xlsx                            |

## Project Structure

```
Expense-Tracker/
├── backend/
│   ├── config/          # Database connection
│   ├── controllers/     # Request handlers (auth, income, expense, dashboard)
│   ├── middleware/      # JWT auth middleware
│   ├── models/          # Mongoose schemas (User, Income, Expense)
│   ├── routes/          # Express route definitions
│   ├── server.js        # App entry point
│   └── .env             # Backend environment variables (not committed)
├── frontend/
│   ├── src/
│   │   ├── components/  # Reusable UI (cards, charts, layout)
│   │   ├── pages/       # Login, Signup, Dashboard, Income, Expense
│   │   ├── utils/       # API helpers, formatters
│   │   └── App.jsx
│   └── .env             # Frontend environment variables (not committed)
└── README.md
```

> The layout above is the conventional structure for this stack. Adjust it if your folders are named differently.

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or later
- npm (comes with Node.js)
- A [MongoDB Atlas](https://www.mongodb.com/atlas) cluster, or a local MongoDB instance
- Git

### 1. Clone the repository

```bash
git clone https://github.com/akritiraicse/Expense-Tracker.git
cd Expense-Tracker
```

### 2. Set up the backend

```bash
cd backend
npm install
```

Create a `.env` file in `backend/` (see [Environment Variables](#environment-variables)), then start the server:

```bash
npm run dev
```

The API runs at `http://localhost:8000`.

### 3. Set up the frontend

Open a second terminal:

```bash
cd frontend
npm install
```

Create a `.env` file in `frontend/`, then start the dev server:

```bash
npm run dev
```

The app runs at `http://localhost:5173`.

## Environment Variables

**`backend/.env`**

| Variable     | Description                                      | Example                              |
| ------------ | ------------------------------------------------ | ------------------------------------ |
| `PORT`       | Port the API listens on                          | `8000`                               |
| `MONGO_URI`  | MongoDB connection string                        | `mongodb+srv://user:pass@cluster/db` |
| `JWT_SECRET` | Long random string used to sign tokens           | `change_me_to_a_long_random_string`  |
| `CLIENT_URL` | Frontend origin allowed by CORS                  | `http://localhost:5173`              |

**`frontend/.env`**

| Variable       | Description              | Example                 |
| -------------- | ------------------------ | ----------------------- |
| `VITE_API_URL` | Base URL of the backend  | `http://localhost:8000` |

Never commit `.env` files. Make sure they are listed in `.gitignore`.

## Available Scripts

| Location    | Command           | What it does                         |
| ----------- | ----------------- | ------------------------------------ |
| `backend/`  | `npm run dev`     | Start the API with auto-reload       |
| `backend/`  | `npm start`       | Start the API in production mode     |
| `frontend/` | `npm run dev`     | Start the Vite dev server            |
| `frontend/` | `npm run build`   | Create a production build            |
| `frontend/` | `npm run preview` | Preview the production build locally |

## API Reference

All routes except register and login require the header `Authorization: Bearer <token>`.

### Auth

| Method | Endpoint             | Description                      |
| ------ | -------------------- | -------------------------------- |
| POST   | `/api/auth/register` | Create an account                |
| POST   | `/api/auth/login`    | Log in and receive a JWT         |
| GET    | `/api/auth/me`       | Get the logged-in user's profile |

### Dashboard

| Method | Endpoint         | Description                                  |
| ------ | ---------------- | -------------------------------------------- |
| GET    | `/api/dashboard` | Balance, totals, chart data, recent items    |

### Income

| Method | Endpoint              | Description                  |
| ------ | --------------------- | ---------------------------- |
| POST   | `/api/income`         | Add an income entry          |
| GET    | `/api/income`         | List all income entries      |
| DELETE | `/api/income/:id`     | Delete an income entry       |
| GET    | `/api/income/export`  | Download income as Excel     |

### Expenses

| Method | Endpoint               | Description                  |
| ------ | ---------------------- | ---------------------------- |
| POST   | `/api/expense`         | Add an expense               |
| GET    | `/api/expense`         | List all expenses            |
| DELETE | `/api/expense/:id`     | Delete an expense            |
| GET    | `/api/expense/export`  | Download expenses as Excel   |

> Update the endpoint paths if your routes differ.

## Authentication Flow

1. The user registers or logs in. The server verifies the credentials and returns a signed JWT.
2. The frontend stores the token and sends it in the `Authorization` header on every request.
3. Auth middleware on the backend verifies the token and attaches the user to the request.
4. Invalid or expired tokens return `401`, and the user is redirected to the login page.

Passwords are hashed before they are stored and are never returned by the API.

## Deployment

A common setup for this stack:

- **Database:** MongoDB Atlas. Allow your host's IP in Network Access.
- **Backend:** Render, Railway or any Node host. Set the backend environment variables in the host's dashboard.
- **Frontend:** Vercel or Netlify. Set `VITE_API_URL` to your deployed backend URL, build command `npm run build`, output directory `dist`.
- Set `CLIENT_URL` on the backend to your deployed frontend URL so CORS allows it.

## Roadmap

- [ ] Dark mode toggle
- [ ] Budget limits per category
- [ ] PDF export for reports
- [ ] Monthly summary emails

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a pull request

## License

Distributed under the MIT License. Add a `LICENSE` file to the repository root to make this official.

## Author

**Akriti Rai**
GitHub: [@akritiraicse](https://github.com/akritiraicse)