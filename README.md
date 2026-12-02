# From Videos to Textbook to Telegram Bot

Created: 2026-12-02
Last Updated: 2026-12-02

A small command-line demo. One lecture video becomes a textbook lesson. The same lesson file becomes the knowledge of a course bot.

**The one idea:** the textbook is the bot's brain. Change one line in the textbook, and the bot's next answer changes. No retraining, no separate bot content.

The real versions: [BADM 554 Intelligent Textbook](https://vishalsachdev.github.io/badm554-textbook/) and the BADM 554 Telegram course agents.

## Requirements

- [Claude Code](https://claude.com/claude-code) CLI, signed in (`claude`)
- [uv](https://docs.astral.sh/uv/) for the site preview (`uvx`)

## The flow (about 10 minutes)

| Step | Say | Run |
|---|---|---|
| 1. Video | "This is all I start with: the words of a 6-minute video." | `head -5 01-video/transcript.txt` and `wc -w 01-video/transcript.txt` |
| 2. Textbook | "One prompt gives the transcript structure: sections, key terms, check questions." | `cat 02-textbook/make-lesson.prompt` then `./make-lesson` (about 25 s) |
| 2b. See it | "It is a plain Markdown file, and a site." | `cd 02-textbook && uvx --from mkdocs-material mkdocs serve` then open http://127.0.0.1:8000 |
| 3. Bot | "The bot gets the lesson file and one rule: answer only from the textbook." | `cat ask` then `./ask "Why do JOINs matter?"` |
| 3b. Guardrail | "It does not invent what the textbook does not say." | `./ask "When are office hours?"` |
| 4. The idea | "Now I edit the textbook, not the bot." | `echo "Office hours: Thursdays at 4 PM on Zoom." >> 02-textbook/docs/lesson.md` then `./ask "When are office hours?"` |
| 5. Real thing | "Same pattern at course scale: 40 lessons, a Telegram chat." | Show the live textbook site and the Telegram bot on the phone |

## If something fails

- `./make-lesson` is slow or fails: `cp fallback/lesson-generated.md 02-textbook/docs/lesson.md` and continue.
- No network for the site preview: open `02-textbook/docs/lesson.md` in an editor.
- Reset after a run: `cp fallback/lesson-generated.md 02-textbook/docs/lesson.md`.

## Files

- `01-video/transcript.txt`: the script of one BADM 554 concept video ("Why JOINs Matter").
- `02-textbook/`: the prompt, the generated lesson and a MkDocs config.
- `make-lesson`: transcript to lesson, one `claude -p` call.
- `ask`: the bot, one `claude -p` call with the lesson as its only source.
- `fallback/`: a generated lesson and the lesson from the real textbook, for comparison.

The real bot adds what this demo leaves out: retrieval across many lessons, per-learner memory, evals and a Telegram transport.

## Resources

Textbook:

- [Intelligent Textbooks](https://dmccreary.github.io/intelligent-textbooks/) by Dan McCreary: the method behind the textbook, with learning graphs, glossaries and MicroSims.
- [ibook-skills](https://github.com/dmccreary/ibook-skills): the agent skills that generate chapters, quizzes, glossaries and MicroSims.
- [BADM 554 Intelligent Textbook](https://vishalsachdev.github.io/badm554-textbook/): the live course textbook this demo is cut from.
- [MkDocs Material](https://squidfunk.github.io/mkdocs-material/): the site builder.

Video:

- [HyperFrames](https://github.com/heygen-com/hyperframes): HTML rendered to video. The course's animated lecture videos are built with it, from the same scripts.

Course tools:

- [Canvas MCP](https://github.com/vishalsachdev/canvas-mcp): connects an agent to Canvas courses.
- [Claude Code](https://claude.com/claude-code): the agent used for every step here.
