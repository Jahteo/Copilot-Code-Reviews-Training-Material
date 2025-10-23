# AI-Assisted Code Reviews Setup

Quick setup guide for learning AI-assisted code reviews with GitHub Copilot. Get everything configured to practice with real code examples.

- [Prerequisites](#prerequisites)
- [GitHub Copilot Setup](#github-copilot-setup)
- [Repository Setup](#repository-setup)
- [VS Code Configuration](#vs-code-configuration)
- [Verification](#verification)
- [Next Steps](#next-steps)

## Prerequisites

**Required:**
- **GitHub account** with **GitHub Copilot subscription**
  - 30-day free trial available at [github.com/features/copilot](https://github.com/features/copilot)
- **Visual Studio Code** (latest version)
- **Git** for repository management
- **Node.js 18+** for running the practice project


## GitHub Copilot Setup

### 1. Verify Copilot Access

Check if you already have access: [github.com/settings/copilot](https://github.com/settings/copilot)

**If you need to subscribe:**
- Visit [github.com/features/copilot](https://github.com/features/copilot)
- Start free trial or subscribe ($10/month)

### 2. Install VS Code Extensions

**Required extensions:**
1. **GitHub Copilot** (`GitHub.copilot`)
2. **GitHub Copilot Chat** (`GitHub.copilot-chat`)

**Install via VS Code:**
1. Open Extensions (`Ctrl+Shift+X` / `Cmd+Shift+X`)
2. Search for "GitHub Copilot"
3. Install both extensions
4. Restart VS Code

### 3. Authenticate

1. Open VS Code
2. Sign in to GitHub when prompted (or use Command Palette → "GitHub: Sign In")
3. Verify Copilot icon appears in status bar

## Repository Setup

**Recommended: Use TaskFlow**

TaskFlow is a React task management app with realistic components perfect for practicing code reviews.

**Fork and clone:**
1. **Fork** [github.com/bitovi/taskflow](https://github.com/bitovi/taskflow)
2. **Clone your fork:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/taskflow.git
   cd taskflow
   ```
3. **Install dependencies:**
   ```bash
   npm install
   ```
4. **Start development server:**
   ```bash
   npm run dev
   ```
5. **Open in VS Code:**
   ```bash
   code .
   ```

**Alternative: Use your own repository**
- JavaScript/TypeScript codebase with 5+ files
- Preferably a web application (React, Vue, Angular, etc.)
- Code that could benefit from review and improvements

## VS Code Configuration

**Essential keyboard shortcuts:**
- `Ctrl+I` / `Cmd+I` - Inline chat (used in Steps 1-2)
- `Ctrl+Shift+I` / `Cmd+Shift+I` - Sidebar chat (used in Step 2)
- `Ctrl+Shift+P` / `Cmd+Shift+P` - Command Palette (used in Steps 3-5)
- `Ctrl+Shift+G` / `Cmd+Shift+G` - Source Control panel (used in Step 4)
- `Tab` - Accept Copilot suggestion
- `Esc` - Dismiss Copilot suggestion

**Command Palette features you'll use:**
- "GitHub Copilot: Review and Comment" (Step 3)
- "GitHub Copilot: Review Uncommitted Changes" (Step 4)

## Verification

**Test basic functionality:**

1. **Copilot suggestions:**
   - Open a `.js` or `.ts` file in your repository
   - Start typing `function calculateTotal(`
   - You should see AI suggestions appear
   - Press `Tab` to accept

2. **Inline chat:**
   - Highlight any function in your code
   - Press `Ctrl+I` / `Cmd+I`
   - Type "explain this function" and press Enter
   - You should get an explanation

3. **Sidebar chat:**
   - Press `Ctrl+Shift+I` / `Cmd+Shift+I`
   - Type "what does this codebase do?" and press Enter
   - You should get a response about your repository

4. **For TaskFlow users:**
   - Verify `npm run dev` works and application loads
   - Check that key files exist:
     - `components/task-list.tsx` (used in Step 1)
     - `app/(dashboard)/page.tsx` (used in Steps 2, 3)

<details>
<summary>🔧 Click Here for Troubleshooting</summary>

### GitHub Copilot Issues

**Copilot not showing suggestions:**
1. **Check subscription**: Visit [github.com/settings/copilot](https://github.com/settings/copilot)
2. **Verify authentication**: Command Palette → "GitHub: Sign Out" then "GitHub: Sign In"
3. **Restart VS Code**: Sometimes needed after installation

**Extensions not working:**
1. **Reinstall extensions**: Uninstall and reinstall both Copilot extensions
2. **Check extension status**: View → Extensions, ensure both are enabled
3. **Reload window**: Command Palette → "Developer: Reload Window"

### Repository Issues

**TaskFlow setup problems:**
1. **Node.js version**: Ensure you have Node.js 18 or higher (`node --version`)
2. **Clean install**: Delete `node_modules` and run `npm install` again
3. **Port conflicts**: If port 5173 is busy, Vite will suggest an alternative

**Copilot not helpful with your code:**
1. **Language support**: Works best with JavaScript, TypeScript, Python, and popular languages
2. **File content**: Ensure files contain meaningful code, not just configuration
3. **Try TaskFlow**: Use the recommended repository for consistent results

### VS Code Issues

**Performance problems:**
1. **Close unused files**: Too many open files can slow down suggestions
2. **Update VS Code**: Ensure you're running a recent version
3. **Disable conflicting extensions**: Other AI tools might interfere

</details>

## Next Steps

✅ **Setup complete!** You're ready to start the training.

**Continue to:** [Step 1 - Quick Inline Review](1-quick-inline-review.md)

Start learning AI-assisted code reviews! 🚀
