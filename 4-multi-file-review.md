# Step 4: Multi-File Review

## Introduction

Learn to use GitHub Copilot's automated multi-file review feature to quickly catch patterns and consistency issues across all your uncommitted changes. This provides a fast way to review multiple files at once before committing.

- [What You'll Learn](#what-youll-learn)
- [The Problem](#the-problem)
- [What You Need to Know](#what-you-need-to-know)
- [Technical Requirements](#technical-requirements)
- [Key Learnings](#key-learnings)
- [Next Steps](#next-steps)

## What You'll Learn

By the end of this step, you'll understand how to:

- **Use GitHub Copilot's multi-file review feature** to analyze all uncommitted changes at once
- **Quickly identify patterns and inconsistencies** across multiple files
- **Make fast decisions about cross-file improvements** using automated suggestions

## The Problem

**Scenario**: After working on several files, you have multiple uncommitted changes that need review before committing.

**Your Task**: Use GitHub Copilot's "Review Uncommitted Changes" feature to get automated suggestions across all modified files, then quickly accept valuable cross-file improvements.

## What You Need to Know

### GitHub Copilot's Multi-File Review Feature

**How to access:**
1. **Open the Source Control panel** in VS Code (`Ctrl+Shift+G`)
2. **Look for uncommitted changes** in the panel
3. **Click the speech bubble icon** with angle brackets inside (GitHub Copilot review icon) located above the commit message input field

**Alternative access:**
- **Command Palette** (`Ctrl+Shift+P`) → "GitHub Copilot: Review Uncommitted Changes"

**What happens during multi-file review:**
- Copilot analyzes all uncommitted changes together
- Generates suggestions that span multiple files
- Identifies patterns and inconsistencies across your changeset
- You can accept or reject each suggestion quickly

### Quick Evaluation for Multi-File Suggestions

**Accept if:**
- Fixes inconsistencies across multiple files
- Improves patterns throughout the codebase
- Low risk and clear benefit
- Aligns with project standards

**Reject if:**
- Over-engineered for minor inconsistencies
- Changes too many files unnecessarily
- Adds complexity without clear benefit

## Technical Requirements

✏️ **Practice multi-file review with this setup:**

**Option A: Use TaskFlow Repository**
1. **Make small changes** to multiple TaskFlow files (add comments, modify variable names, etc.)
2. **Don't commit the changes** yet
3. **Follow the review workflow** below

**Option B: Create Practice Files**
If you want to practice the workflow, create these two simple files with intentional inconsistencies:

**`file1.js`**
```javascript
// TODO: clean this up later
function add(a, b) {
  return a + b + 0; // unnecessary + 0
}

const userStatus = "active"
```

**`file2.js`**
```javascript
function greet(name) {
  return "Hello, " + name // missing semicolon
}

const user_status = "inactive"  // different naming convention
```

**Review Workflow:**

1. **Save changes but don't commit them** - Ensure you have uncommitted changes in your git repository

2. **Open Source Control panel** - Click the source control icon in VS Code's left sidebar

3. **Find the review option** - Look for the speech bubble icon (💬) next to "Changes" or try the Command Palette (`Cmd/Ctrl + Shift + P`) and search for "GitHub Copilot: Review and Comment"

4. **Evaluate suggestions quickly**:
   - **Accept at least 1 suggestion** that improves consistency across files
   - **Reject at least 1 suggestion** that feels unnecessary or over-engineered

5. **Save your changes** when finished

## Key Learnings

🔧 **Multi-File Scope**: This feature automatically reviews all uncommitted changes together, catching patterns you might miss when reviewing files individually.

⚖️ **Pattern Recognition**: GitHub Copilot can identify inconsistencies and suggest improvements that span multiple files in your changeset.

📝 **Cross-File Consistency**: Accept suggestions that improve consistency across your codebase; reject those that over-engineer minor differences.

🎨 **Quick Wins**: Use this for fast consistency checks before committing, then use interactive approaches for complex refactoring.

🧠 **Trust the Scope**: The feature works best when you have meaningful changes across multiple files that can benefit from consistency improvements.

## Next Steps

Now that you've learned to use automated multi-file review, you're ready for **Step 5: GitHub PR Integration**, where you'll learn to use GitHub Copilot in pull request reviews for collaborative code review.