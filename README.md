# Sourav Kumar's portfolio

Hugo site using PaperMod. The intended site URL is `https://ph0smet.github.io/`. GitHub Pages is disabled while the site is under review.

## Local preview

```sh
git submodule update --init --recursive
hugo server -D
```

Use `hugo server` without `-D` to preview only published content. New posts created with `hugo new posts/my-post.md` are drafts until their front matter sets `draft: false`.

## Publishing

The [Pages workflow](.github/workflows/pages.yml) is currently manual only. It checks out PaperMod as a submodule and publishes Hugo's generated `public` directory as a Pages artifact; generated files stay out of Git.

Edit the Markdown files in `content/` and preview locally. A published post needs `draft: false` and a date that is not in the future. After site review, re-enable GitHub Pages with GitHub Actions as the source, restore the workflow's `push` trigger for `main`, and run the workflow once. Subsequent pushes to `main` will then deploy automatically.
