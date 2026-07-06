# Publishing to GitHub Wiki

This repo contains wiki source files under `wiki/`. GitHub Wiki expects Markdown files at the root of a separate wiki repository named:

```text
<owner>/<repo>.wiki.git
```

Example:

```text
tokenpanel/tokenpanel.wiki.git
```

## One-time GitHub setup

1. Open GitHub repository settings.
2. Enable Wikis under repository features.
3. Open the Wiki tab.
4. Create a temporary Home page if GitHub asks for an initial page.

This creates the separate wiki Git repository.

## Clone wiki repository

SSH:

```bash
git clone git@github.com:tokenpanel/tokenpanel.wiki.git ../tokenpanel.wiki
```

HTTPS:

```bash
git clone https://github.com/tokenpanel/tokenpanel.wiki.git ../tokenpanel.wiki
```

## Sync local wiki source

From this project repo root:

```bash
rsync -av --delete --exclude .git wiki/ ../tokenpanel.wiki/
```

Review:

```bash
cd ../tokenpanel.wiki
git status
```

Commit:

```bash
git add .
git commit -m "Create TokenPanel wiki"
git push
```

## Required wiki files

This wiki source includes:

- `Home.md`
- `_Sidebar.md`
- `Installation.md`
- `Self-Hosting.md`
- `API-Overview.md`
- `Data-Formats.md`
- `OpenAI-Compatible-API.md`
- `Anthropic-Compatible-API.md`
- `Management-API.md`
- `Billing-and-Rate-Limits.md`
- `Errors.md`
- `Recipes.md`
- `Troubleshooting.md`
- `Publishing-to-GitHub-Wiki.md`

GitHub Wiki uses:

- `Home.md` as the landing page.
- `_Sidebar.md` as navigation.

## Maintenance workflow

When API routes change:

1. Update route code and tests.
2. Update matching wiki pages.
3. Verify endpoint method/path/auth/request/response/errors.
4. Sync `wiki/` to wiki repo.
5. Commit and push wiki repo.

Do not document dashboard-only implementation details as public API unless the endpoint is intentionally supported for operator automation.
