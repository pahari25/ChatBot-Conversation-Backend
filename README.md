# AWWA Dashboard - Google Sheets API Backend

Backend that fetches data from a **private** Google Sheet and exposes it to the AWWA dashboard.

**Flow:** Dashboard → This API → Google Sheets API

---

## Quick Setup

### 1. Install dependencies

```bash
cd backend
npm install
```

### 2. Create Google Cloud Service Account

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project (or select existing)
3. **APIs & Services** → **Enable APIs** → Enable **Google Sheets API**
4. **IAM & Admin** → **Service Accounts** → **Create Service Account**
5. Name it (e.g. `awwa-sheets-reader`) → Create
6. **Keys** → **Add Key** → **Create new key** → **JSON** → Download

### 3. Share your Google Sheet

- Open your sheet
- Click **Share**
- Add the service account email (e.g. `awwa-sheets-reader@your-project.iam.gserviceaccount.com`)
- Give **Viewer** access

### 4. Configure environment

```bash
cp .env.example .env
```

Edit `.env`:

| Variable | Description |
|----------|-------------|
| `GOOGLE_CREDENTIALS` | Full JSON string (single line) **or** path to the JSON file |
| `SPREADSHEET_ID` | From URL: `docs.google.com/spreadsheets/d/SPREADSHEET_ID/edit` |
| `API_KEY` | (Optional) Secret key for `X-Api-Key` header |
| `ALLOWED_ORIGINS` | (Optional) CORS origins, e.g. `https://your-dashboard.netlify.app` |

### 5. Run the server

```bash
npm start
```

API: `http://localhost:3001/api/conversations` (returns CSV)

---

## API Endpoints

| Endpoint | Auth | Returns |
|----------|------|---------|
| `GET /health` | None | `{ status: "ok" }` |
| `GET /api/conversations` | API key (if set) | CSV (default) |
| `GET /api/conversations?format=json` | API key (if set) | JSON |
| `GET /api/data` | API key (if set) | CSV |

**With API key:**
```
X-Api-Key: your_secret_api_key
# or
?api_key=your_secret_api_key
```

---

## Dashboard Configuration

In `awwa-conversations.html`, set the backend URL (or use the default):

```javascript
const API_BASE_URL = 'http://localhost:3001';  // or https://your-api.railway.app
const DATA_PATHS = [
  API_BASE_URL + '/api/conversations',
  'Badi-Didi - Sheet2.csv',
  '../Badi-Didi - Sheet2.csv',
  'webhook-data.json'
];
```

If using API key, the dashboard sends it in the `X-Api-Key` header.

---

## Deploy (Railway / Render / Heroku)

1. Set environment variables in your hosting dashboard
2. For `GOOGLE_CREDENTIALS`, paste the full JSON (ensure no line breaks in the value)
3. Set `ALLOWED_ORIGINS` to your dashboard URL (e.g. `https://awwa-dashboard.netlify.app`)

---

## Sheet Format

First row = headers. Expected columns:

- `chat_id`, `message_id`, `role`, `coversation` (or `conversation`), `created_at`, `location`
