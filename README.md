# RoboBracket (Ralph Edition)

Tournament management system for robotics competitions - built using the Ralph Wiggum Technique.

## What is This?

This is a **Ralph-built** version of RoboBracket, where an AI agent (Claude Opus) autonomously implements the entire application from specifications using continuous iteration loops.

## The Ralph Wiggum Technique

Ralph is an AI development methodology where:
- The AI operates autonomously in a loop: `while :; do cat PROMPT.md | claude ; done`
- Each iteration: reads specs → picks most important task → implements → tests → commits
- Context resets between iterations (deterministic, no memory pollution)
- Backpressure (tests/builds) ensures quality
- Human sits **outside** the loop, observing and tuning

## Project Structure

```
robobracket-ralph/
├── loop.sh                    # Ralph loop script
├── PROMPT_plan.md            # Planning mode instructions
├── PROMPT_build.md           # Building mode instructions
├── AGENTS.md                 # Operational guide (Ralph maintains)
├── IMPLEMENTATION_PLAN.md    # Task list (Ralph generates/updates)
├── specs/                    # Requirements specifications
│   └── tournament-system.md  # RoboBracket spec
└── src/                      # Application code (Ralph builds)
```

## Running Ralph

### 1. Create Implementation Plan
```bash
./loop.sh plan 5
```
Ralph reads specs, analyzes gaps, creates prioritized task list in `IMPLEMENTATION_PLAN.md`.

### 2. Build from Plan
```bash
./loop.sh 20
```
Ralph implements tasks one at a time, running tests and committing after each success.

### 3. Watch and Learn
Observe Ralph's behavior. When he fails in specific ways, add guardrails to prompts or improve backpressure mechanisms.

## Differences from Original RoboBracket

- **Original (Orion-built):** Human-guided development with Claude assistance
- **Ralph (This repo):** Fully autonomous AI development with human observation

## Requirements

- [Claude CLI](https://github.com/anthropics/claude-cli) installed
- Anthropic API key configured
- Node.js 18+ (for the app Ralph will build)
- PostgreSQL (for the app)

## Safety

Ralph runs with `--dangerously-skip-permissions` (no approval prompts). This bypasses safety checks, so:
- ⚠️ Run in a sandboxed environment
- ⚠️ Don't run on your main machine with sensitive credentials
- ⚠️ Use isolated Docker containers or remote environments (Fly Sprites, E2B, etc.)

## Credits

- **Ralph Wiggum Technique:** [@GeoffreyHuntley](https://x.com/GeoffreyHuntley)
- **Guide:** https://github.com/ghuntley/how-to-ralph-wiggum
- **Built by:** Orion (AI assistant) for Jamie
- **Original RoboBracket:** https://github.com/theorionbot/robobracket

## License

MIT
