# Lair

I'm building Lair to help me run tabletop roleplaying games. During a game, I want to find the notes I prepared for a scene and keep track of what changes as the players act. Lair explores how those two jobs can fit into one workspace.

## Looking around

This repo is where I work through ideas for Lair. You'll find rough notes, open questions, and prototypes at different stages. If you're curious about how I work and what I care about in a tool like this, here are a few places to start.

### Try the prototypes

The interactive prototypes run in Storybook. Use a recent LTS version of Node.js and run these commands from the repository root.

```bash
npm ci
npx nx run @lair/ui:storybook
```

Storybook opens automatically in your browser.

### Explore the project

- The [UI prototypes](libs/ui) contain the React components and their stories. The [domain models](libs/domain) describe prepared material and the state of a game in progress.
- [Project philosophy](docs/planning/ttrpg-app-philosophy.md) explains what Lair is meant to help with. [Running Mode findings](docs/planning/running-mode/findings.md) record what I've learned from exploring different designs for use at the table.
