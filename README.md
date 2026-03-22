<p align="center">
  <img src="logo.png" alt="CV MASTER" width="280" />
</p>

<h1 align="center">CV MASTER</h1>

<p align="center">
  <strong>AI-Powered CV Analysis SaaS Platform</strong><br/>
  Upload your resume, get an instant AI-driven analysis with scoring, strengths, weaknesses, market fit, and a personalized action plan delivered to your inbox.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Live-10B981?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/AI-GPT--4o-2563EB?style=for-the-badge" alt="AI" />
  <img src="https://img.shields.io/badge/Auth-Supabase-3ECF8E?style=for-the-badge" alt="Auth" />
  <img src="https://img.shields.io/badge/Automation-n8n-EA4B71?style=for-the-badge" alt="n8n" />
  <img src="https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge" alt="License" />
</p>

---

## Preview

### Landing Page
<p align="center">
  <img src="screenshots/landing.png" alt="Landing Page" width="100%" style="border-radius: 12px;" />
</p>

### Authentication
<p align="center">
  <img src="screenshots/login.png" alt="Login" width="48%" />
  &nbsp;&nbsp;
  <img src="screenshots/signup.png" alt="Signup" width="48%" />
</p>

### Dashboard
<p align="center">
  <img src="screenshots/dashboard.png" alt="Dashboard" width="100%" style="border-radius: 12px;" />
</p>

---

## Features

| Feature | Description |
|---------|-------------|
| **AI Scoring** | Precise 0–100 score with detailed explanation |
| **Strength Analysis** | Top 5 professional strengths with reasoning |
| **Weakness Detection** | Pinpoint areas that need improvement |
| **Career Summary** | Concise overview of your professional trajectory |
| **Market Fit** | Industries and roles that match your profile |
| **Action Plan** | 3 concrete, personalized next steps |
| **Email Reports** | Full analysis report delivered to your inbox |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | HTML, Tailwind CSS, Vanilla JS |
| **Auth** | Supabase (Email/Password + Google OAuth) |
| **Backend** | n8n Automation Workflow |
| **AI Engine** | GPT-4o via n8n LangChain |
| **Storage** | Google Drive, Google Sheets |

---

## How It Works

```
  Upload CV (PDF)  ──►  n8n Webhook  ──►  Google Drive Storage
                                                  │
                                                  ▼
                                         Text Extraction
                                                  │
                                                  ▼
  Email Report  ◄──  Google Sheets  ◄──  GPT-4o Deep Analysis
```

---

## Pages

| Page | File | Description |
|------|------|-------------|
| Landing | `index.html` | Hero, stats, how-it-works, features, testimonials, CTA |
| Login | `login.html` | Email/password + Google OAuth sign in |
| Signup | `signup.html` | Account creation with password strength meter |
| Dashboard | `dashboard.html` | Drag & drop CV upload + analysis history table |

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/squallexe12/cv-master.git
cd cv-master
```

### 2. Configure credentials

```bash
cp config.example.js config.js
```

Edit `config.js`:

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

```bash
npx serve .
```

---

## Project Structure

```
cv-master/
├── index.html          # Landing page
├── login.html          # Login page
├── signup.html         # Signup page
├── dashboard.html      # Dashboard with CV upload
├── config.example.js   # Config template
├── logo.png            # Brand logo
├── screenshots/        # Preview images
└── .gitignore
```

---

## License

MIT
