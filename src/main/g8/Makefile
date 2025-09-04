.PHONY: help clean repl ide test run

help: ## Show available targets
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' Makefile | sort | awk 'BEGIN {FS = ":.*?## "}; {printf "\033[36m%-15s\033[0m %s\n", $$1, $$2}'

clean: ## Clean build artifacts
	rm -rf .bsp .metals target .scala-build

repl: ## Start REPL
	scala-cli repl .

ide: ## Generate IDE files
	scala-cli setup-ide .

test: ## Run tests  
	scala-cli test .

run: ## Run application
	scala-cli run .