# SendForSign Skill for Claude Code

A [Claude Code](https://claude.ai/code) skill that enables full interaction with the [SendForSign](https://sendforsign.com) API — a document signing platform.

## What this skill does

Once installed, Claude can help you:

- Create and send contracts for signing (HTML or PDF)
- Manage templates and placeholders
- Add recipients and configure signing workflows
- Upload and download documents (PDF, DOCX)
- Markup PDFs with sign fields at exact coordinates
- Manage clients, users, and webhooks
- Handle all SendForSign API operations via natural language

Works in both English and Russian.

## Installation

### Option 1 — Copy files manually

Copy the `.claude/` directory from this repo into your project root:

```bash
git clone https://github.com/sendforsign/skill.git /tmp/sfs-skill
cp -r /tmp/sfs-skill/.claude /your/project/
```

### Option 2 — Clone directly into your project

```bash
cd /your/project
git clone https://github.com/sendforsign/skill.git .sfs-skill
cp -r .sfs-skill/.claude .
rm -rf .sfs-skill
```

### Option 3 — Global install (available in all projects)

```bash
git clone https://github.com/sendforsign/skill.git /tmp/sfs-skill
cp -r /tmp/sfs-skill/.claude/skills/sendforsign ~/.claude/skills/
```

## Setup

Add your API credentials to a `.env` file in your project:

```
SENDFORSIGN_API_KEY=your_api_key_here
SENDFORSIGN_CLIENT_KEY=your_client_key_here
```

Get your API key from [app.sendforsign.com](https://app.sendforsign.com) → Settings → API.

## Usage

After installation, just describe what you need in Claude Code:

```
Create a contract for John Doe to sign and send it to john@example.com
```

```
Upload this PDF and add a signature field on page 1
```

```
Разметь этот договор и поставь плейсхолдеры на все переменные значения
```

```
Show me all contracts for client abc123
```

## Requirements

For PDF markup functionality, the following CLI tools must be installed:

```bash
# macOS
brew install poppler

# Ubuntu/Debian
apt-get install -y poppler-utils

# CentOS/RHEL
yum install -y poppler-utils
```

`poppler-utils` provides `pdftoppm` and `pdftohtml`, used to render PDF pages and extract text coordinates.

## File structure

```
.claude/
└── skills/
    └── sendforsign/
        ├── SKILL.md                  # Skill instructions for Claude
        ├── references/
        │   └── api-reference.md      # Full SendForSign API reference
        └── scripts/
            └── render_pdf.py         # PDF rendering + coordinate extraction
```

## Links

- [SendForSign website](https://sendforsign.com)
- [API documentation](https://docs.sendforsign.com)
- [Claude Code](https://claude.ai/code)
