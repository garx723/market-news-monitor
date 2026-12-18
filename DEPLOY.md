# Deploy in 4 steps

Everything here is free: a **public** GitHub repository gets GitHub Pages hosting and unlimited GitHub Actions minutes. Your API keys are stored as encrypted repository secrets. They are never committed and never shown in logs.

The finished site is at `https://<your-github-username>.github.io/<repo-name>/`. Anyone with the link can open it, and they don't need a GitHub or Claude account.

---

## Step 1: Create a public repository and turn on GitHub Pages

1. On github.com, click **New repository**. Name it, for example, `market-news-monitor`, choose **Public**, and create it.
2. Upload every file and folder from this project to the repository root, keeping the folder structure: `index.html`, `App.jsx`, `config.json`, `requirements.txt`, `.nojekyll`, `.gitignore`, `data/`, `docs/`, `scripts/` and `.github/workflows/daily_news.yml`. The web uploader hides dot-files, so the simplest route is `git push`. The **Add file → Upload files** page also works if you drag the whole folder.
3. Go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**. This project deploys with `actions/deploy-pages`; it does not use "Deploy from a branch".

## Step 2: Add your secrets

Go to **Settings → Secrets and variables → Actions → New repository secret** and add:

| Secret | Required? | Value |
|---|---|---|
| `SEC_USER_AGENT` | **Yes** (needed for SEC filings) | Your name and email, e.g. `Jane Doe jane@example.com`. The SEC requires this, and blocks requests without it. |
| `GEMINI_API_KEY` | Optional | A free key from Google AI Studio (aistudio.google.com → Get API key). Without it, summaries are extractive. |
| `GEMINI_MODEL` | Optional (needed with the key) | A current Gemini Flash model name from AI Studio's model list, e.g. `gemini-2.5-flash`. |
| `FINNHUB_API_KEY` | Optional | A free key from finnhub.io. It adds a company-news source, next earnings dates, and market caps for the "large deal" score. |

Each optional source is simply marked **Disabled** in the app's Data health panel when its key is missing.

## Step 3: Allow the workflow to commit

Go to **Settings → Actions → General → Workflow permissions**, select **Read and write permissions**, and click **Save**.

This lets the daily job commit `data/feed.json` as `github-actions[bot]`. The workflow already asks for `contents: write`, `pages: write` and `id-token: write`, so no other change is needed.

## Step 4: Run it once by hand

1. Open the **Actions** tab. If GitHub asks you to enable workflows, click **I understand my workflows, go ahead and enable them**.
2. Choose **Daily news** in the left sidebar, click **Run workflow**, leave **force** checked, and click the green **Run workflow** button.
3. When both jobs show a green check (about 2–6 minutes), open the **Deploy to GitHub Pages** job and click the link it shows. You can also find the link under **Settings → Pages**.

From now on, the job checks for news on its own every 15 minutes from 6:00 AM to 8:00 PM ET on weekdays, and saves new data only when something changed. While the app is open, it refreshes itself every 5 minutes. Use **Check for Updates** in the app to load a new file. GitHub Pages caches files for about 10 minutes.
