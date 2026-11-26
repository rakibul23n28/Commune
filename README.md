# Commune

Commune is a full-stack community platform for discovering communities, sharing posts and listings, organizing events, collaborating across communes, selling products, chatting in real time, and managing memberships.

![Commune](./uploads/LOGO.jpg)

## Features

- Email/password and social authentication, account verification, and JWT-based sessions
- Public and private communes with admin, moderator, and member roles
- Commune discovery, search, interests, reviews, and join requests
- Rich blog posts, dynamic listings, tags, comments, likes, and dislikes
- Event creation, editing, image uploads, and commune-to-commune event collaborations
- E-commerce communes with products, a shopping cart, and order history
- Commune-wide and direct real-time chat powered by Socket.IO
- Member management and collaboration requests
- Profile management and user interest preferences
- Responsive React interface styled with Tailwind CSS

## Tech Stack

**Frontend**

- React 19
- React Router
- Tailwind CSS
- Axios
- Socket.IO Client
- Quill / CKEditor
- Google and Facebook OAuth components

**Backend**

- Node.js
- Express
- Vite Express
- MySQL 2
- JWT
- bcrypt
- Nodemailer
- Multer
- Socket.IO

**Development**

- Vite
- Nodemon
- PostCSS

## Project Structure

```text
commune/
├── src/
│   ├── client/
│   │   ├── components/       # Shared UI and layout components
│   │   ├── context/          # Authentication, membership, and chat state
│   │   ├── pages/            # Application pages and routes
│   │   └── utils/            # Route guards and client helpers
│   └── server/
│       ├── config/           # MySQL and Socket.IO configuration
│       ├── controllers/      # Request and business logic
│       ├── middleware/       # Authentication middleware
│       └── routes/           # Express API route definitions
├── uploads/                  # Locally stored uploaded media
├── project.sql               # MySQL database schema
├── package.json
├── tailwind.config.js
└── vite.config.js
```

## Prerequisites

- Node.js 18 or later
- npm
- MySQL 8 or compatible MariaDB server
- A Gmail account or another SMTP provider for account verification emails
- Google and Facebook OAuth applications if social login is used

## Installation

### 1. Clone the repository

```bash
git clone <repository-url>
cd Commune
```

### 2. Install dependencies

```bash
npm install
```

### 3. Create the MySQL database

Start MySQL, then create a database:

```sql
CREATE DATABASE commune;
```

Import the supplied schema:

```bash
mysql -u root -p commune < project.sql
```

On Windows PowerShell, use the MySQL executable directly if shell input redirection is not available:

```powershell
mysql --user=root --password commune --execute="source project.sql"
```

The schema creates the users, communes, membership, posts, comments, reactions, events, collaborations, chat, products, cart, order, and review tables.

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
# Server
PORT=5000
HOST=0.0.0.0

# MySQL
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=commune

# Authentication
JWT_SECRET=replace_with_a_long_random_secret

# Account verification email
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_EMAIL=your_email@example.com
SMTP_PASSWORD=your_smtp_app_password
EMAIL_USER=your_email@example.com
CLIENT_URL=http://localhost:5000
```

Environment variable reference:

| Variable | Description |
| --- | --- |
| `PORT` | Express and Vite Express server port; defaults to `5000` |
| `HOST` | Server bind address; defaults to `0.0.0.0` |
| `DB_HOST` | MySQL host; defaults to `localhost` |
| `DB_USER` | MySQL user; defaults to `root` |
| `DB_PASSWORD` | MySQL password; defaults to `password` |
| `DB_NAME` | MySQL database name; defaults to `testdb` |
| `JWT_SECRET` | Secret used to sign authentication and verification JWTs |
| `SMTP_HOST` | SMTP server hostname |
| `SMTP_PORT` | SMTP server port |
| `SMTP_EMAIL` | SMTP account username |
| `SMTP_PASSWORD` | SMTP account password or app password |
| `EMAIL_USER` | Sender address for verification email |
| `CLIENT_URL` | Public application URL used in verification links |

### 5. Configure OAuth providers

Google and Facebook OAuth client IDs are currently defined in the login and registration pages. Replace the existing app IDs in:

- `src/client/pages/Login.jsx`
- `src/client/pages/Register.jsx`

Add the application callback/origin URLs in the respective provider consoles. Keep real credentials outside source control by moving the IDs to environment variables before deploying.

## Running the Application

Start the combined Express and Vite development server:

```bash
npm run dev
```

Open:

```text
http://localhost:5000
```

Vite proxies `/api` requests to the same Express server, and Socket.IO runs on the HTTP server created for the application.

## Production Build

Build the React client and start the production server:

```bash
npm run build
npm start
```

Set `PORT`, `HOST`, database credentials, SMTP settings, and `JWT_SECRET` in the production environment.

## API Overview

The Express API is grouped under the following prefixes:

| Prefix | Purpose |
| --- | --- |
| `/api/auth` | Registration, login, logout, verification, and token validation |
| `/api/user` | Profiles, interests, and user commune information |
| `/api/commune` | Commune CRUD, membership, posts, listings, events, products, reviews, and search |
| `/api/post` | Comments and reactions |
| `/api/collaboration` | Post and event collaboration requests |
| `/api/chat` | Commune/direct chat history and message endpoints |
| `/api/cart` | Cart and order operations |
| `/api/upload-image` | Rich-text image uploads |
| `/api/products` | Cross-commune product discovery |
| `/api/search` | Global commune and content search |

Uploaded files are stored locally in `uploads/` by Multer and are organized by profile, commune, event, product, and post/editor image.

## Database Overview

The primary entities in `project.sql` include:

- `users` and `user_interests`
- `communes` and `commune_memberships`
- `posts`, `post_attributes`, `comments`, and `reactions`
- `events` and commune collaborations
- `chats`, `messages`, and individual chat messages
- `products`, `cart`, `orders`, and `order_items`
- `commune_reviews`

Foreign keys use cascading deletes for dependent commune, post, membership, and chat records.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the server with Nodemon and Vite development integration |
| `npm run build` | Create the Vite production build |
| `npm start` | Start the application in production mode |

## Troubleshooting

- **Database connection exits on startup:** verify MySQL is running and the `DB_*` values match the database created from `project.sql`.
- **Verification emails are not sent:** use a valid SMTP provider and an app password if the provider requires it.
- **Social login fails:** replace the development OAuth IDs with your own application IDs and configure the allowed origins.
- **Socket connections fail:** keep `localhost:5000` aligned with `PORT`, or update the Socket.IO URLs in `src/client/context/ChatContext.jsx` and `src/client/pages/ChatPage.jsx`.
- **Uploaded images are missing:** ensure the server has write access to `uploads/` and preserve the upload subdirectories used by the application.
