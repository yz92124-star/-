# Claude Office Skills Setup

## Setup completed on 2026-03-18

### Steps performed

1. **Cloned repository**
   ```bash
   git clone https://github.com/tfriedel/claude-office-skills.git ~/claude-office-skills
   ```

2. **Created Python virtual environment**
   ```bash
   cd ~/claude-office-skills
   python3 -m venv venv
   ```

3. **Installed Python dependencies**
   ```bash
   venv/bin/pip install -r requirements.txt
   ```
   Installed: python-pptx, openpyxl, pypdf, defusedxml, lxml, Pillow, pdf2image, markitdown, six

4. **Installed Node.js dependencies**
   ```bash
   npm install --ignore-scripts
   ```
   Installed: pptxgenjs, playwright, react, react-dom, react-icons, sharp

   > Note: Playwright Chromium browser download was skipped (network restriction in this environment).
   > The `html2pptx` workflow requires Chromium; use a system-installed Chromium if available.

5. **Linked skills to Claude Code**
   ```bash
   ln -s ~/claude-office-skills/public/docx ~/.claude/skills/docx
   ln -s ~/claude-office-skills/public/pdf  ~/.claude/skills/pdf
   ln -s ~/claude-office-skills/public/pptx ~/.claude/skills/pptx
   ln -s ~/claude-office-skills/public/xlsx ~/.claude/skills/xlsx
   ```

### Available skills

| Skill | Path | Purpose |
|-------|------|---------|
| `pptx` | `~/.claude/skills/pptx` | PowerPoint presentation creation and editing |
| `docx` | `~/.claude/skills/docx` | Word document creation and editing |
| `xlsx` | `~/.claude/skills/xlsx` | Excel spreadsheet creation and editing |
| `pdf`  | `~/.claude/skills/pdf`  | PDF manipulation and conversion |

### Repository location

`~/claude-office-skills/`

Refer to `~/claude-office-skills/CLAUDE.md` for full usage instructions.
