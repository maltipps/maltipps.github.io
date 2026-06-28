# Wenhlee Blog

This is a Hugo blog using the [DoIt](https://github.com/HEIGE-PCloud/DoIt) theme and GitHub Pages.

## Local Preview

Install Hugo extended `0.146.0` or newer, then run:

```bash
hugo server -D
```

## Publish

Push the repository to GitHub and enable GitHub Pages with **GitHub Actions** as the source. The workflow in `.github/workflows/hugo.yml` builds and deploys the site automatically.

## Common Edits

- Site settings: `config/_default/params.toml`
- Navigation: `config/_default/menu.toml`
- Posts: `content/posts/`
- About page: `content/about/index.md`
