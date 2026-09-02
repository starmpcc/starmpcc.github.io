# starmpcc.github.io

Personal site of Junu Kim, built with [Hugo](https://gohugo.io/) and a small hand-written theme.
Deployed to GitHub Pages by the workflow in `.github/workflows/hugo.yml` on every push to `master`.

## Editing content

| What | Where |
|---|---|
| Intro paragraph and keywords | `content/_index.md` |
| News items | `data/news.yaml` (newest first) |
| Papers, projects, abstracts | `data/publications.yaml` — drives Selected papers, Publications, and CV |
| Experience, education, talks, service, honors | `data/cv.yaml` |
| CV PDF | replace `static/files/cv.pdf`, then bump `date` in `content/cv.md` |
| Contact links | `[[params.links]]` in `hugo.toml` |
| Profile photo | `static/img/profile.jpg` (about 320 px square) |

### Publications

Each entry in `data/publications.yaml` has:

```yaml
- title: Paper title
  authors: [Junu Kim, Coauthor One, Coauthor Two]   # "Junu Kim" or "Junu Kim*" is bolded automatically
  tail: 1            # how many final authors stay visible when the list is folded (lists > 6 fold)
  year: 2026
  venue: MLHC 2026
  short: MLHC 2026   # label used on the home page (selected papers only)
  extra: PMLR 340    # optional
  links:
    - {label: arXiv, url: https://arxiv.org/abs/...}   # first link is the title link
    - {label: Code,  url: https://github.com/...}
  blurb: One sentence shown on the home page (selected papers only)
  selected: true     # show under Selected papers on the home page
  cofirst: true      # adds a "co-first author" note on the home page
```

Keep the list newest first; the Publications page groups by `year` in the order given.

## Writing a blog post

```bash
hugo new blog/my-post-title.md          # single file
hugo new blog/my-post-title/index.md    # folder, if the post has images
```

Fill in `title`, `date`, `summary`, `tags`, write Markdown, and set `draft: false` to publish.
Math: `$inline$` and `$$display$$`, rendered at build time with KaTeX. Code fences get syntax highlighting.
Images placed next to `index.md` are referenced as `![alt](fig.png "Caption")`; the title becomes the caption.

## Local preview

Install Hugo extended (https://gohugo.io/installation/), then:

```bash
hugo server -D      # -D includes drafts; open http://localhost:1313
```

## Deployment

GitHub Pages must be set to build from **GitHub Actions**: repository Settings → Pages → Source → "GitHub Actions".
After that, every push to `master` publishes the site.
