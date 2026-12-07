+++
title = 'Forge'
date = 2024-05-01T11:45:59-04:00
draft = false
+++

Forge is a command-line tool for getting a new project off the ground. I built it in Go with Cobra to explore CLI design and stop copying the same scaffolding between projects.

## What it generates

- Blank Go projects, Cobra CLIs, REST APIs, and services
- Python scripts, Tkinter apps, and class files
- Common project files, including a README, Taskfile, and Go test boilerplate

## Examples

```sh
forge cli my-tool -g
forge python-gui my-app
forge task
```

The first command scaffolds a Go CLI and initializes a Git repository. The second creates a starter Python GUI, and the third generates a Taskfile in the current directory.

See the [Forge repository and command reference](https://github.com/m-r-maxwell/forge) for the full list.
