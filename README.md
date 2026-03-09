# fuckyeah

Tiny Claude Code plugin and Codex skill that prints FUCK YEAH as ASCII art.

The ASCII art in this repo was generated with TAAG (Text to ASCII Art Generator) by patorjk.com: https://patorjk.com/software/taag/

```text
 /$$$$$$$$ /$$   /$$  /$$$$$$  /$$   /$$
| $$_____/| $$  | $$ /$$__  $$| $$  /$$/
| $$      | $$  | $$| $$  \__/| $$ /$$/
| $$$$$   | $$  | $$| $$      | $$$$$/
| $$__/   | $$  | $$| $$      | $$  $$
| $$      | $$  | $$| $$    $$| $$\  $$
| $$      |  $$$$$$/|  $$$$$$/| $$ \  $$
|__/       \______/  \______/ |__/  \__/

 /$$     /$$ /$$$$$$$$  /$$$$$$  /$$   /$$
|  $$   /$$/| $$_____/ /$$__  $$| $$  | $$
 \  $$ /$$/ | $$      | $$  \ $$| $$  | $$
  \  $$$$/  | $$$$$   | $$$$$$$$| $$$$$$$$
   \  $$/   | $$__/   | $$__  $$| $$__  $$
    | $$    | $$      | $$  | $$| $$  | $$
    | $$    | $$$$$$$$| $$  | $$| $$  | $$
    |__/    |________/|__/  |__/|__/  |__/
```

## What's In This Repo

- `claude-plugin/`: a minimal Claude Code plugin
- `codex-skill/`: a minimal Codex skill folder

## Install For Claude Code

Use the `claude-plugin/` directory as the plugin root.

Example:

```bash
git clone https://github.com/nrtvai/fuckyeah.git
cd fuckyeah
cc --plugin-dir ./claude-plugin
```

If you prefer copying files manually, copy the contents of `claude-plugin/` into your Claude plugin development location and load it from there.

### Claude Example Prompts

- `fuck yeah`
- `show fuck yeah ascii art`
- `print fuck yeah`
- `hell yeah`

## Install For Codex

Copy `codex-skill/fuck-yeah-ascii/` into your local Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R codex-skill/fuck-yeah-ascii ~/.codex/skills/
```

### Codex Example Prompts

- `$fuck-yeah-ascii`
- `show me fuck yeah`
- `print FUCK YEAH in ascii art`

## Repo Layout

```text
fuckyeah/
├── claude-plugin/
│   ├── .claude-plugin/
│   │   └── plugin.json
│   └── skills/
│       └── fuck-yeah/
│           └── SKILL.md
├── codex-skill/
│   └── fuck-yeah-ascii/
│       └── SKILL.md
├── LICENSE
└── README.md
```

## License

MIT
