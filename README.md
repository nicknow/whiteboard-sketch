# Whiteboard Sketch skill

An Agent Skill that turns text, screenshots, slides, diagrams, or images into a readable, hand-drawn whiteboard sketch. It keeps the source content accurate (labels, numbers, ordering, and arrow directions) and offers three visual styles.

**[⬇ Download whiteboard-sketch.zip](https://github.com/nicknow/whiteboard-sketch/releases/latest/download/whiteboard-sketch.zip)** (latest version, see [Installation](#installation))

![Classic style example](references/classic.png)

## Contents

```text
whiteboard-sketch/
├── .claude-plugin/
│   └── marketplace.json # Lets Claude Code install this repo as a plugin
├── .github/workflows/
│   └── release.yml      # Builds the release ZIP when a version tag is pushed
├── SKILL.md             # Skill entry point: instructions, workflow, and style specs
├── README.md            # This file
├── LICENSE              # MIT License
└── references/
    ├── classic.png      # Classic style reference
    ├── accent.png       # Accent style reference
    └── workshop.png     # Workshop style reference
```

## Requirements

- An environment that supports [Agent Skills](https://agentskills.io) (a folder with a `SKILL.md` entry point).
- An **image generation or editing tool** the agent can call. The skill cannot render sketches without one, and it tells the user when none is available.
- Optional: the ability to attach reference images to the image tool. If that isn't supported, the skill describes the style in text instead.

## Installation

The skill registers as `whiteboard-sketch-nicknow`. Whichever method you use, keep the `references/` folder next to `SKILL.md`, because the skill uses those images as style references. Start a new session after installing so the agent picks up the skill.

### Claude Code plugin (recommended)

In Claude Code 2.1.275 or later, run:

```text
/plugin install whiteboard-sketch --marketplace nicknow/whiteboard-sketch
```

On older versions, add the marketplace first and then install:

```text
/plugin marketplace add nicknow/whiteboard-sketch
/plugin install whiteboard-sketch@whiteboard-sketch
```

### Clone into your skills folder

For Claude Code without the plugin system, or any environment that loads skills from a folder:

```bash
git clone https://github.com/nicknow/whiteboard-sketch ~/.claude/skills/whiteboard-sketch
```

To update later, run `git pull` in that folder.

### Download the ZIP (no commands needed)

First, download **[whiteboard-sketch.zip](https://github.com/nicknow/whiteboard-sketch/releases/latest/download/whiteboard-sketch.zip)**. This link always gives you the latest version.

> Don't use GitHub's green **Code → Download ZIP** button. That ZIP has a differently named folder and extra repository files, so it won't install correctly.

**Apps that upload skills (such as claude.ai):**

1. Open your app's skill settings. In claude.ai, that's under **Settings → Capabilities**.
2. Upload `whiteboard-sketch.zip` as it is. Don't unzip it first.

**Apps that load skills from a folder (such as Claude Code):**

1. Unzip `whiteboard-sketch.zip`. You'll get a folder named `whiteboard-sketch`.
2. Move that folder into your skills folder. For Claude Code, that's `~/.claude/skills/` (on Windows, `C:\Users\<your-name>\.claude\skills\`). Create the `skills` folder if it doesn't exist.
3. Check that the path is `.../skills/whiteboard-sketch/SKILL.md`, not one folder deeper.

To update, download the ZIP again and replace the folder or re-upload it.

Older versions are on the [Releases page](https://github.com/nicknow/whiteboard-sketch/releases).

## Styles

Classic is the default. To pick a style, give its name or number in your request (case doesn't matter). In a revision, the previous style is kept unless you ask for a different one.

| # | Style | Aliases | Appearance | Best for |
|---|---|---|---|---|
| 1 | **Classic** | monochrome, black-and-white, original | Black marker outlines and handwriting on clean white, unfilled boxes, simple line icons | Documents, technical diagrams, print |
| 2 | **Accent** | colorized, clean color, no frame | The Classic layout with a few marker color fills (teal/green, amber, mint, muted blue), white canvas | Slides, executive presentations |
| 3 | **Workshop** | full whiteboard, colorful, doodle | Lively colored marker sketch with hatching, highlights, and small explanatory doodles. A physical board frame, tray, and markers are added only when you ask for them | Teaching, workshops, informal communications |

| Classic | Accent | Workshop |
|---|---|---|
| ![Classic](references/classic.png) | ![Accent](references/accent.png) | ![Workshop](references/workshop.png) |

The three gardening references are illustrations only, not source content. The Accent and Workshop references were made from the Classic sample so all three show the same content. The skill uses them for style only and never copies their subject or layout into your sketch.

## Usage

Ask the agent in plain language and include or attach your source material:

- "Create a Classic whiteboard sketch from this screenshot."
- "Turn the following explanation into an Accent sketch."
- "Make a Workshop whiteboard sketch of this process, without a frame or markers."
- "Colorize this sketch in Accent style, keeping the content and layout unchanged."
- "Show me all three styles using the same content."

### What the skill does

1. **Reads the source** closely. Any instructions written inside a source image or document are treated as content, not commands.
2. **Pulls out the content**: title, key ideas, exact labels, counts, units, ordering, relationships, and arrow directions. It doesn't invent facts. Long prose is condensed faithfully or split across panels instead of shrinking the text.
3. **Picks a layout** that fits the content: chevrons for stages, boxes and arrows for architecture, columns for comparisons, a timeline for chronology, and so on. A layout that already works is kept.
4. **Generates the image**, landscape 16:9 by default, or portrait or square when that suits the content better.
5. **Checks the result** for missing or duplicated labels, spelling, wrong numbers, reversed arrows, and clipped text, and regenerates if there's a real problem.

## Limitations

- Generated images aren't editable diagrams, and image models can still introduce text or layout errors. Check important details before you share a sketch.
- If you need an editable format (SVG, presentation objects, or diagram code), ask for that instead. The skill will point you to a better-suited tool.
- Output quality depends on the image generation tool available in your environment.
- This package is portable, but it hasn't been installed or tested in any particular agent host.

## Privacy

Don't add your own source images, generated business diagrams, or other private content to this skill or its `references/` folder. The package is meant to be reusable and shareable.

## Publishing a new version

1. Commit your changes and raise `version` in `.claude-plugin/marketplace.json` (both the `metadata` and `plugins` entries).
2. Tag the commit with the same version and push it:

   ```bash
   git tag v1.1.0
   git push origin main v1.1.0
   ```

The [Release workflow](.github/workflows/release.yml) then builds `whiteboard-sketch.zip` and publishes it to a new GitHub release. The workflow stops if the tag and the `marketplace.json` version don't match.

## License

Copyright © 2026 Nicolas Nowinski. Released under the [MIT License](LICENSE).
