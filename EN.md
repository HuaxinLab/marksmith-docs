# Marksmith User Manual

> [简体中文文档](./) · [Chrome Web Store](https://chromewebstore.google.com/detail/marksmith/mjfljdhpmneebmbapfbgadaaedgkebjk) · [Privacy Policy](https://huaxinlab.github.io/policies/marksmith/PRIVACY)

**Marksmith** is a **local-first, free, ad-free** browser extension that combines native Side Panel bookmark management, tab session snapshots, concurrent dead-link detection, bookmark deduplication, an opt-in minimalist New Tab dashboard, and optional experimental BYOK AI assistance.

---

## 1. Quick Start
- Install from the [Chrome Web Store](https://chromewebstore.google.com/detail/marksmith/mjfljdhpmneebmbapfbgadaaedgkebjk) (search `Marksmith`).
- Open the Side Panel by clicking the Marksmith toolbar icon (you can bind a custom keyboard shortcut at `chrome://extensions/shortcuts`).
- Right-click context menu: **Bookmark Current Page** and **Save All Tabs**.

## 2. Core Features
- **Side Panel & Full-Page Bookmark Manager**: Folder tree, fuzzy search (title/URL/tags/ID), sort by visit count or date added, batch tagging, HTML/JSON import & export, and a real-time **top-right status dot** (green = current page bookmarked, red = not bookmarked).
- **Tab Session Snapshots**: Save all tabs in the current window in one click, restore full sessions or single tabs anytime, and star important sessions.
- **Dead-Link Checker & Whitelist**: Requests optional host permission on demand, runs concurrent checks, and supports domain-level whitelisting (including subdomains).
- **Duplicate Checker**: Detect duplicates with configurable rules (case, `www.`, trailing slash, `#hash`, query params) and clean up safely.
- **Opt-In Minimalist New Tab (Off by Default — Built for Fast Navigation)**: Enable via **Settings -> Appearance -> Enable Custom New Tab**. Click the center icon (or press `⌘K` / `Ctrl+K`) to fuzzy search across bookmark titles, keywords, URLs, tags, and **folder names** (`Tab` switches to web search). Create and drag-sort custom shortcut groups at the bottom for frequent sites, with Bing/Picsum wallpapers and full offline fallback.
- **Labs (Experimental, Off by Default)**: Enable **Settings -> Labs** and bring your own API key (OpenAI, DeepSeek, Kimi, Zhipu, MiniMax, Gemini, or custom OpenAI-compatible endpoints) to try AI bookmark Q&A and **AI Batch Tag Suggestions**.

## 3. Privacy & Backup
- **100% Local Storage**: No developer servers, no analytics, no tracking. API keys are isolated per provider and never synced to cloud.
- **Backup & Rollback**: Export full JSON snapshots; imports show a diff preview and automatically roll back on error.

## 4. Feedback & Contributions
Found an issue or want to improve this documentation? Open an issue or pull request at:
- https://github.com/HuaxinLab/marksmith-docs/issues
