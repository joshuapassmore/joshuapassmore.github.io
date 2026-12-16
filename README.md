# Joshua Passmore

[Visit the website](https://joshuapassmore.github.io/) · [Check the latest deployment](https://github.com/joshuapassmore/joshuapassmore.github.io/actions)

GitHub Pages builds this Jekyll site whenever a change reaches `main`.
For a text edit, open the relevant file on GitHub, click the pencil and
edit the text below the second `---` line. Preview the change before committing.

## Where to edit

| Task | File or folder |
| --- | --- |
| Change the introduction | [index.md](index.md) |
| Add a publication, thesis or talk | [Research](pages/research.md) |
| Update a course or degree | [Teaching](pages/teaching.md) · [Education](pages/education.md) |
| Update appointments, service or funding | [Work History](pages/work-history.md) · [Leadership & Service](pages/leadership-and-service.md) · [Awards & Bursaries](pages/awards-and-bursaries.md) |
| Change a menu label or move a link | [Navigation](_data/navigation.yml) |
| Write a post | [Drafts](_drafts/) · [Published posts](_posts/) |
| Add a thesis or slides | [PDFs](files/) |
| Change the tagline or contact text | [Site settings](_config.yml) |
| Replace the portrait | [photo.webp](photo.webp) |

## Pages and navigation

The homepage lives at the repository root. Each file in [pages/](pages/)
has a `permalink` that determines its public address. Keep that address stable
when editing or moving a file.

The desktop and mobile menus share [one list](_data/navigation.yml).
Move a whole `label` and `url` pair to reorder an item. To add a page, copy
[education.md](pages/education.md), change its title, permalink and text,
then add a menu entry whose URL matches the new permalink.

## Blog posts

Keep unfinished posts in [\_drafts/](_drafts/). Jekyll omits drafts from the
live site, but anyone can read files in this public repository.

To publish, move the file to [\_posts/](_posts/) with a name such as
`2026-12-16-my-post.md`. Match the date in the file to the filename.

```yaml
---
layout: post
title: "My post"
date: 2026-12-16
description: "A short summary for the blog index."
---
```

Write the post below the second line of dashes. The [blog index](pages/blog.md)
lists published posts automatically, newest first. A future-dated post
appears after a build on or after that date in South Africa.

## PDFs and mathematics

Upload PDFs to [files/](files/) and match the capitalisation of the filename
when linking to it from a page or post.

```markdown
[MSc thesis (PDF)]({{ '/files/MSc_thesis.pdf' | relative_url }})
```

Write inline mathematics as `$x^2$` and display mathematics as `$$x^2$$`.
MathJax loads automatically on pages with mathematical notation. Set
`math: true` in the page header if a script adds equations dynamically.

## Preview locally

With Ruby and Bundler installed, run these commands from the repository root.

```sh
bundle install
bundle exec jekyll serve
```

Open [localhost:4000](http://localhost:4000/). Use `bundle exec jekyll serve --drafts`
to preview drafts. Restart the server after changing `_config.yml`.

## Site design

- [Layouts](_layouts/) define the shared header, page content and footer.
- [Includes](_includes/) handle the menu, MathJax, icons and old section links.
- [Styles](assets/css/style.scss) customise the Slate theme for desktop and mobile.

The footer displays the build time in SAST. Keep the contact text in
`[at]` and `[dot]` form.
