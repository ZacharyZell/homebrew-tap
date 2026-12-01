# ZacharyZell Homebrew Tap

Official Homebrew formulae for ZacharyZell's open-source macOS apps.

## GlassGrid You (`v1.7.0`, Build `13`)

Native Swift 6 & Liquid Glass macOS Multiview client for YouTube, YouTube TV, and 18 streaming services.

### Install from MIT Source

Requires macOS 14.0+, Xcode 16+, and Node 20+ (used to bundle the embedded Stream Deck plugin). Because Swift Package Manager resolves `sparkle-project/Sparkle` from GitHub during the first build, pass `HOMEBREW_NO_SANDBOX=1`:

```bash
brew tap ZacharyZell/tap
HOMEBREW_NO_SANDBOX=1 brew install glassgrid-you
```

To expose `GlassGrid You.app` in `/Applications`:

```bash
ln -sf "$(brew --prefix)/opt/glassgrid-you/GlassGrid You.app" "/Applications/GlassGrid You.app"
```

### Pre-Built Signed & Apple-Notarized `.dmg` (`$12` One-Time)

Prefer a pre-built, Developer ID–signed, Apple-notarized Universal `.dmg` with Sparkle 2 automatic updates? Get it at [glassgridyou.com](https://glassgridyou.com/#pricing).
