This note configures your Homewire page (the live panels inside [[Home]]).

Edit the YAML below and save — [[Home]] re-renders on its next tick. If a value
fails validation the panel shows a `Config:` / `Homewire error:` line instead.

Panels are laid out in three columns, in this order:

| Column | Panels |
|---|---|
| left | weather -> today's open tasks -> recent clippings |
| center | one block per `news:` entry, newest story first across all its feeds |
| right | calendar -> bills -> one block per `markets:` entry |

```yaml
banner:
  clock: true               # date line + live clock + US market session in the banner
  marketSession: true       # pre-market / open / after hours / closed (NYSE holidays included)
  fearGreed: true           # CNN Fear & Greed index in the banner

clippings:                        # newest notes from Obsidian Web Clipper
  folder: Clippings
  limit: 5

weather:
  units: metric             # imperial | metric
  lat: -1.2921              # exact coordinates beat a place name - they always resolve
  lon: 36.8219              # Nairobi, Kenya (change to your city)

buttons:
  - label: "+ Today"
    primary: true
    icon: plus
    action: { builtin: add-today }
  - label: Search
    icon: search
    action: { command: "global-search:open" }
  - label: Inbox
    icon: inbox
    action: { file: "00-Inbox/Inbox Guidelines" }
  - label: Daily
    icon: calendar-days
    action: { builtin: open-daily }

news:
  - title: Dev Wire
    style: list
    limit: 14
    collapseAfter: 6
    cacheMinutes: 15
    feeds:
      - { title: HN RSS, url: "https://hnrss.org/frontpage", limit: 7 }
      - { title: Lobsters, url: "https://lobste.rs/rss", limit: 7 }

  - title: AI Wire
    style: cards
    limit: 12
    collapseAfter: 6
    cacheMinutes: 20
    feeds:
      - { title: Simon Willison, url: "https://simonwillison.net/atom/everything/", limit: 6 }
      - { title: Hugging Face, url: "https://huggingface.co/blog/feed.xml", limit: 6 }

  - title: Systems Wire
    style: list
    limit: 14
    collapseAfter: 5
    cacheMinutes: 30
    feeds:
      - { title: LWN, url: "https://lwn.net/headlines/rss", limit: 5 }
      - { title: Changelog, url: "https://changelog.com/feed", limit: 5 }
      - { title: GitHub Blog, url: "https://github.blog/feed/", limit: 4 }

markets:
  - title: Macro
    collapseAfter: 6
    markets:
      - { symbol: "^GSPC", name: S&P 500 }
      - { symbol: "^IXIC", name: Nasdaq Composite }
      - { symbol: "^DJI", name: Dow 30 }
      - { symbol: "^VIX", name: Volatility (VIX) }
      - { symbol: "^TNX", name: US 10Y Yield }
      - { symbol: "GC=F", name: Gold Futures }
      - { symbol: "CL=F", name: Crude Oil (CL) }

  - title: Crypto
    collapseAfter: 6
    markets:
      - { symbol: BTC-USD, name: Bitcoin }
      - { symbol: ETH-USD, name: Ethereum }
      - { symbol: SOL-USD, name: Solana }
```

## Notes and gotchas

> [!warning] Do not rename this note
> Homewire finds the config by **filename**, not by link. Keep it at the vault root
> and keep the name `Home Config` — otherwise [[Home]] says "no yaml block found"
> and every panel goes blank.

> [!info] What is and isn't configurable here
> - **Panels**: banner (clock, market session, Fear & Greed), Clippings, Weather,
>   Buttons, any number of News groups, any number of Markets groups.
> - **Not panels**: the note those buttons and panels live in is plain Markdown.
>   Anything you write above the `homewire` block on [[Home]] — the mission log,
>   the board, and whatever you are tracking — survives every re-render. Keep the project state there.
> - The **Calendar** and **Bills** panels always appear. Bills reads `Bills.md` at the
>   vault root; one line per bill:
>   ```
>   - [ ] Rent · $450.00 · due 2026-11-01
>   - [ ] Internet · due 2026-11-05
>   ```
>   The `· $amount ·` part is optional. Ticking a bill in the panel rewrites this file.
>   Calendar marks days with a daily note with a dot, and days with bills with a
>   gold underline.

> [!tip] Adding a feed
> Any RSS or Atom URL works, including GitHub releases
> (`https://github.com/<owner>/<repo>/releases.atom`) and YouTube channels.
> Give it a short `title` — that title is printed under every item it contributes, next
> to the relative age. Feeds are cached independently; `cacheMinutes` on the group only
> sets how often the merged list is rebuilt.
