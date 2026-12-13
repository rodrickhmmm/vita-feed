<p align="center">
  <a href="https://rodrickhmmm.github.io/vita-feed/">
    <img src="assets/Banner.png" alt="Vita Feed: everything new in the Vita homebrew community, in one place" width="700">
  </a>
</p>

<p align="center">
  <a href="https://rodrickhmmm.github.io/vita-feed/"><b>Open the live site</b></a>
</p>

Vita Feed collects the latest PS Vita homebrew news in one place. It pulls recent posts from three subreddits, adds a searchable view of the community's Ports Tracker spreadsheet, and presents both in a page styled like a PS Vita screen.

> [!WARNING]
> This project was vibecoded, which I am not proud of. However, the design and overall creative direction were made by me.

## Features

**Reddit feed**
- New posts from [r/VitaPiracy](https://www.reddit.com/r/VitaPiracy), [r/vitahacks](https://www.reddit.com/r/vitahacks) and [r/PSVitaHomebrew](https://www.reddit.com/r/PSVitaHomebrew), newest first.
- Toggle individual subreddits on and off.
- Topic filters (Port, Homebrew, Game, App) matched against post titles and flairs.
- Title search, plus sorting by newest, top score or most comments.
- An "Only app / port / game posts" switch to cut out discussion and questions.
- A "New" badge on posts less than six hours old.

**Ports tracker**
- Live search of the community-maintained *PS Vita Ports Tracker [Official]* Google Sheet.
- Filter by original platform, development stage and playability status, and sort by name or most recently verified.
- Direct links to the developer's project page (GitHub releases, itch.io, VitaDB, GameBrew), the gameplay proof and the original sheet row. Links to file-hosting sites are deliberately skipped.
- Falls back to an embedded copy of the full sheet if the sheet can't be read.

**General**
- Dark and light theme, remembered between visits.
- Works on mobile.
- Includes a separate Lite version optimized for the PS Vita browser at [`vita.html`](https://rodrickhmmm.github.io/vita-feed/vita.html). The main page offers it automatically when it detects a PS Vita or an older browser.
- In the Lite version, tapping a post opens a simple reader with cached text, images, galleries and MP4 video, plus (when Reddit or a public relay is reachable) comments, avoiding Reddit's incompatible page layout.
- Links to a view directly with `#feed` or `#tracker`.

## How it works

Vita Feed is a static site with no build step and no backend. It is hosted on GitHub Pages.

```
GitHub Action (scheduled)  ->  posts.json  ->  browser
                                                 |
                               Reddit / public relays (only if the file is stale)
```

1. **A scheduled GitHub Action** (`.github/workflows/update-feed.yml`) fetches the newest posts from the three subreddits, merges them with the existing data, and commits the result to `posts.json`.
   - It is set to run every 20 minutes, but GitHub treats scheduled workflows as best-effort. In practice runs are often delayed or skipped, so expect the file to update every few hours rather than every 20 minutes.
   - It tries one combined request first, then fetches any missing subreddit on its own.
   - If Reddit is unavailable it tries Reddit archive mirrors (Arctic Shift and PullPush), `old.reddit.com`, public CORS relays, and RSS feeds.
   - If a subreddit can't be fetched at all, the previous posts for it are kept rather than dropped.
   - The commit only happens when something actually changed.
   - If every source fails, the workflow fails visibly instead of publishing stale data as a successful update.
2. **The page loads `posts.json` first**, so the feed appears right away from the same origin, with no browser blocking. The status line shows how old the data is.
3. **If the file is more than an hour old or a subreddit is missing**, the page tops it up from Reddit in the background, directly or through public CORS relays. It keeps a copy in `localStorage` as a last resort and refreshes itself every 5 minutes. The Vita Lite reader uses the post text and media URLs cached in `posts.json`.
4. **The Ports tracker** reads the Google Sheet directly from the browser. The sheet has to stay shared as viewable by link.

## Known limitations

- **Update frequency.** See above. The scheduled job runs less often than its 20-minute setting suggests.
- **Scores and comment counts.** Reddit often blocks its JSON endpoints for GitHub's servers, so the updater usually falls back to RSS, which has no score or comment data. In that case the "Top score" and "Most comments" sorts have little to sort on.
- **Third-party dependencies.** The feed relies on Reddit and Google Sheets staying available and on the sheet staying public. If either changes, parts of the site may stop working.

## Running it locally

There's nothing to install. Serve the folder with any static file server:

```bash
git clone https://github.com/rodrickhmmm/vita-feed.git
cd vita-feed
python -m http.server 8000
```

Then open <http://localhost:8000>. Opening `index.html` straight from disk also works, but some data sources may be blocked by the browser.

To refresh `posts.json` yourself, run the workflow manually from the **Actions** tab (*Update Vita feed* -> *Run workflow*). The script lives inline in the workflow file and needs Node 20.

For the most reliable updater runs, add these repository secrets under **Settings -> Secrets and variables -> Actions**:

- `REDDIT_CLIENT_ID`
- `REDDIT_CLIENT_SECRET`

Create a Reddit application at <https://www.reddit.com/prefs/apps>, choose **script**, and use the application ID and secret for those values. The workflow works without them, but unauthenticated Reddit requests are more likely to be rate-limited.

## Contributing

Bug reports, ideas and pull requests are welcome. Open an [issue](https://github.com/rodrickhmmm/vita-feed/issues) to start a discussion. Since there's no build step, changes can be tested by serving the folder as shown above.

## License

Code released under the [MIT License](LICENSE). The console illustration is by Tokyoship under CC BY 3.0 (see Credits). Reddit posts and Ports Tracker data are not covered and belong to their authors.

## Credits

- Console illustration: "PlayStation Vita illustration" by [Tokyoship](https://commons.wikimedia.org/wiki/File:PlayStation_Vita_illustration.svg), via Wikimedia Commons, licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Edited for use on this site.
- Posts belong to their authors and to the subreddits they were posted in. Every entry links back to the original Reddit thread.
- Ports data comes from the community-maintained PS Vita Ports Tracker spreadsheet.
- This project is not affiliated with or endorsed by Sony, Reddit or the Vita homebrew projects it links to.
