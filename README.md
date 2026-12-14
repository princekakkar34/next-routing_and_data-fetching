# Next.js Routing & Data Fetching

A news browsing app built with **Next.js 16, React 19 and TypeScript**, backed by an **Express and SQLite** REST API. Readers can open articles, preview images in a modal, browse an archive and filter stories by year and month.

I built this project to practise advanced App Router patterns and server-side data fetching.

## Features

- News listing and individual article pages
- Image preview in a modal that has its own URL
- Archive browsable by year, shown alongside the latest news
- Stories page with optional year and month filtering
- Not-found handling for missing articles

## Routing Patterns

| URL                      | What it shows                                          | Pattern                              |
| ------------------------ | ------------------------------------------------------ | ------------------------------------ |
| `/news`                  | All articles                                           | Route group                          |
| `/news/[slug]`           | A single article                                       | Dynamic route                        |
| `/news/[slug]/image`     | Modal when clicked, full page when opened directly     | Parallel and intercepting routes     |
| `/archive`               | Archive alongside latest news                          | Parallel routes                      |
| `/archive/[year]`        | News from a selected year                              | Dynamic route inside a parallel slot |
| `/stories/[[...filter]]` | All stories, or filtered (for example `/stories/2024/03`) | Optional catch-all route          |

## Tech Stack

| Area      | Technology              |
| --------- | ----------------------- |
| Framework | Next.js 16 (App Router) |
| UI        | React 19                |
| Language  | TypeScript              |
| Styling   | Tailwind CSS 4          |
| API       | Express.js with CORS    |
| Database  | SQLite (better-sqlite3) |

## Architecture

```
Next.js app (:3000)  ──>  Express API (:8080)  ──>  SQLite
 Server Components            /news
```

Server Components fetch article data from the API in this shape:

```ts
interface NEWS {
  slug: string;    // unique article identifier
  title: string;
  content: string;
  date: string;    // YYYY-MM-DD
  image: string;   // filename in public/images/news/
}
```

## Getting Started

**Prerequisites:** Node.js 20.9+ and npm.

```bash
git clone https://github.com/princekakkar34/next-routing_and_data-fetching.git
cd next-routing_and_data-fetching
npm install                     # frontend
npm install --prefix backend    # backend
```

Start the API in one terminal:

```bash
cd backend
npm start
```

Start the app in a second terminal, from the project root:

```bash
npm run dev
```

Then open [http://localhost:3000/news](http://localhost:3000/news).

### Other Scripts

| Command         | Purpose                     |
| --------------- | --------------------------- |
| `npm run build` | Create a production build   |
| `npm start`     | Serve the production build  |
| `npm run lint`  | Run ESLint                  |

Keep the API running during the production build, as pages may fetch data at build time.

## Project Structure (Key Files)

```
app/(content)/
  news/
    page.tsx                      # news list
    [slug]/
      page.tsx                    # article
      image/page.tsx              # full-page image
      @modal/(.)image/page.tsx    # image modal
  archive/
    @archive/page.tsx             # archive index
    @archive/[year]/page.tsx      # news by year
    @latest/default.tsx           # latest news
  stories/[[...filter]]/page.tsx  # filtered stories
components/                       # news list, modal backdrop
utils/news.ts                     # data fetching helpers
backend/                          # Express API
public/images/news/               # article images
```

## Current Limitations

The API URL is hardcoded to `http://localhost:8080`, so the app is currently set up for local development.

## License

ISC

## Author

[Prince Kakkar](https://github.com/princekakkar34)
