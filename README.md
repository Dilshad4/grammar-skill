# Central Kurdish Grammar Skill

A skill for AI assistants that writes, translates, corrects and reviews Central
Kurdish (Sorani) in the official spelling of the Kurdistan Region Ministry of
Education.

| File | What it is |
|---|---|
| `SKILL.md` | The skill: 26 rules, 14 extra tips, character codes and an example bank. It works on its own. |
| `ckb-gramer-source.md` | The Ministry's guide that the rules are based on, kept unchanged for checking. |

## Use

- **Skill upload:** put `SKILL.md` in a folder named `ckb-grammar` and upload that folder.
- **Claude Code:** copy `SKILL.md` to `~/.claude/skills/ckb-grammar/SKILL.md`.
- **Custom GPT:** upload `SKILL.md` under Knowledge, and add this to Instructions:

  > For every Kurdish text you write, translate, correct or review, first read
  > SKILL.md in full and follow all of it, including the final check.

## Sources

- Rules: the spelling summary by the Ministry of Education's Spelling and
  Punctuation Committee, 2026-2027. All rights belong to its owners.
- Extra tips: "Kurdish Orthography" by Diako Hashemi.

To change a rule, check it against `ckb-gramer-source.md` first.
