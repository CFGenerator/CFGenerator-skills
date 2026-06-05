# New Skill Checklist

Copy this into a checklist comment when you start a new skill from this template.

## Before first commit

- [ ] Update `name` and `description` in `SKILL.md` frontmatter
- [ ] Description has both English and Chinese trigger keywords
- [ ] Update `compatibility` to list actual Python/dep requirements
- [ ] Update `metadata.author` if not CFGenerator
- [ ] Update `metadata.version` to `0.1.0`
- [ ] Replace `<Skill Name>` and one-liner in `README.md`
- [ ] Update LICENSE year + name (currently `2026 CFGenerator`)

## Before publishing

- [ ] `SKILL.md` frontmatter complete
- [ ] At least one `scripts/*.py` runs with `--help` without error
- [ ] Actually executed the entry script end-to-end once, output verified
- [ ] No `__pycache__/`, `*.zip`, `backup-tmp/`, or other junk in tree
- [ ] `README.md` has a runnable usage example

## Directory naming

- Lowercase letters, digits, hyphens only
- Max 64 chars
- No leading/trailing hyphen
- No consecutive hyphens (`--`)
- Must match the `name:` field in `SKILL.md`
