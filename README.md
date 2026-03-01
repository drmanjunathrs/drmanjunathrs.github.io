# Minimal About Page
This repository pares the Academic Pages template down to a single about page so you can launch a lightweight profile quickly. All blog, publication, talks, portfolio, and comment features have been removed.

## Customize
1. Edit `_config.yml` with your personal details (name, avatar, links). The sidebar pulls directly from this file.
2. Update `_pages/about.md` with the copy you want on the landing page.
3. Drop any supporting files such as PDFs into the `files/` directory (create it if needed). They will be available at `https://<username>.github.io/files/<filename>`.

## Local Preview
```bash
bundle install          # only needed once
bundle exec jekyll serve -l -H localhost
```
Visit `http://localhost:4000` to see the site; restart the server after changing `_config.yml`.

### Docker
```bash
docker compose up
```

### Dev Container (VS Code)
Use **F1 → DevContainer: Reopen in Container** to start the included development container; it will serve the site at `http://localhost:4000` with live reload.
