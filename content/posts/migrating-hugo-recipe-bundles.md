+++
title = "Migrating Hugo recipes without breaking published URLs"
date = 2026-12-07T13:50:00-05:00
draft = false
description = "How I introduced a Hugo bundle convention, added a CI check for changed recipes, and verified that old links still work."
tags = ["Hugo", "Python", "CI"]
+++

I have a [Hugo site for meal-prep recipes](https://m-r-maxwell.github.io/recipes/). It started with loose Markdown files. That worked fine until I wanted a consistent place to put a recipe's photos. A Hugo page bundle lets the Markdown and images live together. The catch: those recipes already have published URLs, and I didn't want to break a link just to move a file.

## Pick a convention and check it

The new layout is simple: `content/recipes/<slug>/index.md`, with a lowercase, hyphen-separated slug. For example, the black bean and corn quesadilla went from:

```text
content/recipes/black-bean-and-corn-quesadilla.md
```

to:

```text
content/recipes/black-bean-and-corn-quesadilla/index.md
```

Same Markdown, same front matter. The directory gives me somewhere to put a photo later without inventing a separate naming scheme for assets.

I added a small [read-only Python preflight check](https://github.com/m-r-maxwell/recipes/blob/main/recipe_preflight.py). One mode checks changed recipes against a Git baseline; the other audits the whole recipe directory. The [CI change](https://github.com/m-r-maxwell/recipes/pull/3) runs the changed-only check before building pull requests and pushes to the main branch. Locally, `task preflight` runs the scoped check and `task preflight:all` shows what still needs migrating.

That distinction mattered. If the whole archive had been a gate on day one, unrelated changes would have failed until every old recipe moved. Instead, the rule applies to what changes now, and the full audit keeps the remaining work visible.

## Check what Hugo actually publishes

A clean preflight tells me the files follow the convention. It doesn't tell me Hugo kept the old URLs. For that I build both versions into separate temporary directories, check that each page exists at its original output path, and compare the canonical URL and rendered HTML. I also check that any existing recipe images still resolve.

For the first two recipes, the generated pages matched byte for byte. That's a stronger check than seeing a successful build: Hugo could build both versions without complaint and still serve a recipe somewhere different. A plain Git rename makes the source diff easy to review; the two builds verify what a reader gets.

I'm migrating in small batches on one branch. The full audit should lose one finding per converted recipe, and it shouldn't gain any new ones. Ambiguous slugs stay out of a batch until I can verify their existing routes. There's no reason to hide a URL change inside a file move.

The part I'd reuse on another site: enforce the new rule on changed files, measure the old work separately, and test the published artifact. I wanted a better place to put recipe photos, not new URLs for recipes people already use.
