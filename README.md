# 🔬 XHS Viral Analyzer

> Reverse-engineer what makes content go viral on Xiaohongshu (RED).  
> Search. Analyze. Deconstruct. Create.

A Python toolkit that uses Chrome DevTools Protocol to search Xiaohongshu content, analyze viral patterns, and apply battle-tested frameworks to level up your content strategy.

---

## ✨ What You Can Do

| Capability | Command | Description |
|-----------|---------|-------------|
| 🔍 **Search** | `search-feeds` | Search notes by keyword, sort by likes/comments |
| 📄 **Read Details** | `get-feed-detail` | Get full note content + comments |
| 👤 **Profile** | `user-profile` | Fetch user profile and note list |
| 📊 **Account Audit** | *(multi-step)* | 9-dimension account deconstruction |
| 🔥 **Viral Breakdown** | *(multi-step)* | Analyze why a post went viral |
| 💡 **Topic Discovery** | *(multi-step)* | Find trending topics and content gaps |
| ✍️ **Title Optimizer** | *(framework)* | Generate A/B titles with proven formulas |
| ❤️ **Like/Favorite** | `like-feed` / `favorite-feed` | Interact with notes |
| ✏️ **Comment** | `post-comment` / `reply-comment` | Post and reply to comments |
| 📝 **Publish** | `publish` | Publish image or video content |

---

## 🚀 Quick Start

### Prerequisites

- **Google Chrome** (or Chromium) installed
- **Python 3.9+**
- A Xiaohongshu account (for login-required features)

### Installation

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/xhs-viral-analyzer.git
cd xhs-viral-analyzer

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch Chrome with remote debugging
python scripts/chrome_launcher.py

# 4. Check login status
python scripts/cli.py check-login

# 5. Login if needed (QR code)
python scripts/cli.py login
```

### Basic Usage

```bash
# Search for viral content
python scripts/cli.py search-feeds --keyword "AI工具" --sort-by 最多点赞

# Get note details
python scripts/cli.py get-feed-detail \
  --feed-id <FEED_ID> \
  --xsec-token <XSEC_TOKEN>

# Fetch user profile
python scripts/cli.py user-profile \
  --user-id <USER_ID> \
  --xsec-token <XSEC_TOKEN>
```

---

## 🧠 The Analysis Framework

This toolkit ships with a battle-tested **Viral Content Analysis Framework** — three interconnected workflows proven across hundreds of posts:

### 1. 🔥 Viral Breakdown Workflow

Deconstruct any viral note into its atomic components:

- **Viral Formula Detection** — Pain-Point × Contrast × Value / Metaphor × Reversal × Resonance / Number × Benefit × Identity
- **Hook Scoring** — Rate hooks on a 5-star system (Number / Pain / Curiosity / Benefit / Identity)
- **Emotional Architecture** — Gold lines, metaphors, engagement triggers, comment patterns
- **Migration Engine** — Apply insights from viral posts to your own topics

### 2. 💡 Topic Discovery Workflow

Find your next winning topic:

- Content type distribution analysis (review / tutorial / listicle / story)
- Trending pattern detection
- Competitor gap analysis
- 5-10 actionable topic suggestions with hook recommendations

### 3. ✍️ Title Optimization Workflow

Generate titles that stop the scroll:

**5 Proven Title Formulas:**

| Type | Pattern | Example |
|------|---------|---------|
| 🎯 Pain Point | `[Problem]? [Solution]` | "Hand-drawing looks messy? I only use 3 colors" |
| 🔢 Number Promise | `[N] ways to [Result]` | "3 colors to paint like a pro" |
| 💭 Emotion | `After [Experience], I finally understood [Truth]` | "After 365 days of drawing, I finally get it" |
| ⚡ Suspense | `[Counterintuitive take]! [Reason]` | "It's GOOD that it doesn't look like the reference!" |
| 🏷️ Identity | `You're not [Label] — you're [Identity]` | "You're not a beginner — you're an artist" |

Each title ≤20 characters, emoji-optimized, A/B-test ready.

---

## 🏗️ Architecture

```
xhs-viral-analyzer/
├── scripts/
│   ├── cli.py                    # Unified CLI (13 subcommands)
│   ├── chrome_launcher.py        # Cross-platform Chrome process manager
│   └── xhs/                      # Core automation package
│       ├── cdp.py                # Chrome DevTools Protocol client
│       ├── search.py             # Feed search engine
│       ├── feed_detail.py        # Note detail extractor
│       ├── user_profile.py       # User profile fetcher
│       ├── login.py              # Auth manager (QR / SMS)
│       ├── publish.py            # Content publisher
│       ├── comment.py            # Comment engine
│       ├── like_favorite.py      # Engagement actions
│       ├── stealth.py            # Anti-detection (UA + JS)
│       ├── human.py              # Human-like interaction timing
│       ├── types.py              # Type definitions
│       ├── urls.py               # URL builders
│       ├── selectors.py          # DOM selectors
│       ├── cookies.py            # Cookie persistence
│       └── errors.py             # Error handling
├── 小红书爆款分析工作流.md         # Full methodology (Chinese)
├── requirements.txt
└── README.md
```

---

## ⚠️ Responsible Use

This tool uses Chrome DevTools Protocol to automate a **real browser** — it is NOT an unofficial API client. It mimics human browsing behavior.

- ✅ Personal research and content strategy
- ✅ Learning from successful content patterns
- ❌ Mass scraping or data harvesting
- ❌ Automated spam or bot networks
- ❌ Any activity violating Xiaohongshu's Terms of Service

**Rate limits matter.** The built-in `human.py` module adds randomized delays. Respect them.

---

## 🔧 How It Works

Unlike traditional scrapers that send HTTP requests, this toolkit:

1. **Launches Chrome** with remote debugging enabled
2. **Connects via CDP** (Chrome DevTools Protocol)
3. **Navigates like a human** — with randomized timing, mouse movements, and scrolls
4. **Extracts data** from `window.__INITIAL_STATE__` — the same data the React frontend uses
5. **Maintains cookies** — persistent login across sessions

This approach is significantly harder to detect than API-based scraping, because from the server's perspective, it IS a real browser.

---

## 📖 Full Documentation

See [`小红书爆款分析工作流.md`](./小红书爆款分析工作流.md) for the complete methodology including:

- Viral formula library
- Hook scoring rubric (1-5 stars)
- Title formula database (5 categories, A/B testing guide)
- Content structure templates
- Account deconstruction framework (9 dimensions)

---

## 🤝 Contributing

Found a new viral pattern? Discovered a better selector? PRs welcome.

---

## 📄 License

MIT — Use it, learn from it, build on it. Just don't be evil with it.
