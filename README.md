![Top MuseAi Projects GitLab banner](https://capsule-render.vercel.app/api?type=waving&color=0:7c5cfc,100:f472b6&height=180&section=header&text=Top-MuseAi-Projects-GitLab&fontSize=42&fontColor=ffffff&animation=fadeIn)

# Top-MuseAi-Projects-GitLab

![Top Muse AI GitLab Projects hero image](assets/hero.jpg)

> Searchable static catalog of 97 public GitLab projects about Meta Muse, from gitlab.com/fedpromptly.

![Catalog of Muse AI projects on GitLab](assets/catalog.png)

A companion to [Top-MuseAi-Projects](https://github.com/MuseAiBot/Top-MuseAi-Projects) — the GitHub catalog of 237 public GitHub repos about Meta Muse, including 78 Git-FED entries. This repo is the GitLab side: every Muse AI related project on Git-FED's GitLab account, gitlab.com/fedpromptly.

## See it work

Open [`index.html`](index.html). Search by project name, description, or why it counts.

No build step. Serve it locally:

```bash
python3 -m http.server 8080
```

Then open <http://localhost:8080>.

## What is in here

- `97` public GitLab projects, all by Git-FED on gitlab.com/fedpromptly
- Each entry links to its GitLab project page: `https://gitlab.com/fedpromptly/<project>`
- Each entry carries its GitLab description and why it counts as Muse AI related

## Data and method

`data/projects.json` is the checked-in source for the page. It was built 2026-12-06 from the GitLab API listing all 118 projects on gitlab.com/fedpromptly (user id 39790350).

A project is included when its public name, description, or topics show a connection to Meta Muse, Muse AI, his Muse apps, FedOS, FedPromptly, FED-13, or MuseAi Social.

Excluded, on purpose:

- 4 private projects: forum, Muse-Private-Data, Muse3-data, ostad110
- 17 public projects with no Muse AI connection in name, description, or topics: Fest, FL-SPA-Directory, Florida-Law, Git-Action-Controls, GitHub-achievement-guide, GitHub-Actions-Budget-Policy, Github-Blog, Join-FED-EDU, lift-lyte-android, Nextdoor-Massages, Open-Source-Funding-yml-Guide, ostraka, palintiples, Tumblr-Viewer, BOTMON, Build-Web-and-Mobile-Apps, Create-a-Ai-Contact

The full list, with a reason per project, is in the workspace file `gitlab_muse_ai_projects.md` that this catalog was built from.

## Static hosting

Plain static site. Serve from GitHub Pages, GitLab Pages, or Cloudflare Pages without a build step. For GitLab Pages, Git-FED forks this repo to GitLab himself.

## License

MIT
