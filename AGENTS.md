# AGENTS.md - Awesome Oh-My

This file provides guidance for AI coding agents working in this repository.

## Project Overview

This is an **Awesome List** - a curated collection of projects following the `oh-my-*` naming convention. It is a **documentation-only repository** with no build system, tests, or code to execute.

### Repository Structure

```
awesome-oh-my/
├── README.md           # The main awesome list (primary file to edit)
├── CONTRIBUTING.md     # Contribution guidelines for humans
└── AGENTS.md           # This file - guidance for AI agents
```

## Build/Lint/Test Commands

**None required.** This is a markdown-only repository.

### Validation

To validate changes:
1. Ensure markdown syntax is correct
2. Verify all links are valid and point to real repositories
3. Check alphabetical ordering within categories
4. Confirm entries follow the naming convention `oh-my-*`

### Link Validation (Optional)

```bash
# Check for broken links using markdown-link-check (if installed)
npx markdown-link-check README.md
```

## Code Style Guidelines

### Markdown Formatting

1. **Entry Format**: Each project entry must follow this exact format:
   ```markdown
   - **[Project Name](URL)** - Brief description.
   ```
   
   Example:
   ```markdown
   - **[Oh My Zsh](https://github.com/ohmyzsh/ohmyzsh)** - A delightful community-driven framework for managing your zsh configuration.
   ```

2. **Alphabetical Ordering**: Entries within each category MUST be in alphabetical order by project name (ignoring "Oh My" prefix for sorting).

3. **Bold Project Names**: Always wrap the project name link in `** **` for bold formatting.

4. **Descriptions**: 
   - Start with a capital letter
   - End with a period
   - Be concise (one sentence, typically under 100 characters)
   - Do not use promotional language ("amazing", "best", etc.)

5. **Categories**: Projects are organized into:
   - Shell Frameworks
   - Prompt Engines
   - Developer Tools
   - System & Utilities

### Naming Convention Requirements

Projects MUST follow the `oh-my-[tool]` naming pattern to be included:
- ✅ `oh-my-zsh`, `oh-my-posh`, `oh-my-tmux`
- ❌ `my-zsh-config`, `awesome-tmux`, `zsh-framework`

### Quality Criteria

Before adding a project, verify:
1. Follows `oh-my-*` naming convention
2. Is a configuration manager/framework/theme engine (NOT just dotfiles)
3. Has a public repository with active maintenance (commits within 2 years)
4. Has genuine tooling/automation beyond plain configuration files

## Git Workflow

### Branch Naming
- `add/[project-name]` - Adding a new project
- `fix/[description]` - Fixes to existing content
- `update/[project-name]` - Updating project descriptions

### Commit Messages
Use conventional commits:
```
add: oh-my-newproject to Developer Tools
fix: correct alphabetical ordering in Shell Frameworks
update: improve description for Oh My Zsh
```

### Pull Request Guidelines
1. PR title should describe the change clearly
2. Link to the project repository being added
3. Verify the project meets all requirements from CONTRIBUTING.md

## What NOT To Do

1. **Do not add dotfile repositories** - These belong on [dotfiles.github.io](https://dotfiles.github.io/)
2. **Do not add abandoned projects** - No commits for 2+ years
3. **Do not add theme-only projects** - Must have configuration framework/tooling
4. **Do not break alphabetical ordering**
5. **Do not modify the license section**

## Common Tasks

### Adding a New Project

1. Identify the correct category
2. Find the alphabetical position within that category
3. Add entry in the correct format:
   ```markdown
   - **[Project Name](https://github.com/org/repo)** - Description.
   ```
4. Verify the link works
5. Commit with message: `add: oh-my-projectname to [Category]`

### Updating a Description

1. Keep descriptions factual and concise
2. Match the existing tone and style
3. Do not add promotional language

### Removing a Project

1. Projects may be removed if:
   - Repository is deleted/archived
   - No activity for 2+ years
   - Does not meet naming convention
2. Commit with message: `remove: oh-my-projectname (reason)`

## External References

- [Awesome Manifesto](https://github.com/sindresorhus/awesome/blob/main/awesome.md)
- [Awesome Lint](https://github.com/sindresorhus/awesome-lint)
- [Contribution Guidelines](./CONTRIBUTING.md)
