# AGENTS Guidelines for This Repository

This repository contains a Next.js application for the [AGENTS.md](https://agents.md) project.
When working on the project interactively with an AI coding agent like Claude Code, please
follow the guidelines below to ensure a smooth development experience with Hot Module
Replacement (HMR) and efficient workflows.

## Project Overview

This is a Next.js application that:
- Explains the AGENTS.md format and its benefits
- Provides examples of AGENTS.md files for different projects
- Serves as a reference implementation demonstrating AGENTS.md best practices

## 1. Development Workflow

### Starting the Development Server

**Always use `npm run dev`** (or `pnpm dev`, `yarn dev`) while iterating on the application:
- This starts Next.js in development mode with hot-reload enabled
- Changes to components and pages will automatically refresh in the browser
- TypeScript errors will be shown in real-time

**Do NOT run `npm run build` during agent sessions:**
- Production builds switch the `.next` folder to production assets
- This disables hot reload and can leave the dev server in an inconsistent state
- Production builds should only be run outside of interactive development workflows

### Development Server Management

**For Claude Code users:**
- Start the dev server in the background: `npm run dev`
- The server will continue running while you make changes
- Monitor the terminal output for compilation errors or warnings
- If you encounter issues, restart the dev server before running a production build

## 2. Dependency Management

When adding or updating dependencies:

1. **Install the dependency:**
   ```bash
   npm install <package-name>
   # or for dev dependencies
   npm install -D <package-name>
   ```

2. **The lockfile will be automatically updated** (`package-lock.json`)

3. **Restart the development server** to ensure Next.js picks up the new dependencies

4. **Verify the changes work** before committing

## 3. Coding Conventions

### File Organization
- **TypeScript preferred:** Use `.tsx` for components, `.ts` for utilities
- **Component structure:** Co-locate component-specific styles with components
- **Page routing:** Follow Next.js conventions in the `pages/` directory
- **Components:** Shared components go in `components/` directory

### Code Style
- Use functional components with React Hooks
- Prefer named exports for components
- Use TypeScript types and interfaces for props
- Follow existing patterns in the codebase for consistency

### Naming Conventions
- **Components:** PascalCase (e.g., `ExampleCard.tsx`)
- **Utilities:** camelCase (e.g., `formatDate.ts`)
- **Constants:** UPPER_SNAKE_CASE (e.g., `MAX_ITEMS`)

## 4. Testing and Quality Checks

### Before Committing

Always run these commands before creating a commit:

```bash
npm run lint    # Check for linting errors
```

If a test suite exists:
```bash
npm run test    # Run all tests
```

### For Claude Code Users

When making changes:
1. **Make the code changes** using Edit or Write tools
2. **Run lint checks** to catch issues early
3. **Test manually** in the browser at http://localhost:3000
4. **Fix any errors** before committing
5. **Create descriptive commit messages** that explain the "why" not just the "what"

## 5. Common Tasks and Commands

| Command            | Purpose                                            | When to Use |
| ------------------ | -------------------------------------------------- | ----------- |
| `npm run dev`      | Start Next.js dev server with HMR                  | Always during development |
| `npm run lint`     | Run ESLint checks                                  | Before committing |
| `npm run test`     | Execute test suite (if present)                    | Before committing |
| `npm run build`    | Production build                                   | **Never during agent sessions** |

## 6. File Structure Reference

```
/
├── components/       # Reusable React components
├── pages/           # Next.js pages and routing
│   ├── _app.tsx    # App wrapper
│   └── index.tsx   # Homepage
├── public/          # Static assets
├── styles/          # Global styles
├── AGENTS.md        # This file - guidelines for agents
├── README.md        # Project documentation
└── package.json     # Dependencies and scripts
```

## 7. Claude Code Specific Tips

### Efficient Workflows
- **Use the Task tool** for multi-step operations (exploration, refactoring)
- **Read before editing:** Always read files before making changes
- **Make focused changes:** Edit specific sections rather than rewriting entire files
- **Test incrementally:** Verify each change works before moving to the next

### Common Patterns
- **Adding a new page:** Create in `pages/` directory, Next.js handles routing automatically
- **Adding a component:** Create in `components/` directory, import where needed
- **Updating styles:** Use Tailwind CSS classes (already configured)
- **TypeScript errors:** Fix them immediately, don't let them accumulate

### Troubleshooting
- **HMR not working:** Restart the dev server
- **TypeScript errors:** Check imports and types
- **Lint errors:** Run `npm run lint` for details
- **Port already in use:** Kill the existing process or use a different port

## 8. Git and Version Control

### Branching Strategy
- **Feature branches:** Create descriptive branch names (e.g., `feature/add-examples`)
- **Commit often:** Small, focused commits are better than large ones
- **Descriptive messages:** Explain what changed and why

### Before Pushing
1. Ensure dev server is running without errors
2. Run lint checks
3. Test changes manually
4. Verify all files are properly formatted
5. Write a clear commit message

---

## Summary

Following these guidelines ensures that AI-assisted development with Claude Code (or other
agents) stays fast, efficient, and reliable. The key principles are:

- Always use `npm run dev` for development
- Never run production builds during agent sessions
- Test and lint before committing
- Follow TypeScript and file organization conventions
- Make incremental, focused changes

When in doubt, restart the dev server rather than running a production build.
