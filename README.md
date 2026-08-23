# /eli5 — visual explanations for total beginners

A [Claude Code skill](https://code.claude.com/docs/en/skills) that explains any topic like the reader knows **nothing** about it — as a published HTML page where big, friendly hand-drawn SVG diagrams carry the story and words play backup.

Run:

```
/eli5 how does our auth flow work
/eli5 what is a message queue
/eli5 how does openclaw work
```

and Claude will:

1. Read the relevant code first if the topic lives in your codebase, so the explanation is accurate.
2. Build a single self-contained HTML page: a one-sentence hook, then numbered steps — each one heading + one big inline SVG diagram + one caption — ending with a short recap.
3. Publish it as a private Artifact and hand you the link.

The rules the skill enforces: pictures over prose, zero unexplained jargon (technical terms arrive in parentheses *after* the plain-language idea), a concrete running example with named characters, and diagrams where every shape means something.

## Install

Clone straight into your Claude Code skills directory:

```bash
git clone https://github.com/pjerryhu/eli5-skill ~/.claude/skills/eli5
```

That's it — `/eli5 <topic>` is available in your next Claude Code session. To install for a single project instead, clone into `.claude/skills/eli5` inside that project.

## Requirements

- Claude Code with the Artifact tool available (claude.ai account), so the page can be published and linked. Without it, Claude can still write the HTML file locally.

## License

MIT — see [LICENSE](LICENSE).
