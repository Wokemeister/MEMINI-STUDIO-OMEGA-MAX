# MEMINI STUDIO OMEGA MAX

En komplett allt-i-ett-arbetsyta (single-file HTML/CSS/JS) för idéarbete, beslutsanalys, kausal kartläggning, experiment, forskning och export — helt lokal i webbläsaren via `localStorage`.

## Publicera på GitHub Pages

1. Ladda upp alla filer i denna mapp (inklusive `.nojekyll` och `.github/workflows/deploy.yml`) till ditt GitHub-repository.
2. Gå till **Settings → Pages** i ditt GitHub-repository.
3. Under **Build and deployment → Source**, välj **GitHub Actions** (eller **Deploy from a branch** → `main` / `/ (root)`).
4. Din app publiceras automatiskt på `https://<ditt-användarnamn>.github.io/<repo-namn>/`.

## Moduler
1. **Ideate** – Idéhantering och strukturering
2. **Think & Map** – Interaktiv kunskaps- & kausalgraf (SVG med pan/zoom & inspektor), Pareto-avvägningskarta och Red Team / 5-Whys-labb
3. **Build & Make** – Milstolpar, prognos vs. utfall och fokustimer
4. **Research** – Evidenskort, källor och öppna frågor
5. **Develop & Review** – A/B-experiment, vanor och retrospektiv
6. **Compare & Export** – Sida-vid-sida-jämförelse, Markdown/JSON-export och säker återställning

## Teknisk info
- **Ingen build-process krävs** — bara en enda `index.html`.
- **Språkstöd:** Svenska / Engelska (SE/EN-växling).
- **Lagring:** All data sparas lokalt i din webbläsare (`localStorage`).
