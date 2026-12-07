# How to export your history from every app

Companion to the [second brain guide](README.md#7-seed-it-from-your-own-history). Nearly every service will give you a copy of your data, and that data is a record of what you've actually paid attention to for years. This page covers where to request it, what to pick, and what each export is good for in a second brain.

**Before you start**

- **Menus move.** These paths were current in late 2026. If one has changed, search "<app name> download your data"; the official help page is usually the first result.
- **Pick JSON or CSV** when offered. HTML exports are readable for people but painful to parse.
- **Expect to wait.** Some exports are ready in minutes, others take days (Spotify's full history can take up to 30 days). Request everything at once and work on whatever arrives first.
- **Keep it out of sync and Git.** Unzip into a gitignored folder such as `_imports/`. Exports hold private messages, contacts and photos with GPS.
- **Other people are in your data.** Messages, comments and shared photos include other people. Mine them for *your* interests; don't copy their words or details into notes.
- **Download links expire,** usually within a week or two.

---

## Video and music

| Service | How to export | Pick | Good for |
|---|---|---|---|
| **YouTube** | [Google Takeout](https://takeout.google.com) → deselect all → **YouTube and YouTube Music** → "Multiple formats" → set history to **JSON** | history, subscriptions, playlists, comments | Watch history by channel and date, plus your search history: the richest interest signal most people have |
| **Spotify** | Account → **Privacy settings** (or Security and privacy) → *Download your data*. Tick **Extended streaming history** | Account data + extended history | Every play with timestamps and duration; podcasts and audiobooks too. The basic package only covers the last year |
| **Apple Music, Apple Podcasts, Apple TV** | [privacy.apple.com](https://privacy.apple.com) → *Request a copy of your data* → pick the services | Media and purchases, play activity | Play history, library, purchases |
| **Netflix** | Account → choose profile → **Viewing activity** → *Download all*. For everything: Account → Security & privacy → *Get a copy of your personal information* | CSV | Shows and films with dates |
| **TikTok** | Settings and privacy → Account → **Download your data** → format **JSON** | All data | Watch history, likes, favorites, searches. Expect lots of passive-feed noise |
| **Twitch, others** | Look for "Request your data" in privacy settings | | |

## Search, browsing and reading

| Service | How to export | Good for |
|---|---|---|
| **Google Search, Chrome, Maps, Discover** | Google Takeout → **My Activity** → set format to **JSON** → choose activity types. Chrome history and bookmarks are under **Chrome** | Searches are a strong active signal: you typed them on purpose |
| **Firefox** | No export button. History lives in `places.sqlite` in your profile folder (Help → More troubleshooting information → Profile folder). Copy the file while Firefox is closed | Full browsing history, bookmarks |
| **Safari (Mac)** | `~/Library/Safari/History.db` (SQLite); bookmarks via File → Export → Bookmarks | Browsing history |
| **Edge, Brave, other Chromium browsers** | A `History` SQLite file in the browser's profile folder | Browsing history |
| **Kindle** | Highlights and notes: [read.amazon.com/notebook](https://read.amazon.com/notebook) (copy out, or use an export tool/plugin), or `documents/My Clippings.txt` on an e-ink Kindle. Full account data: Amazon's *Request your data* page | What you underlined is what you found important. Gold for a wiki |
| **Goodreads** | My Books → **Import and export** → *Export library* | CSV of books, ratings, shelves, dates read |
| **StoryGraph** | Manage account → *Export StoryGraph library* | CSV, as above |
| **Google Play Books** | Google Takeout → **Play Books** | Library, highlights and notes |
| **Read-later and bookmarks** (Raindrop, Instapaper, Readwise…) | Each has an export in settings (CSV/HTML) | Things you saved to read: intent, even when you never read them |
| **Letterboxd** | Settings → **Data** → *Export your data* | CSVs of films watched, ratings, reviews, lists |

## AI chats

Your AI chat history is often the best source there is. It holds the questions you actually asked and the answers you got. That's exactly the material for the "What I asked" and "Distilled answers" sections of a wiki page.

| Service | How to export | Format |
|---|---|---|
| **ChatGPT** | Settings → **Data controls** → *Export data*. You get an email link | `conversations.json` (+ an HTML viewer) |
| **Claude** | Settings → **Privacy** → *Export data*. You get an email link | JSON |
| **Gemini** | Google Takeout → **My Activity** → **Gemini Apps** (JSON) | One entry per prompt and response |
| **NotebookLM** | Google Takeout → **NotebookLM** | Notebooks, sources, notes |
| **Perplexity, Copilot, others** | Check settings for "Export" or "Download your data". If there isn't one, export individual threads you care about | |

**Tip:** AI chat exports are mostly *your own questions*, so they rarely suffer from the passive-feed problem. A topic you asked about across many weeks is almost certainly a real interest.

## Social and community

| Service | How to export | Good for |
|---|---|---|
| **Instagram, Facebook, Threads** | **Accounts Center** → Your information and permissions → *Download your information*. Choose **JSON** and "All time" | Saved posts and collections (strong signal), liked posts, followed accounts, your own posts and captions |
| **Reddit** | [reddit.com/settings/data-request](https://www.reddit.com/settings/data-request) | CSVs of posts, comments, saved items, subscribed communities. Your comments show what you know and argue about |
| **X / Twitter** | Settings → Your account → *Download an archive of your data* | Posts, likes, bookmarks |
| **Pinterest** | Settings → Privacy and data → *Request your data* | Boards and pins, a visual interest map |
| **Discord** | User Settings → Data & Privacy → *Request all of my data* | Servers joined (communities = interests). Messages involve other people: use carefully |
| **LinkedIn** | Settings → Data privacy → *Get a copy of your data* | Positions, skills, endorsements, certifications, saved jobs. Useful for the career layer |
| **Bluesky, Mastodon** | Settings → export or *Download account data/repo* | Posts, follows |

## Shopping, making and doing

These capture the offline side that watch history misses: what you bought, built, cooked, grew and practiced.

| Service | How to export | Good for |
|---|---|---|
| **Amazon** | Account → *Request your data* (privacy central). Retail order history, Kindle, Audible, Alexa | Tools, parts, books and supplies you bought. A purchase is evidence of *doing* |
| **eBay, Etsy, AliExpress, other stores** | Order history pages; privacy settings for a full export | Same |
| **Strava** | Settings → My Account → *Download or Delete Your Account* → *Request your archive* | Activities with dates and GPS (strip location before using anywhere) |
| **Garmin, Fitbit, Apple Health** | Garmin: account data management export. Fitbit: Google Takeout. Apple Health: Health app → profile → *Export All Health Data* | Sports and training history. Health data is sensitive: keep it private |
| **Duolingo, language and learning apps** | Privacy settings → request data | Languages and subjects you've practiced |
| **Steam, game launchers** | Account details / data request pages | Games by playtime |
| **Recipe apps, cooking logs** | Look for export in settings (often JSON or HTML) | Recipes you saved and cooked |

## Your own writing

The most personal source of all, and the one most worth bringing over whole.

| Source | How to bring it in |
|---|---|
| **Google Keep** | Google Takeout → **Keep** |
| **Evernote, Notion, Apple Notes, OneNote, Bear, Google Keep** | Obsidian's official **Importer** plugin converts all of these into Markdown. Notion also exports Markdown directly (Settings → *Export all workspace content*) |
| **Google Docs / Drive, Word files** | Takeout → **Drive** (choose .docx or .odt), then convert to Markdown with `pandoc` or ask your AI to |
| **Old journals, paper notebooks** | Photograph them and have an AI transcribe. Keep the originals as sources |
| **Email** | Takeout → **Mail** gives an `.mbox` file. Usually better mined narrowly (newsletters you kept, receipts, threads you wrote) than imported whole |
| **Messages (WhatsApp, Signal, iMessage)** | Per-chat export only. Mostly other people's words: mine for your own ideas only, if at all |
| **Photos** | Takeout → **Google Photos**, or the Apple data request. Dates, places and captions show hobbies and trips. **Every photo carries GPS**: never publish one without stripping it |
| **Maps Timeline / location history** | Now stored on your phone: Google Maps → profile → **Your Timeline** → settings → *Export Timeline data*. Shows places you go regularly (a gym, a market, a library). Very sensitive |

---

## Turning exports into notes

Once the files arrive:

1. **Make an inventory.** Have your AI list every file in `_imports/`, its format, date range and row count, and save that as a note. You'll forget what's in there.
2. **Parse each source into the same shape**: `date, source, kind (watched/searched/asked/saved/bought/wrote), title or text, creator`. One small script per source, written by your AI. Put the scripts in `tools/`, not in the export folder.
3. **Merge everything into one table** (CSV or SQLite). Now you can count across sources: a topic you watched, searched, asked an AI about *and* bought parts for is about as real as it gets.
4. **Score and cluster** with the method in [section 7 of the guide](README.md#7-seed-it-from-your-own-history): distinct weeks, active signals, span, depth.
5. **Draft notes, review, prune.** Start with the strongest topics. Flag topics that rest on passive feed activity alone and confirm them yourself.
6. **Refresh** every few months by re-exporting and adding only what's new.

### Weighting the signals

A rough order, strongest first:

1. Things you **made, bought for, or wrote about** (purchases, your own notes, posts, reviews)
2. Questions you **asked an AI or a community**
3. **Searches** you typed
4. Things you **saved, bookmarked or highlighted**
5. Long-form things you **chose** to watch, read or listen to
6. Likes, and anything a **feed served** you (short clips, autoplay, recommendations)

The bottom of the list is where false interests come from. The top is where your skills and real projects show up.
