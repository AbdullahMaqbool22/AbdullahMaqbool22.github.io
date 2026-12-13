# AbdullahMaqbool22.github.io

Personal site / security blog for Abdullah Maqbool (`trixycon`), built on the [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) Jekyll theme.

## Local development

```shell
bundle install
bundle exec jekyll serve
```

Then open `http://127.0.0.1:4000`.

## Structure

- `_posts/` — writeups and blog posts
- `_tabs/` — top-level pages (About, Archives, Categories, Tags)
- `_config.yml` — site settings, social links, avatar

## Deployment

Pushing to `main` triggers `.github/workflows/pages-deploy.yml`, which builds the Jekyll site and publishes it to GitHub Pages.

## License

This work is published under the [MIT License](LICENSE), same as the upstream Chirpy theme.
