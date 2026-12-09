# AccessAble — frontend

Vite + React + TypeScript.

```bash
cp .env.example .env    # set VITE_API_URL, and VITE_USE_MOCKS=false once the API is up
npm install
npm run dev             # http://localhost:5173
npm run build           # type-check + production build to dist/
```

| Route | Page |
|---|---|
| `/` | Landing |
| `/browse?type=&q=` | Browse with faceted filters |
| `/opportunities/:id` | Listing + detail + AI guide |
| `/signup` | 4-step access profile |
| `/post` | Employer posting form |

- **API contract:** `src/types/*` and the typed functions in `src/services/*`. The client is in `src/services/apiClient.ts`.
- **Mocks:** `src/mocks/*` are used when `VITE_USE_MOCKS=true`. They persist to localStorage.
- **Styles:** each page injects its own stylesheet (`main.css` or `browse.css`) through `usePageTheme`, because the two design systems share class names.
- **Deploying:** the app uses client-side routing, so configure the host to serve `index.html` for unknown paths.
