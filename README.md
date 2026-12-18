# The Data-Bridge — Documentation Site

Public documentation for both editions, at https://docs.tdb.asvanlabs.com. MkDocs Material.

## Local development

```bash
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
```

## Before pushing

```bash
mkdocs build --strict
```

Then run the maintainers' version and environment-variable checks.

Text describing a release goes out only after that release is tagged.

## Deploy

Push to `main`: `.github/workflows/deploy.yml` builds with `--strict` and publishes to GitHub Pages.
