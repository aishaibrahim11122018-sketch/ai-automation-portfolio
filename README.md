# Aisha Noreen — AI Automation Portfolio

Standalone portfolio website for **Aisha Noreen, AI Automation Specialist & AI Calling Agent Developer** (Karachi, Pakistan — clients worldwide).

Showcases AI calling agents, AI chatbots, RAG knowledge assistants, multi-agent systems and business automations built with **n8n** and **Zapier**, with real workflow screenshots.

This is a separate portfolio from the web development portfolio at https://aishaportfolio.iceiy.com/

## Tech

Plain HTML, CSS and a little JavaScript. No framework, no build step — it runs anywhere, including GitHub Pages.

```
index.html      Page content (hero, services, projects, tools, about, contact)
style.css       Dark theme styling (purple/teal), responsive
images/         16 workflow screenshots (8 n8n + 8 Zapier)
```

## Publish on GitHub Pages

1. Create a new repository on GitHub, e.g. `ai-automation-portfolio` (public).
2. Upload all files from this folder to the repository root — `index.html`, `style.css`, `README.md` and the `images/` folder.
   - Easy way: on the repo page click **Add file → Upload files**, drag everything in, then **Commit changes**.
3. In the repository go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Branch: `main`, folder: `/ (root)`. Click **Save**.
6. Wait 1–2 minutes. Your site will be live at:
   `https://<your-github-username>.github.io/ai-automation-portfolio/`
7. Add that link to the main web portfolio, LinkedIn and CV.

### Optional: user site

If the repository is named `<your-github-username>.github.io`, the site is served at `https://<your-github-username>.github.io/` directly.

## Run locally

Open `index.html` in any browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Contact

- WhatsApp: +92 346 3306411 — https://wa.me/923463306411
- Email: hello.aisha14@gmail.com
- LinkedIn: https://www.linkedin.com/in/aisha-noreen-automation
- Web development portfolio: https://aishaportfolio.iceiy.com/
