# Chrome Extensions & Sidebar Browsers on iPadOS & iOS: Engineering Notes

Technical notes, compatibility measurements, and WebKit sandbox tradeoffs from building [Tweed Browser](https://tweedbrowser.com/) (`v1.0.15`, App Store ID `6757625213`), a native vertical-sidebar WebKit browser for iPadOS 26 and iOS 26+.

Most discussions about running Chrome extensions or desktop sidebar workflows on an iPad or iPhone stop at "Apple requires WebKit, so desktop add-ons cannot work." In practice, pure web-API Manifest V3 extensions—including user script managers like Tampermonkey `v5.5` and Violentmonkey, Yomitan popup dictionary, uBlacklist, Vimium, password vault popups like Bitwarden `v2026.10`, SponsorBlock, Stylus, and Refined GitHub—run reliably on iOS 26+ when paired with a WebKit-compatible extension layer and explicit per-domain permissions. Meanwhile, everyday desktop utilities (ad blocking, cookie pop-up hiding, side-by-side bilingual translation, forced dark mode, and automatic Picture in Picture) perform much better and draw less battery when implemented natively on device instead of injecting heavy JavaScript into every page.

These notes document what actually works on real iPadOS 26 and iOS 26+ hardware, where Apple's sandbox draws hard lines, and how 13 iPad and iPhone browsers compare.

- Interactive searchable matrix, stack calculator & on-device `.crx` / `manifest.json` inspector: [tweedbrowser.com/extensions/](https://tweedbrowser.com/extensions/)
- Interactive Arc `StorableSidebar.json` -> `bookmarks.html` converter: [tweedbrowser.com/arc-alternative-ipad/#arc-converter](https://tweedbrowser.com/arc-alternative-ipad/#arc-converter)
- 13-browser comparison hub & interactive fit matcher: [tweedbrowser.com/compare/](https://tweedbrowser.com/compare/)
- Traditional Chinese (`zh-Hant`) flagship guide hub: [tweedbrowser.com/tw/](https://tweedbrowser.com/tw/)
- Machine-readable JSON dataset: [`data/extension-compatibility-ios26.json`](./data/extension-compatibility-ios26.json) · live [webkit-extensions.json](https://tweedbrowser.com/data/webkit-extensions.json)
- LLM / agent documentation: [`llms.txt`](https://tweedbrowser.com/llms.txt) · [`llms-full.txt`](https://tweedbrowser.com/llms-full.txt)

## Contents

1. [Tampermonkey & user scripts on iOS without IPA sideloading](./notes/tampermonkey-without-ipa-sideloading.md): comparing App Store Manifest V3 user script authorization (`Allow User Scripts`), AltStore/SideStore 7-day certificate re-signing, paid Safari wrappers, and per-domain isolation.
2. [13 iPad & iPhone browsers compared (2026)](./notes/ios-browser-comparison-2026.md): architectural tradeoffs across Safari, Chrome, Arc Search, Zen Browser, Dia Browser, Comet Browser, HalfSheet, Orion, Brave, Firefox, Vivaldi, Microsoft Edge, and Tweed.
3. [Structured JSON compatibility dataset](./data/extension-compatibility-ios26.json): all 36 tested entries with category, verdict, notes, HTML URL, and Markdown URL.

## 36 Tested Chrome Extensions & Native Replacements (iPadOS 26 & iOS 26+)

Every entry below was tested on real iPadOS 26 and iOS 26+ devices with Tweed `1.0.15` (checked December 18, 2026). Entries fall into three honest buckets:

- **`Chrome Store` (21 entries)**: Pure web-API Manifest V3 extensions installed directly in-app with no Mac, Xcode, or IPA sideloading.
- **`Built in free` (9 entries)**: Common desktop plugins replaced by native on-device WebKit features (zero extension slot used, lower battery drain).
- **`iOS / WebKit` (6 entries)**: Desktop Chromium protocols or native-messaging bridges blocked by Apple's sandbox, plus the cleanest native iOS system alternative (e.g., iOS AutoFill & Passwords).

| Extension or workflow | Verdict | iPadOS 26 & iOS 26+ notes |
| --- | --- | --- |
| [Tampermonkey (v5.5)](https://tweedbrowser.com/tampermonkey-ios/) | `Chrome Store` | Verified on iPadOS 26 & iOS 26+. Turn on Allow User Scripts in Settings › Extensions and restrict to chosen domains. |
| [Violentmonkey](https://tweedbrowser.com/extensions/violentmonkey/) | `Chrome Store` | Open-source user script manager for Greasy Fork scripts with per-site domain permissions and automatic pause in Incognito tabs on iOS and iPadOS. |
| [Bitwarden Password Manager (v2026.10)](https://tweedbrowser.com/extensions/bitwarden/) | `Chrome Store` | Sign in via the toolbar popup to autofill or copy logins with per-site access controls on iPad and iPhone. |
| [Proton Pass](https://tweedbrowser.com/extensions/proton-pass/) | `Chrome Store` | Toolbar popup vault access for logins and hide-my-email aliases; pairs smoothly with iOS Autofill. |
| [Stylus](https://tweedbrowser.com/extensions/stylus/) | `Chrome Store` | Inject custom CSS themes, fonts, and layout overrides on specific websites without affecting other tabs. |
| [Refined GitHub](https://tweedbrowser.com/extensions/refined-github/) | `Chrome Store` | Streamlines GitHub PRs, whitespace diffs, and repository navigation on iPad with Magic Keyboard. |
| [JSON Viewer / JSON Formatter](https://tweedbrowser.com/extensions/json-viewer/) | `Chrome Store` | Formats raw API responses into collapsible, syntax-highlighted JSON trees directly inside mobile WebKit. |
| [RSSHub Radar](https://tweedbrowser.com/extensions/rsshub-radar/) | `Chrome Store` | Detects RSS, Atom, and RSSHub feeds on the active page in one tap from the extensions toolbar. |
| [SponsorBlock for YouTube](https://tweedbrowser.com/extensions/sponsorblock/) | `Chrome Store` | Skips sponsored segments and intros when watching YouTube on the web in desktop or tablet layout. |
| [Return YouTube Dislike](https://tweedbrowser.com/extensions/return-youtube-dislike/) | `Chrome Store` | Restores community dislike counts on YouTube web pages when restricted to youtube.com. |
| [SingleFile](https://tweedbrowser.com/extensions/singlefile/) | `Chrome Store` | Packages an entire web page with styles and images into one self-contained HTML file saved to Files. |
| [Wappalyzer](https://tweedbrowser.com/extensions/wappalyzer/) | `Chrome Store` | Inspects frontend frameworks, analytics, and CMS layers on any site directly from the toolbar popup. |
| [Readwise Highlighter / Hypothesis](https://tweedbrowser.com/extensions/readwise-hypothesis/) | `Chrome Store` | Web annotation and article clipping workflows run inside Tweed tabs alongside Split View note-taking. |
| [Yomitan (Popup Dictionary)](https://tweedbrowser.com/extensions/yomitan/) | `Chrome Store` | Instant hover and tap dictionary lookups with local offline dictionaries inside mobile WebKit tabs on iPad and iPhone. |
| [uBlacklist](https://tweedbrowser.com/extensions/ublacklist/) | `Chrome Store` | Hides unwanted content farms and spam domains directly from Google Search result pages via per-domain permissions. |
| [Vimium](https://tweedbrowser.com/extensions/vimium/) | `Chrome Store` | Turns an iPad with Magic Keyboard into a keyboard-first browser with link hints, smooth scrolling, and Vim keybindings. |
| [Enhancer for YouTube](https://tweedbrowser.com/extensions/enhancer-for-youtube/) | `Chrome Store` | Adds granular playback speed rules, theater sizing, and clean player controls on youtube.com while paired with Tweed's native PiP. |
| [Raindrop.io](https://tweedbrowser.com/extensions/raindrop-io/) | `Chrome Store` | Saves links, tags, and highlighted passages straight to your cross-platform Raindrop collections from the toolbar popup. |
| [LanguageTool](https://tweedbrowser.com/extensions/languagetool/) | `Chrome Store` | Checks grammar, clarity, and spelling inside web editors and email compose boxes across English, Japanese, and European languages. |
| [Octotree — GitHub code tree](https://tweedbrowser.com/extensions/octotree/) | `Chrome Store` | Adds a collapsible IDE-style file tree on github.com repositories—handy on iPadOS horizontal Split View. |
| [Wayback Machine](https://tweedbrowser.com/extensions/wayback-machine/) | `Chrome Store` | Checks Internet Archive snapshots for broken 404 URLs and archives live reference pages in one tap. |
| [uBlock Origin / uBlock Origin Lite](https://tweedbrowser.com/extensions/ublock-origin/) | `Built in free` | No extension slot needed. Tweed blocks ads and cross-site trackers natively on device using EasyList rules—free and lighter on battery. |
| [AdGuard / AdBlock Plus](https://tweedbrowser.com/extensions/adguard-adblock/) | `Built in free` | Built-in on-device content blocking handles banners and tracking scripts out of the box with zero cloud telemetry. |
| [Consent-O-Matic / Cookie Notice Blockers](https://tweedbrowser.com/extensions/consent-o-matic/) | `Built in free` | Common cookie and consent pop-ups are hidden natively by Tweed’s on-device content blocker without an extra plugin. |
| [Privacy Badger](https://tweedbrowser.com/extensions/privacy-badger/) | `Built in free` | Cross-site tracker blocking and isolated Face ID Incognito Spaces are built directly into Tweed at no cost. |
| [Immersive Translate (Bilingual Translation)](https://tweedbrowser.com/extensions/immersive-translate/) | `Built in free` | Tweed includes native 24-language side-by-side bilingual translation powered by on-device Apple Translation—free with zero API keys. |
| [Dark Reader](https://tweedbrowser.com/extensions/dark-reader/) | `Built in free` | Tweed’s built-in Dark Mode Enhanced dims stubborn bright-white sites comfortably at night without running heavy per-page JS. |
| [Picture-in-Picture Extension](https://tweedbrowser.com/extensions/google-pip/) | `Built in free` | Switch from a playing video tab to your notes or another site and Tweed floats the player into PiP automatically. |
| [Mercury / Postlight Reader](https://tweedbrowser.com/extensions/mercury-reader/) | `Built in free` | Clutter-free Reader view with customizable typography and themes is built right into the address bar, free forever. |
| [Image Downloader / Media Saver](https://tweedbrowser.com/save-webpage-images-iphone/) | `Built in free` | Tweed’s built-in [Media Collector](https://tweedbrowser.com/save-webpage-images-iphone/) gathers every image and video on the current page in one tap (or run Chrome Image Downloader). |
| [iCloud Passwords & Apple Passkeys](https://tweedbrowser.com/extensions/icloud-passwords/) | `iOS / WebKit` | Works automatically across every Tweed tab through native iOS and iPadOS system Autofill—no Chrome extension needed. |
| [1Password (Desktop Chrome Extension)](https://tweedbrowser.com/extensions/1password/) | `iOS / WebKit` | The desktop Chrome plugin relies on a Mac/PC companion bridge; enable 1Password in iOS Settings › Autofill & Passwords to fill seamlessly in Tweed. |
| [KeePassXC / KeePassium / Strongbox](https://tweedbrowser.com/extensions/keepassium-strongbox/) | `iOS / WebKit` | KeePassXC-Browser requires desktop native messaging; on iOS, KeePassium or Strongbox fill KDBX vaults directly via Apple Autofill. |
| [React / Vue / Redux DevTools](https://tweedbrowser.com/extensions/react-vue-devtools/) | `iOS / WebKit` | Requires desktop Chromium DevTools protocol panels, which Apple WebKit does not expose to mobile browser extensions. |
| [Google Chrome Account Sync Add-ons](https://tweedbrowser.com/extensions/chrome-profile-sync/) | `iOS / WebKit` | Extensions tied to chrome.identity desktop profile tokens cannot run on iOS; Tweed syncs bookmarks, tabs, and Spaces via Apple iCloud. |
| [Desktop Companion / Native Messaging Add-ons](https://tweedbrowser.com/extensions/native-messaging/) | `iOS / WebKit` | iOS app sandboxing blocks extensions that communicate with local macOS/Windows binaries; pure web-API Manifest V3 extensions work best. |

## 13 iPad & iPhone Browsers Side by Side

| Browser | Vertical tabs & Spaces | 1-window Split View | Chrome extensions | Free adblock | Bilingual Reader | Sync & platform scope |
| --- | --- | --- | --- | --- | --- | --- |
| [Tweed Browser](https://tweedbrowser.com/) | Collapsible sidebar + tinted Spaces | iPad & iPhone | MV3 (1 free) | On-device EasyList | 24-lang side-by-side free | Apple iCloud (iPad & iPhone) |
| [Safari](https://tweedbrowser.com/safari-alternative-ipad/) | Sidebar / Tab Groups | 2 OS windows | Safari apps only | Separate app | Full-page replace | Apple iCloud (all Apple) |
| [Google Chrome](https://tweedbrowser.com/chrome-alternative-ipad/) | Top strip / grid | No | None | None | Full-page replace | Google Account (cross-OS) |
| [Arc / Arc Search](https://tweedbrowser.com/arc-alternative-ipad/) | Grid / quick sheet | No | None | Basic | No | Browser Company account |
| [Zen Browser](https://tweedbrowser.com/zen-browser-ios/) | Desktop only | Desktop only | No iOS app | No iOS app | No iOS app | Desktop macOS / Win / Linux |
| [Dia Browser](https://tweedbrowser.com/dia-browser-ios/) | Desktop only | Desktop only | No iOS app | No iOS app | No iOS app | Desktop macOS only |
| [Comet Browser](https://tweedbrowser.com/comet-browser-ios/) | Desktop AI | Assistant | Desktop only | Extension/plan | AI action | Perplexity account |
| [HalfSheet](https://tweedbrowser.com/halfsheet-alternative-ipad/) | Minimal | Floating sheet | None | No | No | Local session |
| [Orion Browser](https://tweedbrowser.com/orion-browser-alternative/) | Tab tree | No | Experimental Chrome & Firefox | Built in | Standard reader | iCloud (macOS, iPad, iPhone) |
| [Brave](https://tweedbrowser.com/brave-alternative-ios/) | Top strip / grid | No | None | Shields | No | Brave Sync (cross-OS) |
| [Firefox](https://tweedbrowser.com/firefox-alternative-ios/) | Top strip / grid | No | None | Tracking only | Full-page replace | Mozilla Account (cross-OS) |
| [Vivaldi](https://tweedbrowser.com/vivaldi-alternative-ios/) | Top strip / switcher | No | None | Built in | Full-page replace | Vivaldi Account (cross-OS) |
| [Microsoft Edge](https://tweedbrowser.com/edge-alternative-ipad/) | Top strip / grid | No | Very limited | Toggle | Full-page replace | Microsoft Account (cross-OS) |

## Which browser fits which job

No single browser wins every workflow on iPad and iPhone:

- **Stay on Safari** if you open 3–5 casual tabs, depend heavily on macOS/iPadOS Handoff, and only use Safari App Store extensions.
- **Use Orion** if your daily desktop browser is macOS Orion and you want live Mac-to-iPhone tab sync or experimental Firefox add-ons.
- **Use Chrome, Firefox, Brave, or Vivaldi** if real-time history and open-tab sync with Windows, Linux, or Android is your top requirement.
- **Use [Tweed Browser](https://tweedbrowser.com/)** ([繁體中文版](https://tweedbrowser.com/tw/)) when you manage 15–30+ tabs on iPad or iPhone, want an [Arc](https://tweedbrowser.com/arc-alternative-ipad/) / [Zen](https://tweedbrowser.com/zen-browser-ios/) / [Dia](https://tweedbrowser.com/dia-browser-ios/) / [Comet](https://tweedbrowser.com/comet-browser-ios/)-style vertical sidebar with color-tinted Spaces, need [single-window Split View](https://tweedbrowser.com/split-screen-browser-ipad/) (vs [HalfSheet](https://tweedbrowser.com/halfsheet-alternative-ipad/)), want [Tampermonkey without IPA sideloading](https://tweedbrowser.com/tampermonkey-ios/), need to [batch-save all images from a webpage on iPhone](https://tweedbrowser.com/save-webpage-images-iphone/), or want free native [ad blocking](https://tweedbrowser.com/adblock-browser-ios/), [24-language bilingual translation](https://tweedbrowser.com/bilingual-translation-browser-ios/), [Dark Mode Enhanced](https://tweedbrowser.com/dark-mode-browser-ios/), and [automatic YouTube PiP](https://tweedbrowser.com/youtube-pip-browser-ios/).

## License

Documentation and compatibility data in this repository are licensed under [CC-BY-4.0](./LICENSE).
