# Ditto skills

Open-source agent skills from [Ditto](https://heyditto.ai?utm_source=github&utm_medium=skills-repo&utm_campaign=full-send), built from how we ship. Install any of them with [`skills`](https://github.com/vercel-labs/skills); each one works in Claude Code, Codex, Cursor and other agents that read `SKILL.md`.

## full-send

Say "full send" and your coding agent takes a change from prompt to merged pull request: it implements and proves the change, opens the PR, works through review findings and CI, and merges only when [Ditto Review](https://heyditto.ai/product/review?utm_source=github&utm_medium=skills-repo&utm_campaign=full-send) approves the exact head commit and required checks are green. Say "full stop" to get the same work stopped ready for you to merge. It never bypasses branch protection.

```sh
npx skills add heydittoai/skills --skill full-send
```

Set up Ditto Review and the skill in about five minutes with [full-send/INSTALL.md](full-send/INSTALL.md). Read [SKILL.md](full-send/SKILL.md) for the full workflow. Two scripts come with it: `scripts/pr_gate.py` checks the whole merge gate in one call, and `scripts/merge_rate.py` counts how many of your full-send PRs merged with no human stepping in.

```sh
python3 -m unittest discover -s full-send/tests -p 'test_*.py'
```

`full-send` is adapted from Theo Browne's MIT-licensed [tstack](https://github.com/t3dotgg/tstack); see [full-send/NOTICE.md](full-send/NOTICE.md).

It also ships in the Ditto plugin for Claude, Cursor, Codex and other hosts: [ditto-assistant/ditto-plugins](https://github.com/ditto-assistant/ditto-plugins).

## License

MIT. See [LICENSE](LICENSE).
