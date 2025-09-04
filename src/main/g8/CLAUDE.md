# $name$

$description$

## Build Commands
```bash
make help     # Show available targets
make clean    # Clean build files
make test     # Run tests
make run      # Run application

# Direct scala-cli commands
scala-cli compile .                    # Compile project
scala-cli test .                       # Run all tests
scala-cli test . --test-only '<fqn>'   # Run single test class
scala-cli test . --test-only '<fqn>' -- '<case>'  # Run single test case
scala-cli run . -- <args>             # Run application with args
```

## Development
- Scala $scala_version$ project using scala-cli
- Test framework: MUnit

## Main Coding Guidelines

- **Embrace top-level definitions** instead of object wrappers
- **Use qualified names** for TLD methods (e.g., `cli.exit` not `exit`)
- **Organize files consistently**: public methods → private methods → data structures
