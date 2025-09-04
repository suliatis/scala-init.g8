# $name$

$description$

## Getting Started

### Prerequisites
- Java 8 or higher
- [Scala CLI](https://scala-cli.virtuslab.org/install/)

### Running the Application

```bash
# Run the application
scala-cli run .

# Run tests
scala-cli test .

# Start REPL with project loaded
scala-cli repl .

# Format code (if scalafmt is configured)
scala-cli fmt .
```

### Using Make

This project includes a Makefile for common tasks:

```bash
make help    # Show all available commands
make run     # Run the application  
make test    # Run tests
make repl    # Start REPL
make clean   # Clean build artifacts
```

## Project Structure

```
$name$/
├── project.scala      # Scala CLI configuration
├── src/
│   ├── main.scala     # Main application
│   └── main.test.scala # Tests
├── Makefile          # Common build tasks
└── README.md         # This file
```

## Adding Dependencies

Edit `project.scala` to add dependencies:

```scala
//> using dep "com.lihaoyi::os-lib:0.9.1"
```