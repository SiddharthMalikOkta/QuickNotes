# QuickNotes

A Claude Code skill that pulls Gong call data and creates formatted meeting notes in Google Drive.

## Prerequisites

You need the following MCP servers configured in your Claude Code setup:

- **Gong** — for pulling call data
- **Google Drive** — for creating docs

Ask your admin for the MCP server configuration details and add them to your `~/.claude/settings.json`.

## Setup

1. Clone this repo:
   ```bash
   git clone https://github.com/SiddharthMalikOkta/QuickNotes.git
   cd QuickNotes
   ```

2. Open Claude Code from inside this directory. The `/quicknotes` skill will be available automatically.

## Usage

```
/quicknotes Acme Corp
/quicknotes Acme Corp, Beta Inc
/quicknotes 2026-07-15 Acme Corp
/quicknotes 2026-07-15 Acme Corp, Beta Inc
```

Notes are saved to a `QuickNotes` folder in your Google Drive, one doc per date (`QN-YYYY/MM/DD`). Multiple accounts on the same date are combined into a single document.
