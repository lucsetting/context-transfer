# Context Transfer

Claude Code skill that packages the whole conversation into one self-contained copy-paste block, so a brand-new chat can continue from where you left off.

## Install

```bash
npx skills add lucsetting/context-transfer
```

Or copy `SKILL.md` to `~/.claude/skills/context-transfer/SKILL.md`.

## Use

Type `/context-transfer` (optionally followed by what the new chat will focus on), copy the block it returns, and paste it as the first message of a new chat.
