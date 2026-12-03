# Shashank Mishra: portfolio and blog (Hugo)

Dark-theme Hugo site with no third-party theme.

## Preview locally

    winget install Hugo.Hugo.Extended
    hugo server        # add -D to include drafts

Open http://localhost:1313

## Publish on GitHub Pages

1. Create a repository (`nkshash.github.io` for a user site).
2. Push this folder, including `.github`, to the `main` branch.
3. In Settings > Pages, set Source to **GitHub Actions**.

## Where to edit

| What | File |
|---|---|
| Home headline, intro, learning list | `content/_index.md` |
| About, Experience, Contact | `content/*.md` |
| Projects (one file each) | `content/projects/` |
| Skills | `data/skills.toml` |
| Colours | top of `static/css/site.css` |

## Write a post

    hugo new content posts/my-post.md

The Heston article in `content/posts/` is a draft outline. Remove `draft: true` once written.
