# ML Engineering & Research Blog

Professional technical blog built with Jekyll and hosted on GitHub Pages.

## About

This blog focuses on:
- Large Language Models (LLMs)
- Natural Language Understanding
- Speech Recognition
- Transformer architectures
- Paper implementations
- ML engineering best practices

## Local Development

### Prerequisites

- Ruby 2.7+ (check: `ruby --version`)
- Bundler (install: `gem install bundler`)

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/yourrepo.git
   cd yourrepo
   ```

2. Install dependencies:
   ```bash
   bundle install
   ```

3. Run local server:
   ```bash
   bundle exec jekyll serve
   ```

4. Visit `http://localhost:4000` in your browser

### Live Reload

For automatic rebuilds during development:
```bash
bundle exec jekyll serve --livereload
```

## Writing Posts

### Create New Post

1. Create file in `_posts/` with format: `YYYY-MM-DD-title.md`
2. Add front matter:
   ```yaml
   ---
   layout: post
   title: "Your Post Title"
   date: 2025-12-08 10:00:00 -0800
   tags: [LLMs, transformers]
   excerpt: "Brief description"
   ---
   ```
3. Write content in Markdown
4. Test locally before committing

### Save Drafts

Place work-in-progress posts in `_drafts/` (without date in filename).
Preview drafts with: `bundle exec jekyll serve --drafts`

### Code Blocks

Use fenced code blocks with language specification:

````markdown
```python
import torch
print("Hello, world!")
```
````

Supported languages: Python, bash, JavaScript, YAML, JSON, and more.

### Images

Place images in `assets/images/` and reference them:

```markdown
![Alt text](/assets/images/your-image.png)
```

## GitHub Pages Deployment

### Initial Setup

1. **Update Configuration**

   Edit `_config.yml` and update these placeholders:
   - `title`, `email`, `description`
   - `author` name and email
   - `url` (your custom domain)
   - GitHub username
   - LinkedIn profile
   - Twitter handle (optional)

2. **Update Utterances Comments**

   Edit `_includes/utterances.html` and replace:
   ```html
   repo="yourusername/yourrepo"
   ```
   with your actual GitHub repository.

3. **Install Utterances App**

   - Go to https://github.com/apps/utterances
   - Install the app on your repository
   - This enables the comments system

### Deploy to GitHub

1. Create a public repository on GitHub:
   - For user site: `yourusername.github.io`
   - For project site: any name (e.g., `blog`)

2. Push your code:
   ```bash
   git add .
   git commit -m "Initial blog setup"
   git branch -M main
   git remote add origin https://github.com/yourusername/yourrepo.git
   git push -u origin main
   ```

3. Enable GitHub Pages:
   - Go to repository Settings → Pages
   - Source: Deploy from `main` branch
   - Click Save

4. Wait 1-2 minutes for deployment

### Custom Domain Setup

1. **Update CNAME file**

   Edit `CNAME` and replace with your domain:
   ```
   yourdomain.com
   ```

2. **Configure DNS**

   For apex domain (yourdomain.com):
   ```
   A     @     185.199.108.153
   A     @     185.199.109.153
   A     @     185.199.110.153
   A     @     185.199.111.153
   ```

   For subdomain (blog.yourdomain.com):
   ```
   CNAME blog   yourusername.github.io
   ```

3. **Enable HTTPS in GitHub**

   - Go to repository Settings → Pages
   - Custom domain: Enter your domain
   - Wait for DNS check (can take up to 24 hours)
   - Check "Enforce HTTPS" (automatic with custom domains)

## Project Structure

```
.
├── _config.yml          # Site configuration
├── _posts/              # Blog posts
├── _drafts/             # Draft posts
├── _layouts/            # Custom layouts
│   └── post.html        # Post layout with tags
├── _includes/           # Reusable components
│   └── utterances.html  # Comments system
├── assets/              # Static assets
│   ├── css/
│   │   └── style.scss   # Custom styles
│   ├── images/          # Blog images
│   └── notebooks/       # Jupyter notebooks
├── about.md             # About page
├── experience.md        # Work history
├── index.md             # Home page
├── 404.md               # 404 error page
├── CNAME                # Custom domain
├── Gemfile              # Ruby dependencies
└── README.md            # This file
```

## Customization

### Update Site Info

Edit `_config.yml`:
- `title`, `email`, `description`
- `url`, `baseurl`
- Social links (GitHub, LinkedIn, Twitter)

### Modify Styling

Edit `assets/css/style.scss` to customize:
- Typography
- Colors
- Code block styling
- Spacing and layout

### Change Theme Skin

In `_config.yml`, change the Minima skin:
```yaml
minima:
  skin: auto  # Options: classic, dark, auto, solarized, solarized-dark
```

## Troubleshooting

### Build Fails

Check Ruby and Bundle versions match GitHub Pages requirements:
```bash
ruby --version
bundle --version
```

Update if needed:
```bash
gem install bundler
bundle update --bundler
```

### Styles Not Loading

Ensure `baseurl` in `_config.yml` matches your deployment setup:
- Custom domain: `baseurl: ""`
- Project site: `baseurl: "/repo-name"`

### Posts Not Showing

- Verify date is not in the future
- Check filename format: `YYYY-MM-DD-title.md`
- Ensure front matter is valid YAML
- Check that file is in `_posts/` directory

### Code Highlighting Not Working

- Verify Rouge is configured in `_config.yml`
- Check code fence syntax: ` ```python `
- Ensure language is supported by Rouge

### Comments Not Showing

- Verify Utterances app is installed on your GitHub repo
- Check repo name in `_includes/utterances.html` is correct
- Ensure repository is public
- Clear browser cache

## Maintenance

### Update Dependencies

Regularly update gems for security patches:
```bash
bundle update
```

### Check for Broken Links

Use a tool like [LinkChecker](https://linkchecker.github.io/linkchecker/):
```bash
linkchecker http://localhost:4000
```

## Resources

- [Jekyll Documentation](https://jekyllrb.com/docs/)
- [Minima Theme](https://github.com/jekyll/minima)
- [GitHub Pages Docs](https://docs.github.com/en/pages)
- [Rouge Syntax Highlighting](https://github.com/rouge-ruby/rouge)
- [Utterances Comments](https://utteranc.es/)

## License

Content is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Code snippets are licensed under [MIT](https://opensource.org/licenses/MIT).
