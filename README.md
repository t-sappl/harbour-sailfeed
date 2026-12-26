<p align="center">
  <img src="icons/172x172/harbour-sailfeed.png" width="120" alt="Sailfeed icon">
</p>

# Sailfeed

**Feed reader for Nextcloud News on Sailfish OS, with a clean reader mode.**
Reads the feeds of your own Nextcloud server in a native Silica interface.

![Sailfish OS](https://img.shields.io/badge/Sailfish%20OS-5.x-blue) ![License](https://img.shields.io/badge/license-GPL--3.0--or--later-green) ![Qt](https://img.shields.io/badge/Qt-5.6-41cd52) ![Status](https://img.shields.io/badge/status-personal%20project-lightgrey)

> **Why it exists.** I moved partly from Android to Sailfish OS and wanted my RSS feeds in the same
> state on both platforms. For that I now use
> [Nextcloud News](https://apps.nextcloud.com/apps/news) on my own Nextcloud, and for Sailfish OS I
> built this reader for myself, on the basis of [libfuoten](https://github.com/Huessenbergnetz/libfuoten).
> After using it every day for a while, I want to share it with everyone and added a few comfort
> features for that.
>
> **A personal project.** I built Sailfeed for my own use on my Jolla Phone, around the features
> I need most in my daily reading – one-handed operation, quick/auto "mark as read", a reader mode (based on Readability.js)
> without ads and cookie banners. 
>
> I share it on [OpenRepos](https://openrepos.net/) and here for anyone who finds it useful:
> install it, build it yourself, fork it, adapt it. It follows the Harbour rules (sandbox, allowed
> libraries and APIs), so it installs and runs like a store app. Bug reports are welcome, but I
> can't promise support or feature requests.

<p align="center">
  <img src="screenshots/article-list.png" width="19%" alt="Article list">
  <img src="screenshots/feeds.png" width="19%" alt="Feed list">
  <img src="screenshots/preview.png" width="19%" alt="Article preview">
  <img src="screenshots/reader.png" width="19%" alt="Reader mode">
  <img src="screenshots/original.png" width="19%" alt="Original website">
</p>
<p align="center">
  <img src="screenshots/search.png" width="19%" alt="Search">
  <img src="screenshots/bookmarks.png" width="19%" alt="Bookmarks">
  <img src="screenshots/subscribe.png" width="19%" alt="Subscribe to website">
  <img src="screenshots/feed-settings.png" width="19%" alt="Feed settings">
  <img src="screenshots/settings-list.png" width="19%" alt="Settings">
</p>
<p align="center">
  <img src="screenshots/opml.png" width="19%" alt="Import and export feeds (OPML)">
</p>

## Features

- **Article list** – title, source and age, excerpt and thumbnail, grouped by "Today", "Yesterday" and date; detailed or compact (title and source only), newest or oldest first; page-wise scrolling that stops at the start of an article (free scrolling on fast flicks); read articles greyed out; optionally unread articles only
- **Reader mode** – using Mozilla's Readability.js: the article's website without ads, cookie banners and overlays; text size, font, line spacing, margins, justified text, colors (ambience, light, dark, sepia) and images adjustable; sites that should always open in the original; pages are preloaded while the preview is displayed, so it opens quickly; consent walls (e.g. "with ads or subscription") are shown once for your choice, which is then remembered; links in an article open in reader mode in the app or in the browser (setting; a long press opens them the other way)
- **Article Preview** - a preview of each article with the option to swipe left to read the article in Reader mode or Full article mode - can be switched off in the Settings
- **Full article** – in reader mode, as the original website in the app (Sailfish WebView) or in the external browser
- **Feed list** – swipe right from the article list: all articles, bookmarks, folders (also empty ones) and feeds with favicons and unread counts, "Other feeds" for feeds without a folder; sorted by unread, name or activity (sort field under the header), favorite feeds first in the activity orders
- **Subscribe to website** – enter or paste the address of a website, an article or a feed: Sailfeed finds the site's feeds (announced in the page, linked, in parent pages, at the usual addresses of blog systems), checks them and shows each with its newest articles to subscribe; also from the pulley of the web view, e.g. for a blog linked in an article. Comment feeds and podcasts are marked
- **Search** – "Search" in the pulley of the article list and the feed list: searches the articles on the device (titles, or titles and text; all feeds or the current selection; read ones too) and the feed titles
- **Feed management** – folders (choose their feeds when creating, delete with or without their feeds), rename, move and delete feeds
- **Muted feeds** – feeds you read only now and then: kept out of "All articles", the folders and the unread counts, but still there when you open them and in the search
- **Feed settings** – long press a feed (or the pulley of its article list): name, folder and the feed's own list view, preview and full article mode, each "like the general setting" until changed; feeds that send no text open the full article directly
- **Mark as read** – automatically for articles you have seen for a few seconds (greyed out when you scroll on, or at once); one-handed with a push-up button at the bottom right (like Nextcloud News app on Android); long press for mark as read/unread, bookmark, mark all above or below as read; mark a whole feed or folder from the feed list – all with undo
- **Navigation** – swipe left from the preview into reader mode and right straight back to the list; a one-handed bar in preview and reader mode (previous/next article, text size, bookmark, open in browser); swipe left in reader mode for the next article; the preview can be skipped; the list keeps its position
- **Portrait and Landscape** - Landscape mode will be refined in future versions (e.g. 2 columns / Article List and Article side-by-side)
- **Settings backup** – settings, favorite feeds and sites in the original (optionally the text sizes) saved in Nextcloud files, automatically after changes, earlier states kept; restore them on another device or after a new installation (offered after signing in), replacing or only adding what is missing, with undo
- **Import and export feeds** – your feeds and folders as an OPML file, the usual format of feed readers: saved in your Nextcloud files (folder `Sailfeed`), in Downloads or shared; an OPML file of another reader imported from the same places, with its folders, skipping the feeds you have already
- **Feed links** – a `feed://` link (e.g. on a website) opens "Subscribe to website" with that feed; a link shared from the browser does the same
- **Storage** – read articles older than a chosen time are deleted (bookmarks and unread ones always stay); adjustable image cache that can be cleared
- **Slow connections** – the reader mode waits for a page that is still arriving and offers the feed's own text or the browser when it takes long
- **Languages** – English, German
- **Offline-mode** – read and bookmark changes are queued and sent in one go with the next sync, also when the app goes to the background
- **Sailfish native** – Silica components, pulley menus, remorse timers, cover with unread count and refresh action, Sailjail sandbox, app password in Sailfish Secrets

## Sign-in

On the sign-in page enter the address of your Nextcloud and choose **Sign in with the browser**: Nextcloud opens, you grant access, and Sailfeed receives its own app password. Alternatively sign in with your user name and an app password created in Nextcloud. Self-signed certificates can be accepted for your own server.

## Requirements

- Sailfish OS 5.x (tested on a Jolla Phone (2026) with 5.1, aarch64)
- A Nextcloud server with the **[Nextcloud News](https://apps.nextcloud.com/apps/news)** app installed (News API v1-2). Sailfeed is only a client and does not fetch feeds itself. If News is not installed yet: as an admin, open *Apps* in your Nextcloud and enable "News" (section *Multimedia*); on hosted Nextclouds this works the same way if the provider allows apps. News needs Nextcloud's background jobs via cron so the feeds are updated. Details: [installation guide](https://nextcloud.github.io/news/install/).
- For the sign-in with an app password instead of the browser: Nextcloud → Settings → Security → Devices & sessions → "Create new app password"

## Installation

- **OpenRepos** – with [Storeman](https://openrepos.net/content/osetr/storeman-installer): search for "Sailfeed", or add the repository of the author (t-sappl) and install it from there.
- **GitHub releases** – download the RPM for your device (`aarch64` for current devices, `armv7hl` for older 32-bit ones, `i486` for the emulator and Intel tablets) from the [releases](https://github.com/t-sappl/harbour-sailfeed/releases) and install it ("Allow untrusted software" must be enabled in the settings):

```
devel-su pkcon install-local harbour-sailfeed-*.rpm
```

You can also use [Harpoon](https://github.com/JuhaniLehtimaeki/Harpoon), which
installs apps straight from their releases and keeps them up to date. In
Harpoon, choose "Add app" and scan this code, or enter
`https://github.com/t-sappl/harbour-sailfeed`.

<img src="screenshots/add-to-harpoon.png" alt="QR code to add Sailfeed to Harpoon" width="180">

Take updates from one place only, OpenRepos or Harpoon, so the two do not replace
each other's package.

## Permissions

Sailfeed runs sandboxed (Sailjail) and only asks for:

| Permission | Why |
|---|---|
| Internet | Your Nextcloud server, article websites and images |
| Secrets | Storing the app password encrypted in the system's secure storage (Sailfish Secrets) |
| Downloads | Exporting the feed list to the Downloads folder and importing OPML files from there – only when you choose it |

## Privacy

Sailfeed has no tracking and no ads, and the developer runs no server – no data from the app reaches the developer. The app contacts directly from your device:

- **Your Nextcloud server** – user name and app password, folders, feeds, articles, read and bookmark status; the settings backup and exported feed lists in the folder `Sailfeed` of your Nextcloud files (WebDAV).
- **The websites of the articles** – thumbnails, images and favicons; in reader mode the article's web page (loaded in advance while the preview is open). The in-app browser keeps its cookies (e.g. a consent choice), which are also used for these downloads.

Articles, the image cache and the in-app browser's data stay on the device. Details: [`PRIVACY.md`](PRIVACY.md).

## Building

Requirements: [Sailfish SDK](https://docs.sailfishos.org/Tools/Sailfish_SDK/) with Qt Creator (Sailfish IDE).

1. Open `harbour-sailfeed.pro` in Qt Creator.
2. Choose a Sailfish OS build target (`SailfishOS-5.x-aarch64`, `…-armv7hl` or `…-i486`).
3. Build and deploy as RPM to a device or the emulator.

Command line alternative:

```
sfdk tools list                                  # exact target name
sfdk config target=SailfishOS-5.1.0.11-aarch64
sfdk build
```

Notes:
- After adding or changing C++ classes, run "Clean" and qmake.
- If the build VM runs out of memory ("virtual memory exhausted"), build again or give the VM more RAM / fewer CPUs; afterwards run "Clean".
- Starting the app from Qt Creator or a terminal bypasses Sailjail: Sailfish Secrets then refuses the password. For logs close the app and start it with `sailjail -p harbour-sailfeed.desktop /usr/bin/harbour-sailfeed`.
- `tests/` contains a desktop backend test (C++ layer and libfuoten against a mocked News API), see [`tests/README.md`](tests/README.md).

## Project documents
- [`DESIGN.md`](DESIGN.md) – architecture, conventions and design decisions, including Harbour compliance
- [`PRIVACY.md`](PRIVACY.md) – privacy policy
- [`3rdparty/README.md`](3rdparty/README.md) – bundled libraries and the local libfuoten patch
- [`design/`](design/) – icon source and rendering script
- [`rpm/harbour-sailfeed.changes`](rpm/harbour-sailfeed.changes) – changelog

## Translations

Languages: English and German (follows the system language). Source strings are English; translation files are in `translations/` (Qt Linguist `.ts`). The build updates them with `lupdate`, new strings then show up as unfinished entries to translate. Messages from libfuoten (sync and server errors) come with libfuoten's own translations.

## Development and AI assistance

Developed with the assistance of an AI model (Claude by Anthropic). The developer specifies all features, makes all design and technical decisions, tests every change on a Jolla Phone (2026) and uses the app every day. Design decisions and their reasons are documented in `DESIGN.md`.

## Credits

- [libfuoten](https://github.com/Huessenbergnetz/libfuoten) by Matthias Fehring (Hüssenbergnetz) – Nextcloud News API and local storage, LGPL-3.0-or-later; bundled with a small local patch (`3rdparty/`)
- [Fuoten](https://github.com/Huessenbergnetz/Fuoten) – the original Sailfish OS client for Nextcloud News, a valuable reference
- [Mozilla Readability](https://github.com/mozilla/readability) – reader mode, Apache-2.0
- [Nextcloud News](https://github.com/nextcloud/news)
- Sailfish OS, Silica and Sailfish WebView by Jolla
- Interaction ideas from Feedly

## License

GPL-3.0-or-later, see [`LICENSE`](LICENSE). Bundled: libfuoten (LGPL-3.0-or-later, `3rdparty/libfuoten/LICENSES`), Readability.js (Apache-2.0, `3rdparty/readability/LICENSE.md`).
