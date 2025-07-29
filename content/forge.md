+++
title = 'Forge'
date = 2024-05-01T11:45:59-04:00
draft = false
+++

# ntroducing **Forge** – A Go-Based Project Generator CLI

Forge started as a passion project while diving into the power of the [Cobra](https://github.com/spf13/cobra) CLI framework in Go. It’s designed to help developers quickly scaffold Go projects—whether that starts blank, as a CLI app, REST API, or something in between.

You can explore Forge on GitHub: **[m‑r‑maxwell/forge](https://github.com/m-r-maxwell/forge)**.

---

## 🛠 Getting Started

I’ll post detailed installation instructions soon—but for now:

1. Clone the repo.
2. Build with standard Go tooling (`go install` or `go build`).
3. Open an issue or send PRs—feedback is welcome!

---

## 📋 Features & Commands

```
Forge is a CLI tool for generating Go projects of various types. Blank, web, or cli.

Usage:
  forge [flags]
  forge [command]

Available Commands:
  blank       Generate a blank Go project with an optional [name]
  cli         Generate a CLI project with an optional [name]
  completion  Generate the autocompletion script for the specified shell
  models      Generate a models folder and file
  rest        Generate a RESTful API project with optional [name]
  service     Generate a service
  python      Generate a Python script with venv
  help        Help about any command

Flags:
  -g, --git       Initialize a git repository
  -h, --help      Print the help menu
  -v, --version   Print the version number of forge

Use "forge [command] --help" for more information about a command.
```



## Why Forge?

- **Modular scaffolding**: Create blank, CLI, REST, or service-based templates quickly.
- **Python-friendly**: One command to spin up a script with its own virtual environment.
- **Built-in git support**: Kick off version control with `--git`.
- **Shell completion support**: Auto-generate completion scripts for bash, zsh, and others.

---

## What’s Next?

- Detailed installation steps (brew, manual, versioned releases).
- Add more templates and customize project layouts.
- Explore support for additional languages or frameworks.
- Accept contributions from the community—fork away!

---

## In Summary

Forge is a slim, flexible CLI tool for Go developers to scaffold projects fast. It’s backed by Cobra, supports multiple templates, Python scripting, and git integration—all in one neat package.

Check it out on GitHub: **[m‑r‑maxwell/forge](https://github.com/m-r-maxwell/forge)** and let me know your thoughts!
