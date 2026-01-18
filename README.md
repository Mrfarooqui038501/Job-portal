# React Job Portal

A full-featured **Job Board Application** built with **React**, **React Router v6**, **Tailwind CSS**, and **json-server** as a mock backend.

This project allows users to:

- Browse job listings
- View detailed job pages
- Add new jobs
- Edit existing jobs
- Delete jobs
- See a responsive, modern UI with loading spinners and toast notifications

Perfect for learning React Router data APIs, CRUD operations, loaders, and modern React patterns.

---

## Features

- **Home Page** – Displays recent jobs (limited to 3)
- **Jobs Page** – Full list of all jobs
- **Single Job Page** – Detailed view with delete option
- **Add Job Page** – Form to create new job listings
- **Edit Job Page** – Form to update existing jobs
- **Responsive Design** – Mobile-friendly with Tailwind CSS
- **Loading States** – Clean spinner during data fetch
- **Toast Notifications** – Success/error feedback using `react-toastify`
- **Mock REST API** – Powered by `json-server`

---

## Tech Stack

- **React 18** (Vite)
- **React Router v6** (Data Router with `createBrowserRouter`, loaders)
- **Tailwind CSS** – Utility-first styling
- **react-icons** – Font Awesome icons
- **react-spinners** – Loading spinners
- **react-toastify** – Toast notifications
- **json-server** – Mock backend API

---

## Project Structure

```
react-job-portal/
├── public/
├── src/
│   ├── components/       # Reusable components (JobListing, Spinner, Navbar)
│   ├── layouts/          # MainLayout (shared layout)
│   ├── pages/           # Route pages (Home, Jobs, JobPage, AddJob, EditJob)│              
│   ├── App.jsx           # Router configuration and CRUD functions
│   └── main.jsx
├── jobs.json               # Mock database for json-server (root level)
├── vite.config.js        # Vite proxy configuration
├── package.json
└── README.md
```

---

## Installation & Setup

### 1. Clone the repository

```bash
git clone https://gitlab.com/armanfarooqui/react-job-search-platform.git
cd react-job-portal
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start the mock backend (json-server)

```bash
npm run server
```

This runs `json-server` on port **8000** using `db.json`.

### 4. Start the React development server

In a **new terminal**:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the app.

> **Important:** Run both servers simultaneously:
>
> - `npm run server` → API (port 8000)
> - `npm run dev` → Frontend (port 3000)

---

## Scripts

```json
{
  "scripts": {
    "dev": "vite",
    "server": "json-server --watch db.json --port 8000",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

---

## API Endpoints (via json-server)

| Method | Endpoint    | Description    |
| ------ | ----------- | -------------- |
| GET    | `/jobs`     | Get all jobs   |
| GET    | `/jobs/:id` | Get single job |
| POST   | `/jobs`     | Add new job    |
| PUT    | `/jobs/:id` | Update job     |
| DELETE | `/jobs/:id` | Delete job     |

**Direct API URL:** `http://localhost:8000/jobs`

---

## Customization

- Edit `db.json` to add/remove jobs
- Modify Tailwind classes for styling
- Update toast messages in components
- Add search/filter functionality

---

## Deployment

To build for production:

```bash
npm run build
```

Then deploy the `dist/` folder to **Netlify**, **Vercel**, or any static host.

---

## Credits

Inspired by **Brad Traversy's React Crash Course 2024**.

---

## License

MIT License – feel free to use for learning or personal projects.

---

**Happy Coding! 🚀**
