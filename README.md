<div align="center">
  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512" width="120" height="120">
    <rect width="512" height="512" rx="64" fill="#0f0f1a"/>
    <rect x="64" y="64" width="384" height="384" rx="32" fill="#1a1a2e" stroke="#ff6b35" stroke-width="4"/>
    <text x="256" y="310" text-anchor="middle" font-family="sans-serif" font-size="200" font-weight="bold" fill="#ff6b35">W</text>
  </svg>
  <h1>Writing Scheduler</h1>
  <p>Lightweight editorial calendar with drag-and-drop. Schedule writing tasks, track drafts vs published status, and link to GitHub commits.</p>

  ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
  ![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat)
  ![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat)
</div>

---

## Overview

Lightweight editorial calendar with drag-and-drop. Schedule writing tasks, track drafts vs published status, and link to GitHub commits.

Built as a single-file HTML application — no build tools, no frameworks, no external dependencies. Just open `index.html` in any modern browser.

## Features

- Monthly calendar grid with drag-and-drop note scheduling
- Draft / Published status tracking with color badges
- Link notes to GitHub commits for traceability
- Unscheduled notes sidebar for backlog management
- localStorage persistence — no account needed
- Dark theme with orange accent

## Quick Start

1. Clone the repository
2. Open `index.html` in your browser
3. Create a new note and drag it onto a calendar date
4. All data persists in localStorage

```bash
git clone https://github.com/soumendrak/writing-scheduler.git
cd writing-scheduler
open index.html
```

## Usage

- **New Note**: Click "+ New Note" button
- **Schedule**: Drag a note from the sidebar onto any calendar day
- **Unschedule**: Drag a note from the "Notes for Selected Day" back to "Unscheduled Notes"
- **Status**: Toggle between Draft and Published per note
- **GitHub Link**: Add commit URLs to notes for traceability

## Project Structure

```
writing-scheduler/
├── index.html    # The complete application
├── LICENSE       # MIT License
└── README.md     # This file
```

## Dark Theme

All projects in this suite share a consistent dark theme:

| Token | Color | Usage |
|-------|-------|-------|
| `--bg` | `#0f0f1a` | Page background |
| `--surface` | `#1a1a2e` | Cards, headers, panels |
| `--accent` | `#ff6b35` | Buttons, highlights, borders |
| `--text` | `#e0e0e0` | Body text |

## Contributing

Contributions welcome! Open an issue or submit a PR.

## License

MIT © [Soumendra Kumar Sahoo](https://github.com/soumendrak)
