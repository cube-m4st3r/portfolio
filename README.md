# portfolio

My portfolio site: https://portfolio.cubemaster.de

Built with [Hugo](https://gohugo.io) and the [Blowfish](https://blowfish.page) theme, hosted on Cloudflare Workers.

## Run it locally

```bash
git submodule update --init --recursive   # only needed after a fresh clone
hugo server
```

Then open http://localhost:1313.

## Where things live

| What | File |
|---|---|
| Name, headline, bio, social links | `config/_default/languages.en.toml` |
| Menu | `config/_default/menus.en.toml` |
| Theme options (colors, dark mode, ...) | `config/_default/params.toml` |
| Home page text | `content/_index.md` |
| Projects | `content/projects.md` |
| Certificates | `content/certificates.md` |
| Career timeline entries | `data/career.yaml` |
| Career timeline look | `layouts/shortcodes/career.html`, `assets/css/custom.css` |
| Cloudflare deployment | `wrangler.jsonc` |
