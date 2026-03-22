# CV MASTER

**AI-Powered CV Analysis SaaS Platform**

Upload your resume, get an instant AI-driven analysis with scoring, strengths, weaknesses, market fit, and a personalized action plan delivered to your inbox.

![CV MASTER](https://img.shields.io/badge/Status-Live-10B981?style=flat-square) ![License](https://img.shields.io/badge/License-MIT-2563EB?style=flat-square)

---

## Features

- **AI Scoring** — Get a precise 0–100 score with detailed explanation
- **Strength Analysis** — Discover your top 5 professional strengths
- **Weakness Detection** — Pinpoint areas that need improvement
- **Career Summary** — Concise overview of your professional trajectory
- **Market Fit** — See which industries and roles match your profile
- **Action Plan** — 3 concrete next steps personalized for you
- **Email Reports** — Full analysis delivered to your inbox

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML, Tailwind CSS, Vanilla JS |
| Auth | Supabase (Email/Password + Google OAuth) |
| Backend | n8n Automation Workflow |
| AI Engine | GPT-4o via n8n LangChain |
| Storage | Google Drive, Google Sheets |

## Pages

| Page | Description |
|------|-------------|
| `index.html` | Landing page — hero, features, testimonials, CTA |
| `login.html` | Sign in with email or Google |
| `signup.html` | Create account with password strength indicator |
| `dashboard.html` | Upload CV (drag & drop) + analysis history |

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/squallexe12/cv-master.git
cd cv-master
```

### 2. Configure credentials

Copy the example config and fill in your credentials:

```bash
cp config.example.js config.js
```

Edit `config.js` with your values:

```js
const CONFIG = {
  SUPABASE_URL: 'your-supabase-url',
  SUPABASE_ANON_KEY: 'your-supabase-anon-key',
  WEBHOOK_URL: 'your-n8n-webhook-url',
};
```

### 3. Set up Supabase

1. Create a project at [supabase.com](https://supabase.com)
2. Enable **Email/Password** auth (enabled by default)
3. Enable **Google OAuth** under Authentication > Providers > Google
4. Add your Google Cloud OAuth Client ID and Secret

### 4. Set up n8n Workflow

1. Import the CV analysis workflow into your n8n instance
2. Configure Google Drive, Google Sheets, Gmail, and OpenAI credentials
3. Activate the workflow and copy the webhook URL into `config.js`

### 5. Run locally

Open `index.html` in your browser, or serve with any static server:

```bash
npx serve .
```

## How It Works

```
User uploads CV (PDF)
        ↓
  n8n Webhook receives data
        ↓
  CV stored in Google Drive
        ↓
  Text extracted from PDF
        ↓
  GPT-4o analyzes CV
        ↓
  Results saved to Google Sheets
        ↓
  Analysis report emailed to user
```

## Project Structure

```
cv-master/
├── index.html          # Landing page
├── login.html          # Login page
├── signup.html         # Signup page
├── dashboard.html      # Dashboard with CV upload
├── config.example.js   # Config template (safe to commit)
├── config.js           # Real credentials (gitignored)
├── logo.png            # Brand logo
└── .gitignore
```

## License

MIT
