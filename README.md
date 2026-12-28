# arrangement

Site: https://anentrypoint.github.io/arrangement/

Static files in `site/`, no build step. Every push to `main` deploys them through `.github/workflows/pages.yml`.

Preview locally:

    python3 -m http.server -d site 8000
