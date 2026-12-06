# Bench Rulings

Edit `rulings.txt` or add UTF-8 .txt files. Repeat this pair for each entry, replacing the placeholders. Both fields are required. Continue a field on the following lines when needed.

```text
RULINGS- [Enter the ruling here]
REASON- [Enter its reason here]
```

Select **Settings → Pages → Source → GitHub Actions**. Each push to main rebuilds the index from the text files and publishes the site. After first enabling Pages, rerun the deployment workflow if needed.

For local preview run `node scripts/import-rulings.mjs` and `python -m http.server` from the project root.
