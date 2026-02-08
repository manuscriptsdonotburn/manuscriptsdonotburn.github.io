# I Manoscritti Non Bruciano

> *"Рукописи не горят"* — Mikhail Bulgakov, *The Master and Margarita*

Un blog letterario dedicato all'esplorazione della letteratura in tutte le sue forme.

**Live Site:** [https://manuscriptsdonotburn.github.io](https://manuscriptsdonotburn.github.io)

---

## 📚 About

*I Manoscritti Non Bruciano* (Manuscripts Do Not Burn) is a literature blog exploring:

- Literary analysis and close readings
- Book reviews and recommendations
- Essays on writing and creativity
- Reflections on classic and contemporary works

The title comes from Bulgakov's *The Master and Margarita*, where the devil declares that "manuscripts don't burn"—a testament to the immortality of great literature.

---

## 🛠️ Technical Stack

- **Jekyll** - Static site generator
- **Minimal Mistakes** - Professional blog theme
- **GitHub Pages** - Free hosting
- **Lunr.js** - Full-text search
- **Markdown** - Content writing

---

## 🚀 Quick Start

### Prerequisites

- Git
- Ruby (2.7+)
- Bundler

### Local Development

```bash
# Clone the repository
git clone https://github.com/manuscriptsdonotburn/manuscriptsdonotburn.github.io.git
cd manuscriptsdonotburn.github.io

# Install dependencies
bundle config set --local path 'vendor/bundle'
bundle install

# Serve locally with live reload
bundle exec jekyll serve --livereload

# Visit http://localhost:4000
```

### Common Commands

```bash
# Serve with live reload
bundle exec jekyll serve --livereload

# Serve with drafts visible
bundle exec jekyll serve --livereload --drafts

# Serve on custom port
bundle exec jekyll serve --livereload --port 4001

# Build site (output to _site/)
bundle exec jekyll build

# Update dependencies
bundle update
```

---

## ✍️ Writing Posts

### Create a New Post

Posts go in the `_posts/` directory with the filename format: `YYYY-MM-DD-title.md`

```bash
# Example
touch _posts/2024-02-08-analisi-delitto-castigo.md
```

### Post Template

```markdown
---
title: "Titolo del Tuo Articolo"
date: 2024-02-08
categories:
  - Letteratura
  - Analisi
tags:
  - dostoevskij
  - letteratura-russa
excerpt: "Una breve descrizione che apparirà nell'anteprima."
header:
  image: /assets/images/posts/header.jpg
  teaser: /assets/images/posts/teaser.jpg
---

Il tuo contenuto qui in Markdown...

## Titolo di Sezione

Paragrafo di testo...
```

### Front Matter Options

| Field | Description | Required |
|-------|-------------|----------|
| `title` | Post title | ✅ Yes |
| `date` | Publication date (YYYY-MM-DD) | ✅ Yes |
| `categories` | Post categories (list) | No |
| `tags` | Post tags (list) | No |
| `excerpt` | Short description for previews | No |
| `header.image` | Large header image | No |
| `header.teaser` | Thumbnail for listings | No |
| `toc` | Show table of contents | No |
| `toc_label` | Custom TOC title | No |

---

## 📁 Project Structure

```
manuscriptsdonotburn.github.io/
├── _config.yml              # Site configuration
├── _data/
│   └── navigation.yml       # Menu navigation
├── _pages/
│   ├── about.md            # About page
│   ├── posts.md            # All posts archive
│   ├── categories.md       # Categories page
│   └── tags.md             # Tags page
├── _posts/
│   └── YYYY-MM-DD-*.md     # Blog posts
├── assets/
│   └── images/             # Images and media
│       ├── bio-photo.jpg   # Author avatar
│       └── posts/          # Post images
├── Gemfile                 # Ruby dependencies
├── index.html              # Homepage
├── .gitignore             # Git ignore rules
└── README.md              # This file
```

---

## 🎨 Customization

### Site Configuration

Edit `_config.yml` to customize:

```yaml
title: "I Manoscritti Non Bruciano"
subtitle: "Manuscripts Do Not Burn"
description: "Your site description"
url: "https://manuscriptsdonotburn.github.io"
author:
  name: "Your Name"
  bio: "Your bio"
  avatar: "/assets/images/bio-photo.jpg"
```

### Navigation Menu

Edit `_data/navigation.yml`:

```yaml
main:
  - title: "Articoli"
    url: /posts/
  - title: "Chi Sono"
    url: /about/
```

### Styling

Custom CSS can be added to:
- `assets/css/main.scss` (if created)
- Or use Minimal Mistakes built-in skins in `_config.yml`:

```yaml
minimal_mistakes_skin: "default" # "air", "aqua", "contrast", "dark", "dirt", "neon", "mint", "plum", "sunrise"
```

---

## 🔍 Features

### Built-in Features

✅ Full-text search (Lunr.js)  
✅ Categories and tags  
✅ Author profile sidebar  
✅ Related posts  
✅ Reading time estimate  
✅ Social sharing buttons  
✅ SEO optimization  
✅ Mobile responsive  
✅ RSS feed  
✅ Syntax highlighting  
✅ Table of contents  

### Optional Features

#### Google Analytics

Add to `_config.yml`:

```yaml
analytics:
  provider: "google-gtag"
  google:
    tracking_id: "G-XXXXXXXXXX"
    anonymize_ip: false
```

#### Comments (Giscus)

1. Enable Discussions in repo settings
2. Install Giscus app: https://github.com/apps/giscus
3. Configure at: https://giscus.app/
4. Add to `_config.yml`:

```yaml
comments:
  provider: "giscus"
  giscus:
    repo_id: "your-repo-id"
    category_name: "Announcements"
    category_id: "your-category-id"
    discussion_term: "pathname"
    reactions_enabled: "1"
    theme: "light"
```

---

## 🚢 Deployment

### Automatic Deployment

Every push to `main` branch automatically triggers GitHub Pages deployment.

```bash
git add .
git commit -m "Add new post"
git push origin main
```

Wait 2-3 minutes, then check: https://manuscriptsdonotburn.github.io

### Manual Build

```bash
# Build site locally
bundle exec jekyll build

# Output is in _site/ directory
```

---

## 📊 SEO & Analytics

### Google Search Console

1. Verify ownership at [Google Search Console](https://search.google.com/search-console)
2. Add verification code to `_config.yml`:
   ```yaml
   google_site_verification: "your-verification-code"
   ```
3. Submit sitemap: `https://manuscriptsdonotburn.github.io/sitemap.xml`

### Sitemap & RSS

Automatically generated:
- **Sitemap:** `/sitemap.xml`
- **RSS Feed:** `/feed.xml`

---

## 🐛 Troubleshooting

### Site not updating after push?

- Check the **Actions** tab for build errors
- Wait 3-5 minutes for deployment
- Hard refresh browser: `Ctrl+Shift+R` (Windows/Linux) or `Cmd+Shift+R` (Mac)

### Local server won't start?

```bash
bundle install
bundle update
bundle exec jekyll serve
```

### "Could not find gem" error?

```bash
gem install bundler
bundle config set --local path 'vendor/bundle'
bundle install
```

### Build failing on GitHub?

- Check YAML syntax in `_config.yml` (use [YAML Lint](https://www.yamllint.com/))
- Ensure post dates are not in the future
- Check the Actions tab for specific error messages

### Search not working?

- Ensure `search: true` is set in `_config.yml`
- Clear browser cache
- Check that Lunr.js is loading (browser console)

---

## 📖 Markdown Guide

### Basic Formatting

```markdown
# Heading 1
## Heading 2
### Heading 3

**bold text**
*italic text*
***bold and italic***

- Bullet point
- Another point

1. Numbered list
2. Second item

[Link text](https://example.com)

![Image alt text](/assets/images/image.jpg)

> Blockquote for excerpts

`inline code`
```

### Code Blocks

````markdown
```python
def hello():
    print("Hello, World!")
```
````

### Tables

```markdown
| Column 1 | Column 2 |
|----------|----------|
| Data 1   | Data 2   |
```

### Footnotes

```markdown
Here's a sentence with a footnote[^1].

[^1]: This is the footnote content.
```

---

## 🤝 Contributing

This is a personal blog, but if you notice any issues:

1. Open an issue describing the problem
2. Or submit a pull request with fixes

---

## 📄 License

- **Code/Theme:** MIT License
- **Content:** © 2024 Woland. All blog posts and articles are copyrighted.

---

## 🔗 Links

- **Live Site:** [manuscriptsdonotburn.github.io](https://manuscriptsdonotburn.github.io)
- **Theme Documentation:** [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/)
- **Jekyll Documentation:** [jekyllrb.com](https://jekyllrb.com/)
- **GitHub Pages:** [pages.github.com](https://pages.github.com/)

---

## 📮 Contact

- **Email:** eyepearl17@proton.me
- **GitHub:** [@manuscriptsdonotburn](https://github.com/manuscriptsdonotburn)

---

*"Manuscripts don't burn."* — Mikhail Bulgakov