# Habari Daily

## Put it online (free hosting on GitHub)
1. Create a free account at github.com and a new public repository.
2. Upload these files, keeping the folders. The `.github` folder is hidden on some computers;
   if it is missing, use "Add file > Create new file", name it `.github/workflows/update.yml`
   and paste the contents.
3. Settings > Pages > Source: **GitHub Actions**.
4. Optional, for AI picks and summaries: Settings > Secrets and variables > Actions >
   New repository secret, name `ANTHROPIC_API_KEY`. Get a key at console.anthropic.com (paid).
   Never paste the key into a file.
5. Actions tab > Update news > Run workflow. Your site link appears in the run.

## Good to know
- Without a key the site still works, showing headlines without AI summaries.
- Change news sources in `FEEDS` inside `update_news.py`.
- GitHub may run the hourly job late, and pauses it after 60 days without repository activity.
- Check each news source's terms before earning money from the site.
