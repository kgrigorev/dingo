@AGENTS.md

# Claude Code

- Before editing Go code, invoke the `use-modern-go` skill shipped in `.claude/skills/` and apply its guidance for the go.mod Go version.
- When `test-driven-development` and `test-design` disagree, `test-design` wins on test doubles and on tests written after the code. `.claude/skills/VENDORED-test-design.md` gives the source commit and the license of the `.claude/skills/test-design` copy.
