# Arrusted Development

Use Zola 0.20.0. Run `git submodule update --init --recursive` after cloning to fetch Abridge.

## Write a post

1. Run `cp post-template.md content/blog/my-post.md`. Choose a filename for the URL, such as `/blog/my-post/`.
2. Update the date, title, description and tags. Keep the homepage excerpt above `<!-- more -->`.
3. Preview with `zola serve --drafts`. See [the Rust post](content/blog/learning-rust.md) for a complete example.
4. Set `draft = false` when ready. Run `zola check` and `zola build`, then commit and push to `main`. GitHub Actions publishes the site to GitHub Pages.
