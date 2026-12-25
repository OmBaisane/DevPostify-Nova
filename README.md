# DevPostify Nova

**Where Developers Build Their Identity.**

DevPostify Nova is a developer-first professional technical publishing and identity platform. It helps developers share technical knowledge, showcase their expertise, participate in focused discussions, discover useful content, and curate valuable posts.

Built with a focus on polished developer experience, maintainable architecture, secure authentication, and practical full-stack engineering.

## 🌐 Live Application

- **Live App:** https://dev-postify-nova.vercel.app/
- **GitHub Repository:** https://github.com/OmBaisane/DevPostify-Nova
- **API Health:** https://devpostify-nova-api.onrender.com/api/health

## ✨ Features

### Authentication & Security
- Registration and sign-in using email or username.
- JWT authentication with cross-domain HttpOnly cookies.
- Security headers powered by Helmet.
- Origin verification for state-changing requests.
- Rate limiting for general API traffic, authentication, and media uploads.

### Technical Publishing
- Create, edit, view, and delete technical posts.
- Markdown editor with Write and Preview modes.
- GitHub Flavored Markdown and Prism syntax highlighting.
- Five supported categories: Web Development, Architecture, DevOps, Open Source, and AI.
- Signed Cloudinary cover-image uploads.
- Private drafts with database-level access restrictions and a dedicated drafts dashboard.

### Developer Profiles
- Public developer profiles accessible by username.
- Editable bios, skills, specialties, and social links.
- GitHub, LinkedIn, and personal website links.
- Cloudinary-powered avatar uploads.
- Published-post listings with viewer-aware reaction states.

### Engagement & Notifications
- Post reactions with optimistic UI updates and concurrency protections.
- Single-level technical discussions.
- Author-only comment deletion.
- Persistent notifications for reactions and comments, excluding self-actions.
- Unread notification counters and mark-as-read actions.
- Deep links to relevant posts.

### Discovery & Bookmarks
- Latest and Top Insights feed sorting.
- Category and tag filtering.
- Search with input validation and regex safeguards.
- Bookmark and unbookmark functionality.
- Dedicated bookmarks page with viewer-aware reaction states.

### User Experience
- Dark-mode-first visual design.
- Responsive layouts and accessible mobile navigation.
- Loading skeletons, empty states, error boundaries, and toast feedback.

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js 16, React 19, TypeScript |
| Styling & UI | Tailwind CSS 4, Lucide React |
| Markdown | react-markdown, remark-gfm, Prism.js |
| Backend | Node.js, Express 5, TypeScript |
| Validation & Security | Zod, JWT, cookie-parser, Helmet, express-rate-limit |
| Database | MongoDB Atlas, Mongoose |
| Media | Cloudinary |
| Frontend Deployment | Vercel |
| Backend Deployment | Render |

## 🏗️ Architecture

```text
              Next.js Frontend
              React + TypeScript
                     |
                     | HTTPS REST API
                     | HttpOnly Cookies + CORS
                     |
                     v
              Express Backend
              TypeScript + Mongoose
                 /        \
                /          \
               v            v
        MongoDB Atlas    Cloudinary
       Application Data  Media Uploads
```

## 📁 Project Structure

```text
DevPostify-Nova/
├── frontend/
│   ├── app/
│   ├── components/
│   ├── lib/
│   └── public/
│
├── backend/
│   ├── src/
│   └── ...
│
└── README.md
```

*Note: This is a high-level overview. Refer to the repository for the complete source structure.*

## 🚀 Getting Started

### Prerequisites

- Node.js 20 or a compatible version supported by the installed dependencies.
- npm.
- MongoDB Atlas or a local MongoDB instance.
- Cloudinary account for media uploads.

### 1. Clone the Repository

```bash
git clone https://github.com/OmBaisane/DevPostify-Nova.git
cd DevPostify-Nova
```

### 2. Set Up the Backend

```bash
cd backend
npm install
```

Create a `.env` file using `backend/.env.example`.

Typical local configuration:

```env
NODE_ENV=development
PORT=5000
CLIENT_URL=http://localhost:3000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_long_random_secret
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Use the exact variable names and any additional settings documented in the actual backend environment example.

Start the backend:

```bash
npm run dev
```

### 3. Set Up the Frontend

Open a second terminal from the repository root:

```bash
cd frontend
npm install
```

Create `frontend/.env.local` using `frontend/.env.example`.

Typical local configuration:

```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

For production, configure these values with the correct deployed frontend and backend URLs.

Start the frontend:

```bash
npm run dev
```

Open http://localhost:3000 in your browser.

**Important:** Run the frontend and backend in separate terminals. Never commit real `.env` or `.env.local` files or expose private credentials.

## ⚙️ Available Scripts

Run these commands from their respective project directories. Confirm the scripts against each directory's `package.json`.

**Backend**

```bash
npm run dev
npm run type-check
npm run build
```

**Frontend**

```bash
npm run dev
npm run lint
npm run build
```

## 📡 REST API Reference

All endpoints use the `/api` prefix.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/auth/register` | Create an account |
| POST | `/auth/login` | Sign in |
| POST | `/auth/logout` | Clear the session cookie |
| GET | `/auth/me` | Retrieve authenticated user |
| GET | `/posts` | Retrieve published feed |
| GET | `/posts/:id` | Retrieve a post, subject to access rules |
| POST | `/posts` | Create a post or private draft |
| PATCH | `/posts/:id` | Update a post or publish a draft |
| DELETE | `/posts/:id` | Delete a post and dependent records |
| POST | `/posts/:id/react` | Toggle a reaction |
| GET | `/posts/:id/react` | Retrieve reaction status |
| GET | `/posts/:id/comments` | Retrieve comments |
| POST | `/posts/:id/comments` | Add a comment |
| DELETE | `/comments/:commentId` | Delete an eligible comment |
| GET | `/profile/:username` | Retrieve a developer profile |
| PATCH | `/profile` | Update the authenticated profile |
| GET | `/notifications` | Retrieve notifications |
| GET | `/notifications/unread-count` | Retrieve unread count |
| PATCH | `/notifications/:id/read` | Mark a notification as read |
| PATCH | `/notifications/read-all` | Mark all notifications as read |
| GET | `/bookmarks` | Retrieve bookmarked posts |
| POST | `/bookmarks/:postId` | Bookmark a post |
| DELETE | `/bookmarks/:postId` | Remove a bookmark |
| GET | `/search` | Search published content |
| POST | `/upload/signature` | Generate signed Cloudinary upload parameters |
| GET | `/health` | Check backend health |

## 🔐 Security Considerations

- Keep secrets in environment variables.
- Use HTTPS and correctly configured production origins.
- Configure cross-domain authentication cookies and credentialed CORS consistently.
- Keep database credentials and Cloudinary API secrets on the backend.
- Treat `NEXT_PUBLIC_*` variables as public configuration.
- Enforce upload restrictions through server-side and provider-side controls.
- Verify authentication, authorization, draft privacy, upload restrictions, and session behavior in production.

## 📌 Project Status

**DevPostify Nova V1.1 — Completed & Frozen**

Feature implementation, hardening, deployment, and release-verification milestones have been reported as complete.

No additional V1.1 features or scope expansions are planned. Future work will be treated as a separately scoped maintenance task or a new version.
