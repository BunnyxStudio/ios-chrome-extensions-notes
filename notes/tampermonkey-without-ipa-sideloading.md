# Tampermonkey & User Scripts on iOS Without IPA Sideloading

Running user scripts on iPhone and iPad has historically pushed users toward one of three frustrating paths:

1. **Sideloading unofficial IPA files** via AltStore, SideStore, or Xcode—requiring a computer or VPN loopback, re-signing every 7 days on free Apple IDs, and trusting unverified third-party binaries.
2. **Paying for separate Safari wrapper apps** on the App Store while staying locked inside Safari's horizontal tab strip.
3. **Giving up on scripts entirely** inside Google Chrome for iOS, which exposes no extension runtime.

Full guide on the web: [tweedbrowser.com/tampermonkey-ios/](https://tweedbrowser.com/tampermonkey-ios/) · Markdown: [tweedbrowser.com/tampermonkey-ios.md](https://tweedbrowser.com/tampermonkey-ios.md)

## How native WebKit Manifest V3 user scripts work on iOS 26+

Inside [Tweed Browser](https://tweedbrowser.com/) (`v1.0.13`, verified with Tampermonkey `v5.5` and Violentmonkey on iPadOS 26 and iOS 26+):

1. Open **Settings › Extensions › Add Extension** directly inside Tweed (standard App Store install, no Mac or IPA file).
2. Add **Tampermonkey** (or **Violentmonkey**) after inspecting its requested permissions.
3. Open **Settings › Extensions › Tampermonkey** and explicitly toggle on **Allow User Scripts**. Apple WebKit requires this user-authorized toggle before any script can inject custom JavaScript.
4. Restrict website access to only the specific domains where your scripts run (for example `github.com` or a course portal) so banking, email, and checkout pages remain untouched.
5. Opening an Incognito (Private) tab or Face ID-locked Private Space automatically pauses every installed extension.

## Comparison of iOS user-script setups

| Method | App Store native | 7-day re-signing | Cost | Per-domain isolation | Incognito auto-pause |
| --- | --- | --- | --- | --- | --- |
| [Tweed + Tampermonkey](https://tweedbrowser.com/tampermonkey-ios/) | Yes | None | Free (1 active extension) | Built-in per-domain toggle | Automatic |
| Sideloaded IPA (AltStore / SideStore) | No | Every 7 days (free ID) | Free (setup overhead) | Varies | Varies |
| Tampermonkey for Safari | Yes | None | Paid App Store app | Safari site settings | Per-extension config |
| Chrome (iOS) | Yes | None | Free | Not supported | Not supported |

## Keeping your script list lightweight

On mobile WebKit, running heavy DOM-mutating scripts on every page hurts scroll smoothness and battery. Because Tweed natively handles [EasyList ad & tracker blocking](https://tweedbrowser.com/adblock-browser-ios/), cookie banner hiding, [24-language bilingual translation](https://tweedbrowser.com/bilingual-translation-browser-ios/), [Dark Mode Enhanced](https://tweedbrowser.com/dark-mode-browser-ios/), and [automatic Picture in Picture](https://tweedbrowser.com/youtube-pip-browser-ios/) for free, your free active Chrome extension slot stays dedicated to Tampermonkey—and your scripts stay focused on site-specific tweaks.
