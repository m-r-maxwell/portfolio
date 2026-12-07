+++
title = 'Seed'
date = 2025-07-28T21:30:47-04:00
draft = false
+++

Seed is a Python CLI for creating reproducible synthetic data for development and tests. I built it to replace hand-written fixtures with reusable configurations. It's a working prototype.

## What it does

- Generate realistic people, product, and order records.
- Define datasets in YAML and validate a configuration before running it.
- Generate related tables with consistent references, such as customers and their orders.

## Examples

```sh
seed generate people --count 10 --seed 42
seed generate --config examples/ecommerce.yaml --seed 42 --format csv --output ./fixtures
```

Run the second example from the repository root. It generates related customer, product, and order CSV files. The same seed makes a run reproducible.

See the [Seed repository](https://github.com/m-r-maxwell/seed) for setup and example configurations.
