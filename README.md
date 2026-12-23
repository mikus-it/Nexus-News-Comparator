# Nexus News Comparator

A web app that shows how different news outlets report the same story. You enter a topic and choose the sources. The app finds recent articles, reads them, and uses Google Gemini to write a summary and a source-by-source comparison.

Built as a university year project (*gada projekts*) that combines web scraping with the Gemini API.

![Nexus News home page with the source selection and the search field](docs/home.png)

## Features

- **12 preset sources:** Delfi, TVNET, LSM, Jauns.lv, NRA, Apollo, TV3, LA.lv, Diena, BBC News, Reuters and CNN
- **Structured result:** a summary, a comparison of the sources and a neutral conclusion, with links to the articles used
- **Latvian and international topics:** the analysis is written in Latvian when the topic or sources are Latvian
- **History:** finished analyses are saved and can be opened again from the home page
- **Database view:** the gear button shows the stored data and lets you delete requests

## How it works

1. **Search.** Gemini looks for articles with Google Search, and a Yahoo search restricted to the chosen sources adds more links.
2. **Filter.** Home pages, category pages and duplicates are removed. Links from the chosen sources come first, and at most 10 are kept.
3. **Read.** A headless Chromium browser (Playwright) opens each article and takes the first 4,000 characters of text.
4. **Compare.** Gemini compares the texts and writes the result.
5. **Save.** The request, articles and analysis are stored in a local SQLite database.

The chosen sources are preferred, but articles from other sites can also appear in the result.

## Installation

You need [Node.js](https://nodejs.org) 22 or newer and a Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey).

1. Download the project and install its packages. This also downloads the Chromium browser used for reading articles.

   ```bash
   git clone https://github.com/mikus-it/Nexus-News-Comparator.git
   cd Nexus-News-Comparator
   npm install
   ```

2. Create a file named `.env` in the project folder:

   ```env
   GEMINI_API_KEY=your_key_here
   ```

3. Start the app and open http://localhost:3000

   ```bash
   npm run dev
   ```

The database file `database.sqlite` is created automatically on the first start.

### Production mode

`npm run dev` is all you need for normal use. To run the optimised build instead:

```bash
npm run build
NODE_ENV=production npm start
```

In Windows PowerShell, use `$env:NODE_ENV="production"; npm start` for the second line.

> **Run it only on a network you trust.** The app has no login. While it is running, other devices on the same network can use it, open the database view and delete records.

## Limitations

- The text is written by an AI model and can contain mistakes. Check the linked articles before relying on it.
- Articles behind a paywall, a cookie notice or bot protection may be read only partly or not at all.
- An analysis can take a while, because the articles are opened one after another.
- Results opened from the history do not show the list of sources beside the text.

## API

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/analyze` | Runs an analysis. Body: `{ "topic": "...", "domains": ["delfi.lv"] }` |
| `GET` | `/api/history` | Returns the 20 latest analyses |
| `GET` | `/api/admin/db` | Returns the stored records for the database view |
| `DELETE` | `/api/admin/request/:id` | Deletes a request with its articles and analysis |

## Project structure

```text
├── server.ts                    Express server: search, scraping, Gemini, database, API
├── index.html                   Page the app is loaded into
├── vite.config.ts               Vite, React and Tailwind configuration
└── src/
    ├── App.tsx                  Main page and app state
    ├── constants.ts             News sources and suggested topics
    ├── types.ts                 Shared TypeScript types
    ├── services/
    │   └── geminiService.ts     Sends the topic to the server
    └── components/
        ├── SourceSelector.tsx   Source buttons
        ├── AnalysisDisplay.tsx  Result and list of sources
        ├── HistoryList.tsx      Earlier analyses
        └── AdminPanel.tsx       Database view
```

To add a news source, add a line to `DEFAULT_NEWS_SITES` in `src/constants.ts`.

### Database

| Table | Contents |
|---|---|
| `Request` | Topic, date and chosen sources |
| `SourceArticle` | Title, link, site and text of each article |
| `AnalysisResult` | Summary, differences and conclusion |

## Built with

React 19, TypeScript, Tailwind CSS 4, Vite, Express 5, Playwright, SQLite (better-sqlite3) and the Google Gemini API (`gemini-2.5-flash-lite`).
