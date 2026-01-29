# PowerShell Development Environment Setup Guide (VS Code + Windows Terminal)

## Why this combination?
This is the most recommended combination for writing, debugging, and running PowerShell scripts.
- **Visual Studio Code (VS Code)**: Free, lightweight, and powerful editor + PowerShell-specific extensions for IntelliSense, debugging, and Git integration.
- **Windows Terminal**: Much prettier and more convenient than the default cmd or PowerShell window with tabs, split windows, themes, and fonts (as of 2026, the latest Windows default app).

PowerShell 7+ installation recommended (winget install --id Microsoft.PowerShell --source winget)

## 1. VS Code Installation & Basic Setup
1. Download and install from https://code.visualstudio.com/ (Windows 64-bit recommended)
2. After installation, run it → Click the Extensions icon in the left sidebar (or press Ctrl+Shift+X).
3. Type **PowerShell** in the search bar → Install **ms-vscode.PowerShell** (Microsoft official).
→ Restart VS Code after installation (It will automatically suggest a PowerShell ISE theme → Recommended!)

### List of Required/Highly Recommended Extensions
- **PowerShell** (ms-vscode.PowerShell) → Required! Includes script autocompletion, debugging, and PSScriptAnalyzer (code quality check)
- **PowerShell ISE Theme** → Automatically installable via PowerShell extensions (retains the classic ISE feel)
- **Error Lens** → Highlights code errors in real time (inline error messages instead of red underlines)
- **GitHub Copilot** or **GitHub Copilot Chat** → AI code suggestions (free and paid versions available, also works well with PowerShell)
- **Trailing Spaces** → Highlights unnecessary whitespace at the end of code (keeps code clean)
- **Better Comments** → Color-codes comments (#TODO, #NOTE, etc.)
- **Markdown All in One** → Convenient for writing wikis or README.md files

Install with a single command (in the terminal):
```powershell
code --install-extension ms-vscode.PowerShell
code --install-extension usernamehw.errorlens
code --install-extension oderwat.indent-rainbow # Indentation color coding (optional)