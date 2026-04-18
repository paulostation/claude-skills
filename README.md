# Claude Skills

Personal Claude Code skills for workflow automation.

## Installation

### Manual

```bash
# Clone repo
git clone git@github.com:pauloromeira/claude-skills.git ~/.local/share/claude-skills-repo

# Symlink skills
ln -s ~/.local/share/claude-skills-repo/documenting ~/.claude/skills/documenting
ln -s ~/.local/share/claude-skills-repo/tmux-helper ~/.claude/skills/tmux-helper
```

### Ansible

See the Ansible role in your ansible-playbooks repo for declarative deployment.

## Skills

| Skill | Description |
|-------|-------------|
| `documenting` | Create documentation in tech-docs Obsidian vault |
| `tmux-helper` | Run commands through tmux for transparency and interactive prompt handling |

## Structure

```
claude-skills/
├── skill-name/
│   └── SKILL.md
└── README.md
```

Each skill is a directory containing at minimum a `SKILL.md` file with YAML frontmatter.
