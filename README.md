# copilot-wireframe

> **Part of [sdd-vscode-agents](https://github.com/SufficientDaikon/sdd-vscode-agents)** — install the full collection for the complete SDD pipeline + UI/UX lifecycle.

A VS Code Copilot agent plugin that creates low-fidelity HTML/CSS wireframes for every screen in the information architecture.

## What it does

The **wireframe** agent produces wireframes:
- Creates grayscale, layout-focused HTML/CSS wireframes
- Covers every screen in the information architecture sitemap
- Includes responsive annotations for mobile/tablet/desktop
- Uses a consistent grid system and spacing
- Adds placeholder content with realistic proportions
- Creates an index.html navigation page linking all wireframes

## Hooks included

| Hook | Event | What it does |
|------|-------|-------------|
| **IA detection** | `SessionStart` | Auto-detects information-architecture.md for wireframe planning |
| **Wireframe completion** | `Stop` | Checks for wireframes/ directory and suggests next step (UX design or design review) |

## Install

### Via Copilot CLI
```bash
copilot plugin install SufficientDaikon/copilot-wireframe
```

### Via VS Code settings

Clone the repo and add to your `settings.json`:
```json
"chat.plugins.paths": {
    "/path/to/copilot-wireframe": true
}
```

### Via local path
```bash
git clone https://github.com/SufficientDaikon/copilot-wireframe.git
copilot plugin install ./copilot-wireframe
```

## Usage

Switch to the **wireframe** agent in VS Code chat, then:
```
Create wireframes for all screens in the information architecture
```
**Expected output**: A wireframes/ directory with HTML/CSS wireframes for every screen plus an index.html overview.

## Pipeline position

```
info-arch -> **wireframe** -> ux-design
```

## Full collection

This agent works best as part of the full SDD + UI/UX pipeline. Install all 13 agents:

```bash
copilot plugin install SufficientDaikon/sdd-vscode-agents
```

See the [full collection](https://github.com/SufficientDaikon/sdd-vscode-agents) for documentation and the complete agent list.

## License

MIT
