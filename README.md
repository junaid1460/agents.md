# AGENTS.md

<p align="center">
  <img src="https://agents.md/og.png">
</p>

[AGENTS.md](https://agents.md) is a simple, open format for guiding coding agents.

Think of AGENTS.md as a README for agents: a dedicated, predictable place
to provide context and instructions to help AI coding agents work on your project.

## Why AGENTS.md?

When AI coding agents like Claude Code work on your project, they need context:
- How to run your dev server
- Which commands to use for testing
- Project-specific conventions and patterns
- Common pitfalls to avoid
- Where to find key files and configurations

AGENTS.md provides this context in a standardized location that agents can automatically discover and follow.

## How It Works

### For Users

1. **Create an AGENTS.md file** in your repository root
2. **Add project-specific guidance** for AI agents
3. **Let agents read and follow** the guidelines automatically

### For Claude Code

Claude Code and other AI coding agents automatically look for AGENTS.md files in your repository. When present, the agent will:
- Read the guidelines before starting work
- Follow project-specific conventions
- Use recommended commands and workflows
- Avoid known pitfalls

This makes AI-assisted development faster, more accurate, and aligned with your project's needs.

## Example AGENTS.md File

Below is a minimal example showing common sections:

```markdown
# AGENTS Guidelines

## Project Overview
This is a TypeScript monorepo using pnpm workspaces and Turborepo.

## Dev Environment Tips
- Use `pnpm dlx turbo run where <project_name>` to jump to a package instead of scanning with `ls`
- Run `pnpm install --filter <project_name>` to add packages to your workspace
- Use `pnpm create vite@latest <project_name> -- --template react-ts` for new React packages
- Check the name field in each package's package.json for the correct package name

## Testing Instructions
- Find the CI plan in .github/workflows/
- Run `pnpm turbo run test --filter <project_name>` for package-specific tests
- From package root, use `pnpm test` directly
- Focus on specific tests: `pnpm vitest run -t "<test name>"`
- All tests must pass before merging
- Always add/update tests for code changes

## Code Conventions
- TypeScript for all new code
- Functional components with hooks
- Co-locate tests with source files
- Run `pnpm lint` before committing

## PR Guidelines
- Title format: [<project_name>] <Description>
- Always run `pnpm lint` and `pnpm test` before committing
- Keep PRs focused on a single feature or fix
```

## Using AGENTS.md with Claude Code

### Quick Start

1. **Add AGENTS.md to your repository:**
   ```bash
   touch AGENTS.md
   ```

2. **Document your project's needs:**
   - Development server commands
   - Testing workflows
   - Code style preferences
   - Common tasks and patterns

3. **Start Claude Code:**
   Claude Code will automatically detect and read your AGENTS.md file

### Best Practices

**Be Specific:**
- Provide exact commands, not general descriptions
- Include file paths and directory structures
- Mention specific tools and versions when relevant

**Cover Common Tasks:**
- Starting the development environment
- Running tests and linters
- Building for production
- Database migrations (if applicable)
- Deployment procedures

**Prevent Common Mistakes:**
- Commands that shouldn't be run (e.g., production builds during development)
- Files that shouldn't be modified
- Dependencies that require special handling

**Keep It Updated:**
- Update AGENTS.md when workflows change
- Add notes about new tools or conventions
- Document lessons learned from AI-assisted sessions

### Example Workflows

**For Next.js Projects:**
```markdown
## Development
- Run `npm run dev` for development server with HMR
- Never run `npm run build` during development sessions
- Changes auto-reload at http://localhost:3000
```

**For Monorepos:**
```markdown
## Package Management
- List packages: `pnpm ls -r --depth -1`
- Add to workspace: `pnpm install --filter <package>`
- Run across all: `pnpm turbo run build`
```

**For Python Projects:**
```markdown
## Environment Setup
- Use virtual environment: `python -m venv .venv`
- Activate: `source .venv/bin/activate`
- Install deps: `pip install -r requirements.txt`
- Run tests: `pytest`
```

## Advanced Tips

### File Structure Guidance

Include a directory tree to help agents navigate:

```markdown
## Project Structure
/
├── apps/           # Application packages
├── packages/       # Shared libraries
├── tools/          # Build and dev tools
└── docs/           # Documentation
```

### Environment-Specific Notes

Document different environments:

```markdown
## Environments
- Development: Auto-reload, verbose logging
- Staging: Production-like, with debug symbols
- Production: Optimized builds, error tracking only
```

### Integration Points

Document how components interact:

```markdown
## Architecture
- Frontend: Next.js app in /apps/web
- API: Express server in /apps/api
- Database: PostgreSQL, migrations in /db
- Auth: NextAuth.js with GitHub provider
```

## Website

This repository also includes a Next.js website hosted at https://agents.md/
that explains the project's goals and provides examples.

### Running the Website Locally

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the development server:**
   ```bash
   npm run dev
   ```

3. **Open in browser:**
   Visit http://localhost:3000

4. **Make changes:**
   - Edit pages in `pages/`
   - Add components in `components/`
   - HMR will auto-reload changes

## Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Ensure lint and tests pass
5. Submit a pull request

See `AGENTS.md` in this repository for agent-specific development guidelines.

## License

This project is open source. See LICENSE file for details.
