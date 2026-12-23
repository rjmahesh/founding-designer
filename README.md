# founding-designer

A Claude skill that works the way a founding designer does: it writes a brief, crafts brand directions, sketches wireframes, styles the interface with you, then brings in a fresh reviewer. It asks the questions and shows you options at every step. You make the calls.

## Example output

Two one-sentence prompts, each done three ways by Claude Opus 5.6: no brief and no process, a brief only, and a brief with the full process.

**"Design a mobile social media app."**

[![Three versions of a social app, side by side](examples/social-app-preview.jpg)](examples/social-app.mp4)

[Watch the MP4](examples/social-app.mp4) or [try the full-process version](https://rjmahesh.github.io/founding-designer/examples/social-app/)

**"Design a desktop note-taking app."**

[![Three versions of a notes app, side by side](examples/notes-app-preview.jpg)](examples/notes-app.mp4)

[Watch the MP4](examples/notes-app.mp4) or [try the full-process version](https://rjmahesh.github.io/founding-designer/examples/notes-app/)

## How it works

| Step | What happens |
| --- | --- |
| 1. The brief | It interviews you about the person, the problem, the device and the limits, then writes one page for you to correct |
| 2. The brand | It asks how this should feel, collects references, and comes back with three directions to pick from |
| 3. The product | It looks at how real apps solve the same problem, then draws low-fidelity wireframes to pick from |
| 4. The interface | It draws one key screen four ways, from functional to highly stylized, and you decide how far to go |
| 5. The review | An agent that hasn't seen the conversation checks the design against the brief |

## Install

Copy `SKILL.md` into a `founding-designer` folder in your skills directory (for Claude Code, `~/.claude/skills/founding-designer/`), or upload the packaged `founding-designer.skill` file in Claude's skill settings.

Using something else? Paste `SKILL.md` above your prompt.

## Use it

Give it your laziest prompt, like "design a notes app", and it'll start asking questions.

## Requirements

None. It works best when the model can browse the web, render images and start a second agent.

## Contents

| Path | Purpose |
| --- | --- |
| `SKILL.md` | The process Claude follows |
| `founding-designer.skill` | The same skill, packaged for upload |
| `examples/` | Both comparisons as MP4s with preview stills, and the two working prototypes |

## License

MIT
