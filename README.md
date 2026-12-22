# News App — Auth API

A lightweight Node.js / Express backend that handles user sign-up and login for a news application, backed by MongoDB and deployed as a Vercel serverless function.

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.x-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose%206-47A248?logo=mongodb&logoColor=white)
![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-000000?logo=vercel&logoColor=white)

## Features

- **Sign up** — creates a user (full name, email, password) and rejects duplicate emails
- **Log in** — looks up a user by email and password and returns the account on success
- Input checks with clear JSON messages (`"Please enter data"`, `"User already exist"`, `"User not found"`)
- CORS enabled so a separate frontend (e.g. a React news reader) can call the API
- Configuration through environment variables (`dotenv`)
- Vercel-ready: `vercel.json` routes all requests to the Express app via `@vercel/node`

## Tech stack

| Layer | Technology |
| --- | --- |
| Runtime | Node.js |
| Web framework | Express ^4.18.2 |
| Database | MongoDB with Mongoose ^6.7.1 |
| Middleware | cors ^2.8.5 |
| Config | dotenv ^16.0.3 |
| Dev tooling | nodemon ^2.0.20 |
| Hosting | Vercel (`@vercel/node`) |

## Project structure

```
News_API_App/
├── index.js        # Express app: DB connection, routes, server start
├── db/
│   ├── User.js     # Mongoose User model (Full_name, email, password)
│   └── config.js   # Legacy connection file (currently unused)
├── public/
├── vercel.json     # Vercel build + routing config
└── package.json
```

## Getting started

### Prerequisites

- Node.js (LTS recommended) and npm
- A MongoDB database (local or MongoDB Atlas)

### Installation

```bash
git clone https://github.com/Ritikpcl/News_API_App.git
cd News_API_App
npm install
```

### Environment variables

Create a `.env` file in the project root (see `.env.example`):

| Name | Description |
| --- | --- |
| `Data_Base` | MongoDB connection string |
| `PORT` | Port for the local server (optional, defaults to `5000`) |

### Run

```bash
npm run dev     # start with nodemon (auto-reload)
npm start       # start with node
```

The API is then available at **http://localhost:5000**.

## API endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/` | Health check — returns `Working` |
| POST | `/signup` | Register a user. Body: `{ "Full_name", "email", "password" }` |
| POST | `/login` | Log in. Body: `{ "email", "password" }` — returns the user or `{ "result": "User not found" }` |

### Example

```bash
curl -X POST http://localhost:5000/signup \
  -H "Content-Type: application/json" \
  -d '{"Full_name": "Jane Doe", "email": "jane@example.com", "password": "secret123"}'
```

## Deployment

The project deploys to Vercel as-is: `vercel.json` builds `index.js` with `@vercel/node` and routes every path to it. Set `Data_Base` in the Vercel project's Environment Variables.

## Future improvements

- Hash passwords with bcrypt and stop returning them in responses
- Issue JWTs on login and protect routes with auth middleware
- Validate and sanitise request bodies (e.g. with Joi or express-validator)

## Author

**Ritik Panchal** — [GitHub](https://github.com/Ritikpcl) · [LinkedIn](https://www.linkedin.com/in/ritik-panchal-9444b0240/)
