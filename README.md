# scala-init.g8

A Giter8 template for creating simple Scala 3 projects using scala-cli.

## Usage

Create a new project with:

```bash
scala-cli new suliatis/scala-init.g8
```

Or using g8 directly:

```bash
g8 suliatis/scala-init.g8
```

## What it creates

- Minimal Scala 3 project structure
- scala-cli configuration with MUnit testing
- Makefile for common tasks
- Basic .gitignore
- CLAUDE.md for Claude Code integration

## Project Structure

The template creates:

```
your-project/
├── project.scala      # Scala CLI directives
├── src/
│   ├── main.scala     # Main application entry point
│   └── main.test.scala # Basic MUnit test
├── Makefile          # Common development tasks
├── CLAUDE.md         # Claude Code instructions
├── .gitignore        # Standard Scala gitignore
└── README.md         # Project documentation
```

## Template Parameters

- `name`: Project name (used for directory and in code)
- `description`: Project description
- `scala_version`: Scala version (default: 3.3.1)
- `munit_version`: MUnit version (default: 1.0.0)

## Based on scalm project patterns

This template follows the patterns established in the scalm formatter project:
- Top-level functions over objects
- Functional error handling
- Simple, discoverable structure
- Claude Code integration