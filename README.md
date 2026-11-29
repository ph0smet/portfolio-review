# Sourav Kumar's portfolio

Hugo site using PaperMod. The live site is intended for `https://ph0smet.github.io/`.

## Local preview

```sh
git submodule update --init --recursive
hugo server -D
```

Use `hugo server` without `-D` to preview only published content. New posts created with `hugo new posts/my-post.md` are drafts until their front matter sets `draft: false`.

## Publishing

The [Pages workflow](.github/workflows/pages.yml) builds the site and deploys it whenever a commit reaches `main`. It can also be run manually in GitHub Actions. The workflow checks out PaperMod as a submodule and publishes Hugo's generated `public` directory as a Pages artifact; generated files stay out of Git.

Edit the Markdown files in `content/`, preview locally, then commit and push to `main`. A published post needs `draft: false` and a date that is not in the future. Check the workflow's deploy job for the live URL.
