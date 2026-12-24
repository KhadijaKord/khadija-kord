# khadija-kord.github.io

Personal portfolio website of **Khadija Kord, Data & AI Engineer**.
It's plain HTML, CSS and JavaScript: no frameworks and no build step. GitHub Pages serves it as-is.

```
khadija-kord.github.io/
├── index.html              ← all page content
├── css/style.css           ← dark/light theme and layout
├── js/main.js              ← theme toggle, menu, animations
└── assets/
    ├── cv/                 ← downloadable CV
    ├── certificates/       ← certificate PDFs
    └── img/                ← profile photo and dashboard screenshots
```

## 🚀 Publish it on GitHub (first time)

1. **Create your GitHub account** at <https://github.com/signup>.
   - If possible, pick the username **`khadija-kord`**. Then every link already works.
   - If you choose another username, see *Change the username* below.
2. **Create the website repository**
   - Click **New repository** and name it exactly **`<your-username>.github.io`**. Make it **Public**.
   - Click **uploading an existing file** and drag in *everything inside* this folder (`index.html`, `css`, `js`, `assets`, `README.md`, `.nojekyll`).
   - Click **Commit changes**.
3. **Turn on GitHub Pages**
   - Open the repo's **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch** → `main` / `(root)` → **Save**.
   - After a minute or two the site is live at `https://<your-username>.github.io`.
4. **Create your profile README** (the page people see at `github.com/<your-username>`)
   - Create a new **Public** repository named exactly **`<your-username>`**, the same as your username.
   - Upload `README.md` from the `khadija-kord` folder.

## ✏️ Change the username (only if it isn't `khadija-kord`)

Search for `khadija-kord.github.io` and `github.com/khadija-kord` and replace them with your new username in:
- `index.html` (the `og:url` meta tag and the GitHub contact button)
- `khadija-kord/README.md` (the profile README badges and links)

Leave the LinkedIn link (`linkedin.com/in/khadija-kord`) as it is. That's your real LinkedIn.

## ✅ To-do before sharing

| # | Item | Where |
|---|------|-------|
| 1 | **Profile photo:** save it as `assets/img/profile.jpg`, then swap `<span>KK</span>` in `.avatar` for `<img src="assets/img/profile.jpg" alt="Khadija Kord" />` | `index.html` (hero) |
| 2 | **Dashboard screenshots:** anonymize/blur any client names and amounts first. Save them in `assets/img/dashboards/` and replace each `<figure class="shot-placeholder">` with an `<img>` | `index.html` (case study) |
| 3 | **CV:** `assets/cv/Khadija-Kord-CV.pdf` is still your *Power BI Developer* CV. Replace it with a *Data & AI Engineer* version (keep the same filename) | `assets/cv/` |
| 4 | **Edit your WHY and goals.** They are drafts in my voice for you. Make them yours | `index.html` (#why, #goals) and the profile README |
| 5 | **Confirm dates:** the AI role is listed as "Today". Add the official start date if you want one | `index.html` (#journey) |
| 6 | **Confidentiality check:** internal project names (Atlas, Altra / Dr. Migrate) are shown, with no metrics or colleague names. Check with your manager or contract that this is OK | `index.html` (#projects) |

## 🔒 What is intentionally *not* published

- Raw `.pbix`, `.xlsx` and Arabic monthly report PDFs (they contain real business data)
- Group project PDFs (they contain classmates' emails and phone numbers)
- Degree certificate, transcript and Master's certificate photos (personal documents)
- Internal metrics, QA scores, colleague names and security/compliance details from Microsoft work

## 🧪 Preview locally

Double-click `index.html` to open it in your browser. That's it.
