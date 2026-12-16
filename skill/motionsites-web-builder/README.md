# MotionSites Web Builder

This is a repository-local copy of the MotionSites Web Builder Claude skill, adapted to omit the upstream `examples/` and `media/` collections.

- Upstream: <https://github.com/Motionsites-AI/claude-skill>
- Snapshot: commit `a57e6d2` (23 November 2026)
- Copyright: MotionSites
- Licence: `LICENSE` applies to the included skill instructions, references and scripts. MotionSites' example prompts and media are not included here; the upstream licence does not permit redistributing them as a prompt or media collection.

The skill can be installed by copying this folder to `~/.claude/skills/motionsites-web-builder/` for Claude Code, or to the appropriate skills folder used by another agent. The upstream repository contains the complete sample prompts, media shelf and Claude Code plugin package. Obtain those directly from the upstream repository and follow its terms if you need them.

Start with `SKILL.md`. Screenshot QA in `scripts/shoot.py` requires Playwright; see the upstream installation instructions for setup.
