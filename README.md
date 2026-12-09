# thinkharderpress.com

Website for Think Harder Press, an independent publisher in Seattle.
Built with [Hugo](https://gohugo.io/) and the
[Bear Cub](https://github.com/clente/hugo-bearcub) theme.

## Write a post

```sh
hugo new content blog/my-post-title.md   # creates a draft
# edit content/blog/my-post-title.md in your editor
hugo server -D                            # preview drafts at http://localhost:1313/
```

The homepage ("From the press", the three newest posts), blog archive, RSS feed
(`/blog/index.xml`) and sitemap update automatically. The homepage section stays
hidden until the first post is published. Posts dated in the future are not shown
until that date.

Posts are credited to "Think Harder Press". To credit a person instead, add
`author: "Steve Isaacson"` to the post's front matter.

## Publish

This branch (`hugo-source`) is the source. The live site is the `master`
branch, checked out next to this folder in `../thinkharderpress.com`, and served
by GitHub Pages.

1. In the post, change `draft: true` to `draft: false`.
2. Commit the source:

   ```sh
   git add -A
   git commit -m "New post: My Post Title"
   ```

3. Deploy:

   ```sh
   ./deploy.sh --dry-run   # optional: build and list what would change
   ./deploy.sh             # build, bundle, copy into ../thinkharderpress.com, commit
   ```

   It asks before pushing. Answer `y` to push both branches and make the site live.
   To skip the question and push right away, use `./deploy.sh --yes`.

Each deploy keeps a bundle of the built site in `dist/` (not committed).
Never edit files in `../thinkharderpress.com` by hand; the next deploy replaces them.

## Where things live

| Path | What it is |
| --- | --- |
| `hugo.toml` | Site settings, including the book website link (`bookUrl`) |
| `content/blog/` | Blog posts, one Markdown file each |
| `layouts/index.html` | Homepage (generated once from the old hand-made `index.html`) |
| `layouts/partials/` | Header, footer, recent-posts list, head tags, JSON-LD |
| `layouts/blog/` | Blog archive and post templates |
| `assets/site.css` | All site styles (replaces the theme's stylesheet) |
| `static/` | Files copied as-is: images, CNAME |
| `deploy.sh` | Builds, bundles and deploys the site to `../thinkharderpress.com` |
| `themes/hugo-bearcub/` | The theme, as a git submodule. Don't edit it |

`assets/qtm.pdf` (the full book) is git-ignored and is not published.

Everything custom is outside `themes/`, so the theme can be updated with:

```sh
git submodule update --remote themes/hugo-bearcub
```

## Fresh checkout

```sh
git clone --recurse-submodules git@github.com:plogs/thinkharderpress.com.git
# or, in an existing clone:
git submodule update --init
```

Requires Hugo extended 0.131 or newer (`sudo apt install hugo` on Debian 13).
