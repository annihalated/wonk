# Wonk

A Hugo theme for people who miss the old days of blogging, when themes were uglier and more dense.

![Screenshot of the theme](https://raw.githubusercontent.com/annihalated/wonk/main/images/screenshot.png)

Wonk puts full posts on the home page between two sidebars. The left one holds your link lists, such as your profiles and a blogroll. The right one holds your pages, categories and most recent posts. On narrow screens the columns stack, with the posts first.

- Full posts or summaries on the home page, and a compact archive grouped by year
- Any number of link lists in the left sidebar, each from a Hugo menu
- Categories, tags or any other taxonomy in the byline and the sidebar
- Links to the previous and next post at the end of each post
- Readable code blocks, tables and footnotes
- Accessible: a skip link, visible keyboard focus, underlined links in posts and one `<h1>` per page
- Optional dark mode that follows the reader's system setting
- RSS, Open Graph and Twitter cards through Hugo's built-in templates
- Interface text in English, French, German and Spanish, and easy to translate
- Colours and fonts in CSS variables, and hooks for your own HTML and CSS

Wonk needs Hugo 0.158.0 or later, and is tested up to Hugo 0.171.1. On Hugo versions before 0.170, the standard edition is enough; you don't need extended.

## Quick start

To start a new blog with Wonk:

```sh
hugo new project myblog
cd myblog
git init
git submodule add https://github.com/annihalated/wonk.git themes/wonk
echo "theme = 'wonk'" >> hugo.toml
rm archetypes/default.md   # so new posts use Wonk's template, with categories
hugo new content blog/my-first-post.md
hugo server --buildDrafts
```

Open the address `hugo server` prints, usually http://localhost:1313/. Your post is a draft until you change `draft = true` to `draft = false` in its front matter.

Next, copy the settings you want from [`exampleSite/hugo.toml`](exampleSite/hugo.toml) into your `hugo.toml`. Each option there has a comment explaining it.

To preview the example site from a clone of this repository:

```sh
cd exampleSite
hugo server
```

## Installation

### As a Git submodule

```sh
git submodule add https://github.com/annihalated/wonk.git themes/wonk
```

Then set `theme = 'wonk'` in your site's `hugo.toml`. To update the theme later, run `git submodule update --remote themes/wonk`.

### As a Hugo module

This needs [Go](https://go.dev/doc/install) installed.

```sh
hugo mod init github.com/you/your-site
```

Then add the theme to your site's `hugo.toml`:

```toml
[module]
  [[module.imports]]
    path = 'github.com/annihalated/wonk'
```

To update the theme later, run `hugo mod get -u`.

## Writing posts

Put posts in `content/blog/`, and set `mainSections = ['blog']` under `[params]`. If you leave `mainSections` out, Hugo uses the section with the most pages.

`hugo new content blog/my-post.md` creates a draft with the front matter Wonk uses. If your site has its own `archetypes/default.md`, Hugo uses that instead; delete it to use Wonk's.

```toml
+++
title = 'My Post'
date = '2026-01-01T09:00:00+05:30'
draft = true
categories = ['Law']
+++
```

Pages outside your post sections, such as `content/about.md`, are shown without a byline. Add them to the `main` menu to list them under "Pages" in the right sidebar.

`/blog/` lists every post by year. Category and tag pages, such as `/categories/law/`, show their posts in full.

## Configuration

All options go under `[params]` in your site's config, and all of them are optional.

| Option | Default | What it does |
| --- | --- | --- |
| `description` | none | Shown beside the site title and used as the default meta description. |
| `titleSuffix` | `'.'` | Punctuation after the site title in the header. Set to `''` for none. |
| `mainSections` | the largest section | Sections whose pages are posts: listed on the home page and under Recent Posts, and shown with a byline. |
| `summaries` | `false` | Show summaries with a "Read more" link instead of full posts on the home page and term pages. |
| `dateFormat` | `':date_long'` | Date format in bylines: a [Go time layout](https://gohugo.io/functions/time/format/) such as `'02 Jan 06 15:04 MST'`, or a localized format such as `':date_medium'`. |
| `archiveDateFormat` | `'02 Jan'` | Date format in the year-by-year archive. |
| `recentPosts` | `10` | How many posts to list under Recent Posts. Set to `0` to hide the list. |
| `taxonomies` | `['categories']` | Taxonomies shown in bylines and the right sidebar, in order, e.g. `['categories', 'tags']`. |
| `codeStyle` | `'friendly'` | [Highlighting style](https://xyproto.github.io/splash/docs/) for code blocks. It takes the place of `markup.highlight.style`. |
| `darkMode` | `false` | Use dark colours when the reader's system is set to dark. |
| `favicon` | none | Path to a favicon in your `static` folder, e.g. `'favicon.svg'`. |
| `footer` | none | Footer text, in Markdown. |
| `customCSS` | `[]` | Stylesheets from your site's `assets` folder, loaded after the theme's. |
| `author.name` | none | The byline author. A post's own `author` field overrides it. |
| `author.url` | none | Where the site author's name links to. |
| `leftSidebar` | Author, Blogroll, Other Links | The link lists in the left sidebar, in order. See below. |

### Sidebars

The **left sidebar** shows one list for each entry in `params.leftSidebar`. Each entry names a [menu](https://gohugo.io/content-management/menus/) and the heading shown above it:

```toml
[[params.leftSidebar]]
  menu = 'author'
  title = 'Elsewhere'
[[params.leftSidebar]]
  menu = 'blogroll'
  title = 'Blogroll'

[[menus.author]]
  name = 'Mastodon'
  url = 'https://mastodon.social/@you'
  weight = 10

[[menus.blogroll]]
  name = 'Marginal Revolution'
  url = 'https://marginalrevolution.com/'
  weight = 10
```

If you don't set `leftSidebar`, Wonk shows the `author`, `blogroll` and `other` menus. Empty menus are skipped, and if none has entries the sidebar is hidden.

The **right sidebar** shows the `main` menu under "Pages", then the terms of each taxonomy in `taxonomies`, then your most recent posts. Each part is hidden when it has nothing to show.

### Styling

Wonk's colours and fonts are CSS variables. To change them, add a stylesheet to your site's `assets` folder, for example `assets/css/custom.css`:

```css
:root {
    --wonk-link: #8b1a1a;
    --wonk-bg: #fffdf7;
    --wonk-measure: 75ch; /* cap the line length of posts */
}
```

Then list it in your config:

```toml
[params]
  customCSS = ['css/custom.css']
```

The variables are `--wonk-bg`, `--wonk-text`, `--wonk-muted`, `--wonk-link`, `--wonk-rule`, `--wonk-quote-rule`, `--wonk-code-bg`, `--wonk-serif`, `--wonk-sans`, `--wonk-mono` and `--wonk-measure`. To change the dark colours too, set them under `@media (prefers-color-scheme: dark) { :root.wonk-dark-auto { ... } }`.

### Adding your own HTML

To add analytics, fonts or scripts, create either of these files in your site. They override the empty versions in the theme:

- `layouts/_partials/hooks/head-end.html`, inserted at the end of `<head>`
- `layouts/_partials/hooks/body-end.html`, inserted at the end of `<body>`

You can override any other template the same way, by creating a file with the same path in your site's `layouts` folder.

### Translations

Wonk's interface text, such as "by", "Recent Posts" and the 404 message, comes in English (`en`), French (`fr`), German (`de`) and Spanish (`es`). Hugo picks it from your site's language key, so for French set both of these at the top of your config:

```toml
defaultContentLanguage = 'fr'
locale = 'fr-FR'
```

`locale` sets the page's `lang` attribute and how dates are written.

To add a language or change the wording, copy [`i18n/en.toml`](i18n/en.toml) to `i18n/<language>.toml` in your site and edit the values. You only need to include the strings you change.

## Troubleshooting

- **The page is unstyled or the build fails with a template error:** check `hugo version`. Wonk needs Hugo 0.158.0 or later.
- **The home page is empty:** your posts aren't in a section listed in `mainSections`, or they are still drafts. Use `hugo server --buildDrafts` to preview drafts.
- **A sidebar list is missing:** check that the menu named in `leftSidebar` has entries in your config.
- **Categories or tags don't appear:** check that the taxonomy is in `params.taxonomies` and defined under `[taxonomies]` in your config.

## License

[MIT](LICENSE)
