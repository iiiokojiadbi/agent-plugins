# claude-plugins

This repository lists plugins for Claude Code and hosts the Codex catalog for Shift. Both catalogs fetch Shift from the npm package `@iiiokojiadbi/shift`.

```
claude plugin marketplace add iiiokojiadbi/claude-plugins
claude plugin install <plugin>@iiiokojiadbi
```

Install Shift in Codex:

```sh
codex plugin marketplace add iiiokojiadbi/claude-plugins
codex plugin add shift@shift
```

| Plugin | What it does |
|---|---|
| [shift](https://github.com/iiiokojiadbi/shift) | The agent shifts itself at a stage boundary: keeps strict work records, writes itself a letter, steers the compaction and continues where it stopped |
| [herdr-orchestrator](https://github.com/iiiokojiadbi/herdr-setup) | Native tools for the lead agent to start, task, wait on, read and stop herdr workers |
| [herdr-worker](https://github.com/iiiokojiadbi/herdr-setup) | Reports results and blockers from a herdr worker to its parent agent |
