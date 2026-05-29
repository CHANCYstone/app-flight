# App Flight

A spec-driven skill series for [Claude Code](https://claude.ai/claude-code) that helps you build iOS Apps from 0 to 1.

App Flight is adapted from [First Flight](https://github.com/anthropics/courses/tree/master/first_flight) (for websites) — reimagined for **iOS native development** with SwiftUI.

## What It Does

App Flight guides you through 6 structured documents before writing a single line of code. When you hand these docs to an AI coding agent, it has everything it needs to build your app autonomously.

```
BRIEF.md          → What is this app? Who is it for?
PRD.md             → What screens, navigation, features for v1?
DESIGN.md          → What does it look like? (Apple HIG + custom tokens)
ARCHITECTURE.md    → SwiftUI? SwiftData? What tech stack?
CONTENT.md         → App copy, App Store metadata, onboarding text
AGENTS.md          → Entry point for AI — ties everything together
```

Then: **plan.md + phases** → Build it phase by phase with AI, reviewing each milestone.

## Installation

Copy the skills to your Claude Code skills directory:

```bash
# Clone the repo
git clone https://github.com/CHANCYstone/app-flight.git

# Copy skills to Claude Code
cp -r app-flight/skills/* ~/.claude/skills/
```

Or symlink for easy updates:

```bash
ln -s $(pwd)/app-flight/skills/app-flight* ~/.claude/skills/
```

Restart Claude Code. The `app-flight` skills will appear in your skill list.

## Usage

Just tell Claude Code:

> "I want to build an iOS app"

Or invoke directly:

```
/app-flight
```

App Flight will guide you through each step interactively. Two modes available:

- **Interactive** (recommended) — Answer questions step by step
- **Batch** — Give a project description, get 6 draft documents with `{{TODO}}` markers

## Skills Overview

| Skill | Step | Output |
|---|---|---|
| `app-flight` | Entry point | Flow navigation |
| `app-flight-brief` | 1 | `BRIEF.md` (200-400 words) |
| `app-flight-prd` | 2 | `iterations/v1-launch/PRD.md` |
| `app-flight-design` | 3 | `DESIGN.md` (Apple HIG + YAML tokens) |
| `app-flight-architecture` | 4 | `ARCHITECTURE.md` |
| `app-flight-content` | 5 | `iterations/v1-launch/CONTENT.md` |
| `app-flight-agents` | 6 | `AGENTS.md` + `CLAUDE.md` |
| `app-flight-phases` | Dev | `.plan/plan.md` + `phases/*.md` |

## Key Features

- **SwiftUI-first** — Default to SwiftUI with Swift 6 strict concurrency
- **Apple HIG aligned** — Design tokens respect iOS conventions (SF Pro, Dynamic Type, continuous corners, system colors, Dark Mode)
- **8 design presets** — System Native, Branded, Dark Geek, Warm Friendly, Minimal Tool, Content Reader, Game Style, Luxury Brand
- **5 tech stack presets** — Simple Tool, Content/Social, Productivity, E-commerce/Subscription, Data-intensive
- **Beginner-friendly** — Path A (plain language) vs Path B (technical) for every question
- **Iteration support** — v1-launch → v2-widget → v3-dark-mode, each with its own PRD + phases
- **iOS-specific** — App Store metadata, system permissions, TestFlight, signing, Privacy Manifest, Haptics strategy

## Project Structure

```
app-flight/
├── skills/
│   ├── app-flight/                  # Main entry point
│   │   └── SKILL.md
│   ├── app-flight-brief/            # Step 1: BRIEF
│   │   ├── SKILL.md
│   │   ├── assets/brief-template.md
│   │   └── references/
│   ├── app-flight-prd/              # Step 2: PRD
│   │   ├── SKILL.md
│   │   └── assets/prd-template.md
│   ├── app-flight-design/           # Step 3: DESIGN
│   │   ├── SKILL.md
│   │   ├── assets/design-template.md
│   │   └── references/presets.md
│   ├── app-flight-architecture/     # Step 4: ARCHITECTURE
│   │   ├── SKILL.md
│   │   ├── assets/architecture-template.md
│   │   └── references/stacks.md
│   ├── app-flight-content/          # Step 5: CONTENT
│   │   ├── SKILL.md
│   │   └── assets/content-template.md
│   ├── app-flight-agents/           # Step 6: AGENTS
│   │   ├── SKILL.md
│   │   └── assets/
│   └── app-flight-phases/           # Dev: Phase management
│       ├── SKILL.md
│       └── assets/
└── README.md
```

## Credits

- Adapted from **First Flight** by [candobear](https://github.com/anthropics/courses)
- Built for [Claude Code](https://claude.ai/claude-code) by Anthropic

## License

MIT
