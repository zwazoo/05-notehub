# NoteHub

A single-page application for managing a personal collection of notes. Create, search, paginate and delete notes, with all data persisted through a REST backend.

## Features

- 📝 Create notes via a modal form with validation
- 🔍 Debounced full-text search
- 📄 Server-side pagination
- 🗑️ Delete notes
- ⚡ Server state caching, background refetching and cache invalidation with TanStack Query
- 🔔 Toast notifications for request statuses

## Tech Stack

- **React 19** + **TypeScript**
- **Vite** — build tool and dev server
- **TanStack Query** — server state management
- **Axios** — HTTP client
- **Formik** + **Yup** — form state and validation
- **React Paginate** — pagination UI
- **use-debounce** — debounced search
- **CSS Modules** + **modern-normalize** — styling
- **react-hot-toast** — notifications

## Getting Started

### Prerequisites

- Node.js 18+
- A personal API token from the [NoteHub API](https://notehub-public.goit.study/api/docs)

### Installation

```bash
npm install
```

### Environment Variables

Create a `.env` file in the project root (see `.env.example`):

```env
VITE_NOTEHUB_TOKEN=your_token_here
```

The token is sent in the `Authorization: Bearer <token>` header with every request.

### Development

```bash
npm run dev
```

The app will be available at `http://localhost:5173`.

### Production Build

```bash
npm run build
npm run preview
```

## Available Scripts

| Script            | Description                          |
| ----------------- | ------------------------------------ |
| `npm run dev`     | Start the development server         |
| `npm run build`   | Type-check and build for production  |
| `npm run preview` | Preview the production build locally |
| `npm run lint`    | Run ESLint                           |
| `npm run format`  | Format the codebase with Prettier    |

## Project Structure

```
src/
├── components/
│   ├── App/            # Application container and state
│   ├── SearchBox/      # Debounced search input
│   ├── NoteList/       # List of notes
│   ├── NoteForm/       # Create-note form (Formik + Yup)
│   ├── Modal/          # Reusable modal rendered via a portal
│   ├── Pagination/     # Pagination controls
│   ├── Loader/         # Loading indicator
│   └── ErrorMessage/   # Error state message
├── services/
│   └── noteService.ts  # Axios API layer (fetch/create/delete)
├── types/
│   └── note.ts         # Shared domain types
└── main.tsx            # Entry point and providers
```

## API

The app consumes the [NoteHub public API](https://notehub-public.goit.study/api/docs):

| Method   | Endpoint     | Description                              |
| -------- | ------------ | ---------------------------------------- |
| `GET`    | `/notes`     | List notes (`page`, `perPage`, `search`) |
| `POST`   | `/notes`     | Create a note                            |
| `DELETE` | `/notes/:id` | Delete a note by id                      |
