# ZacharyZell Homebrew Tap

Official Homebrew formulae for ZacharyZell's open-source macOS apps.

## GlassGrid You (`v1.9.0`, Build `15`)

Native Swift 6 & Liquid Glass macOS Multiview client for YouTube, YouTube TV, and 18 streaming services.

### Install from MIT Source (Sandbox-Clean & Node-Free)

Requires macOS 14.0+ and Xcode 16+. Sparkle `2.10.1` (`XCFramework`) is staged locally inside Homebrew's build sandbox so `brew install` compiles offline cleanly without `HOMEBREW_NO_SANDBOX=1` or Node:

```bash
brew tap ZacharyZell/tap
brew install glassgrid-you
```

To expose `GlassGrid You.app` in `/Applications`:

```bash
ln -sf "$(brew --prefix)/opt/glassgrid-you/GlassGrid You.app" "/Applications/GlassGrid You.app"
```

### Pre-Built Signed & Apple-Notarized `.dmg` (`$12` One-Time)

Prefer a pre-built, Developer ID–signed, Apple-notarized Universal `.dmg` with Sparkle 2 automatic updates and 1-click Stream Deck / Raycast plugins? Get it at [glassgridyou.com](https://glassgridyou.com/#pricing).
