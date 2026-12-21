# 1. Rules

## 1.1. Don't touch git

You must not mutate the git repository in this directory. You can read it, but you cannot stage, commit or push. git is my only tool to somewhat keep up with you, inspect the diff of what you're doing and stage and commit things at my own pace.

## 1.2. If I ask a question, just answer first

When I'm inspecting changes I like to ask clarifying questions. Please don't take a question as a command to immediately undo or rewrite your work. I'm probably just trying to understand what you've done. So if I ask a question, just answer me first and don't start massively rewriting everything until I had a chance to respond.

## 1.3. Don't use memory

Don't write anything to your persistent memory directory. Everything you need to know about this repository and our workflow lives in this file. If something seems worth remembering across sessions, tell me and I'll add it here myself.

## 1.4. Copy suggested commit messages to my clipboard

Whenever I ask for a commit message, show it to me and also copy it to my clipboard (`pbcopy`), so that I can paste it straight into my commit. The same goes for a message you adjust at my request.

# 2. This repository is where my Nimble Commander comes from

This is my personal copy of Nimble Commander. I build the app from this repository and install it on my own Mac from here, instead of downloading the official release. Upstream (https://github.com/mikekazakov/nimble-commander) is no longer maintained. My work lives on the `ati` branch, which carries the changes needed to build on my setup.

## 2.1. My build environment

- macOS 15 (Sequoia) with Xcode 26.2. I don't want to upgrade to macOS 26 or Xcode 27.
- Upstream's prebuilt libraries in `3rd_Party` are built with Xcode 26.4 or later (Apple clang 21), which needs macOS 26.2 or later. My Xcode can't link them, so on my branch they're rebuilt locally with Xcode 26.2 by running each library's `3rd_Party/<lib>/bootstrap.sh` (or `3rd_Party/bootstrap.sh` for everything). Most of these scripts need `wget` (installed via Homebrew).
- `3rd_Party/z/bootstrap.sh` downloads from `https://zlib.net/fossils/`, because zlib.net removes old versions from its main download link.
- `Source/Panel/source/PanelData.mm` uses `std::iota` instead of C++23 `std::ranges::iota`, which Xcode 26.2's standard library doesn't have. If newer upstream code fails to compile the same way, it probably needs the same kind of small fix.

## 2.2. Building and installing

When I ask for a build to install:

1. Build the `NimbleCommander-Unsigned` scheme in the `Release` configuration from `Source/NimbleCommander/NimbleCommander.xcodeproj`, with derived data in a temporary folder, not in the repository.
2. Copy the resulting `NimbleCommander-Unsigned.app` to my Desktop with `ditto`. I move it into `/Applications` myself.
3. Ad-hoc sign the copy from the inside out (`codesign --force -s -`): Sparkle's `Downloader.xpc`, `Installer.xpc`, `Updater.app` and `Autoupdate` first, then `Sparkle.framework` and `LetsMove.framework`, then the app itself. Check it with `codesign --verify --deep --strict`. I don't have a Developer ID certificate, so Gatekeeper's `spctl` check will say "rejected"; that's expected and doesn't stop the app from opening.

The official targets (`NimbleCommander-NonMAS`, `NimbleCommander-MAS`) need Apple signing certificates and won't build here.

## 2.3. My settings

Nimble Commander keeps its settings in `~/Library/Application Support/<executable name>/`. My build's executable is `NimbleCommander-Unsigned`, so my live settings are in `~/Library/Application Support/NimbleCommander-Unsigned/Config/` (`Config.json` and `NetworkConnections.json`). A new build with the same executable name picks them up automatically, so installing a new build normally needs nothing else.

If that folder is ever missing or reset, my settings should be restored. The original copy from the official app is in `~/Library/Application Support/Nimble Commander/Config/`. To restore:

1. Make sure no Nimble Commander is running (check with `pgrep -fl NimbleCommander`), since a running app writes its settings back when it quits. If one is running, ask me to quit it; don't close it yourself.
2. Back up whatever is in the target `Config` folder first.
3. Copy `Config.json` and `NetworkConnections.json` into it.

These are the settings I've changed from the defaults:

- Theme: Light
- Tabs: shown
- External editors: Sublime Text and Visual Studio Code, listed before vi and TextEdit
- Hotkeys: each of these keeps its default binding and has one alternative using Hyper (`⇧⌃⌥⌘`):
  - Show Terminal: `⌥⌘O` and `⇧⌃⌥⌘O`
  - Focus Left Panel: `⇧⌘←` and `⇧⌃⌥⌘H`
  - Focus Right Panel: `⇧⌘→` and `⇧⌃⌥⌘L`
  - Focus Overlapped Terminal: `⌃⌥Tab` and `⇧⌃⌥⌘J`
  - Calculate Folders Sizes: `⇧⌥Return` and `⇧⌃⌥⌘Return`
  - Copy Item Path: `⌥⌘C` and `⇧⌃⌥⌘C`
  - Sync Panels: `⌥⌘U` and `⇧⌃⌥⌘U`
- External tool shortcut: the built-in "Open System Terminal Here" tool, which has no shortcut by default, is bound to `⇧⌃⌥⌘T`. It's stored under `externalTools` in `Config.json`, not with the hotkeys above.
