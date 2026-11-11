# Reelcraft Wiki

**You built the code. Now make it go viral.**

Reelcraft turns any codebase, product, or blog post into a high-retention 9:16 vertical viral video in seconds. Studio-grade, open-source alternative to `/brag` for developers.

- Repo: https://github.com/dusmamud/reelcraft
- Live showcase: https://dusmamud.github.io/reelcraft/
- npm: https://www.npmjs.com/package/reelcraft
- Render: Hyperframes, 1080x1920 60fps MP4, Frame-1 poster thumbnail, captions

## Overview

Reelcraft is an AI Agent Skill and standalone CLI engine. It inspects your project to detect theme, brand colours and logo, scripts a high-retention 4-beat storyboard, generates studio narration, and outputs a 1080x1920 60fps MP4 — with poster, captions and hashtags.

Pipeline: Raw codebase / product input -> Theme & asset detection -> 4-beat storyboard (Hook, Mechanism, Demo, CTA) -> Kokoro / Edge-TTS voice + beat-synced music -> Hyperframes 60fps render.

## Quick Install

### AI Agent Skill (Antigravity, Claude Code, Cursor, Codex)

```bash
npx skills add -g https://github.com/dusmamud/reelcraft --skill reelcraft
```

### Standalone CLI

```bash
npx reelcraft init my-reel
npx reelcraft preview my-reel
npx reelcraft render my-reel
```

### Claude Code Plugin

```bash
/plugin marketplace add dusmamud/reelcraft
/plugin install reelcraft@reelcraft
```

## How To Use

In any codebase or folder, invoke:

```text
/reelcraft
/reelcraft --voice
/reelcraft --tone cyberpunk --voice
/reelcraft --voice --lang hindi
/reelcraft "Physical AI and Humanoid Robotics in 2026"
```

Flags: `--tone` (luminous, paper-and-ink, cyberpunk, terminal-hacker, apple-minimal, unhinged), `--format` vertical / landscape, `--duration` 15-30s, `--voice`, `--lang` en / hi, `--no-music`, `--no-sfx`.

## CLI Commands

```text
reelcraft init [name]     Scaffold a new reel project
reelcraft preview [path]  Launch instant live browser preview
reelcraft render [path]   Render reel to 1080x1920 MP4 video
reelcraft lint [path]     Fast static linting
reelcraft check [path]    Full headless browser runtime check
reelcraft doctor          Verify system dependencies and tools
```

## Links

- Contributing: see CONTRIBUTING.md in the repo
- Security: see SECURITY.md in the repo
- License: MIT