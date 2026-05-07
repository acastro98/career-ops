# Setup Guide

## Prerequisites

- [Codex](https://developers.openai.com/codex) installed and configured
- Node.js 18+ (for PDF generation and utility scripts)
- (Optional) Go 1.21+ (for the dashboard TUI)

## Quick Start (5 steps)

### 1. Clone and install

```bash
git clone <your-career-ops-fork-url>
cd career-ops
npm install
npx playwright install chromium   # Required for PDF generation
```

### 2. Configure your profile

```bash
cp config/profile.example.yml config/profile.yml
```

Edit `config/profile.yml` with your personal details: name, email, target roles, narrative, proof points.

### 3. Add your CV

Create `cv.md` in the project root with your full CV in markdown format. This is the source of truth for all evaluations and PDFs.

(Optional) Create `article-digest.md` with proof points from your portfolio projects/articles.

### 4. Configure portals

```bash
cp templates/portals.example.yml portals.yml
```

Edit `portals.yml`:
- Update `title_filter.positive` with keywords matching your target roles
- Add companies you want to track in `tracked_companies`
- Customize `search_queries` for your preferred job boards

### 5. Start using

Open Codex in this directory:

```bash
codex
```

Then paste a job offer URL or description. Career-ops will automatically evaluate it, generate a report, create a tailored PDF, and track it.

For headless or batch-style execution, use `codex exec`:

```bash
codex exec --cd . --sandbox workspace-write --model gpt-5.5 \
  "Use AGENTS.md. Evaluate this job URL with career-ops: https://example.com/job"
```

## Available Commands

| Action | How |
|--------|-----|
| Evaluate an offer | Paste a URL or JD text |
| Search for offers | Ask Codex: `career-ops scan` |
| Process pending URLs | Ask Codex: `career-ops pipeline` |
| Generate a PDF | Ask Codex: `career-ops pdf` |
| Batch evaluate | Ask Codex: `career-ops batch` |
| Check tracker status | Ask Codex: `career-ops tracker` |
| Fill application form | Ask Codex: `career-ops apply` |

## Verify Setup

```bash
node cv-sync-check.mjs      # Check configuration
node verify-pipeline.mjs     # Check pipeline integrity
```

## Build Dashboard (Optional)

```bash
cd dashboard
go build -o career-dashboard .
./career-dashboard --path ..  # Opens TUI pipeline viewer
```
