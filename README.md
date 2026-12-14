# 🍽️  Recipes

A collection of recipes written in [Cooklang](https://cooklang.org/docs/), a plain-text markup language for recipes. Each recipe is a `.cook` file that marks up ingredients, cookware and timers inline, so it stays easy to read and can still be parsed by tools.

## 🛠️  Installing the CLI

Recipes can be viewed and managed with [CookCLI](https://cooklang.org/cli/):

```sh
brew install cooklang/tap/cookcli
```

## 📖 Basic commands

```sh
# Show a recipe with its ingredients and steps
cook recipe "Pancakes.cook"

# Scale a recipe (e.g. double it)
cook recipe "Pancakes.cook:2"

# Build a combined shopping list from one or more recipes
cook shopping-list "Pancakes.cook" "Lasagna.cook"

# Search recipes for a term
cook search chocolate

# Import a recipe from a website
cook import https://example.com/some-recipe

# Browse all recipes in a local web UI
cook server --open

# Check recipes for errors
cook doctor validate
```

Run `cook help` or `cook <command> --help` for all options.
