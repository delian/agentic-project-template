# Development Standards

This document defines the coding standards, workflows, and environment configurations for this project.

## Generic Rules Everyone should follow

- **Code Quality**: Write clean, readable, and maintainable code that follows the project's coding standards.
- **Testing**: Ensure all new features are covered by unit tests with high coverage (>80%).
- **Documentation**: Update documentation when adding new features, APIs, or architectural changes.
- **Security**: Follow security best practices to prevent vulnerabilities in code and configurations.
- **Collaboration**: Review pull requests thoroughly and provide constructive feedback to peers.
- **Consistency**: Use consistent coding styles, naming conventions, and formatting across the codebase.
- **Environment**: Keep development environments consistent with shared configuration files and dependencies.
- **Devcontainers**: Use devcontainers for consistent development environments across all team members and the ability to reproduce the development environment everywhere including Windows, Linux, MacOS, local, remote machines.
- **Containerization**: The produced code should be able to be containerized - please very carefully follow Docker best practices. Containers provide portability of the application - the ability to run them on cloud, on prem, and local machines, security isolation, reproducibility, running on docker, running on Kubernetes - any project that cannot be containerized will be rejected unless there is a special exception which has to be carefully documented - example embedded firmwares. Everything else must be containerized.



## Agentic Workflow

This project supports agentic development using CLAUDE, OpenCode, and Kilo agents. The following guidelines apply:

- **Agent Selection**: Prefer CLAUDE for complex reasoning tasks, OpenCode for code generation, and Kilo for specialized domain knowledge.
- **Collaboration**: Agents should collaborate with human developers when encountering ambiguous requirements or edge cases.
- **Prompt Engineering**: Use clear, concise prompts to guide agent behavior. Avoid overly verbose instructions that may cause confusion.
- **Iteration**: Agents should iterate on solutions by reviewing their own output and seeking clarification when necessary.

## Editor Configuration

This project supports VSCode-based coding editors including VSCode, Cursor, Antigravity, and Kiro. The following guidelines apply:

- **Editor Selection**: Use VSCode as the primary editor with Cursor for AI-assisted coding, Antigravity for AI-powered navigation, and Kiro for AI-driven development workflows.
- **Settings**: Ensure consistent editor settings across all tools, including font size, theme, and keybindings.
- **Extensions**: Install recommended extensions for language support, linting, and AI integration.
- **Workspace**: Maintain a shared workspace configuration to ensure consistency across different development environments.


## MCP Configuration
- **Protocol**: Use the MCP (Multi-Agent Communication Protocol) for standardized agent interactions.
- **Message Format**: Follow JSON-based message structures with defined schemas for all agent communications.
- **Security**: Encrypt sensitive data in transit and at rest when using MCP for agent coordination.

## Coding Standards

This project follows strict coding standards to ensure consistency, readability, and maintainability across all codebases.

- **Language**: Use modern language features appropriate for the target platform (e.g., ES2020+ for JavaScript/TypeScript).
- **Linting**: Enforce ESLint/Prettier configurations for all source files.
- **Testing**: Write unit tests for all new functionality and maintain high coverage (>80%).
- **Documentation**: Document public APIs, complex logic, and architectural decisions in code comments and README files.
- **Version Control**: Use semantic versioning for releases and follow GitFlow branching strategy.

## Agentic sub-agents configuration

- **Purpose**: Sub-agents specialize in specific tasks (e.g., testing, documentation, deployment) to handle complex workflows.
- **Creation**: Define sub-agent configurations in the MCP agent configuration files with clear role definitions.
- **Coordination**: Agents delegate specialized tasks to sub-agents while maintaining oversight of the overall workflow.
- **Isolation**: Sub-agents operate in isolated environments to prevent side effects on the main agent's state.

## Agentic skills configuration

This section defines the skill sets and capabilities that agents can acquire and utilize within the agentic workflow.

- **Skill Definition**: Define reusable skill modules with clear input/output specifications and error handling behavior.
- **Skill Registry**: Maintain a centralized registry of available skills accessible by all agents for dynamic invocation.
- **Skill Composition**: Allow agents to compose complex behaviors by chaining multiple skills together in a defined sequence.
- **Skill Isolation**: Execute skills in sandboxed environments to prevent side effects and ensure security.
- **Skill Versioning**: Track skill versions independently from agent versions to allow backward compatibility and incremental upgrades.

## Environment Configuration

This section defines the environment setup, dependencies, and runtime configurations required for consistent agentic workflow execution.

- **Dependency Management**: Use lock files (e.g., package-lock.json, Pipfile.lock) to ensure deterministic builds across all environments.
- **Environment Variables**: Store configuration values in .env files with proper validation and default fallbacks.
- **Containerization**: Use Docker containers for consistent development, testing, and production environments.
- **Resource Limits**: Set CPU, memory, and timeout constraints for agent executions to prevent resource exhaustion.
- **Monitoring**: Implement logging and telemetry to track agent performance, errors, and resource utilization.

## Devcontainers

- **Consistency**: Use devcontainers to ensure all team members work in identical development environments regardless of host OS.
- **Portability**: Ensure the development environment can be reproduced on any platform (Windows, Linux, MacOS) and in CI/CD pipelines.
- **Isolation**: Each project must have its own dedicated devcontainer configuration to prevent dependency conflicts between projects.
- **Configuration**: Define container specifications in `.devcontainer/dev` or similar configuration files with explicit versions for all dependencies.
- **Security**: Follow Docker security best practices, including minimizing container privileges and using trusted base images.
- **Reproducibility**: Ensure that the devcontainer can be rebuilt from scratch at any time without manual intervention. Please periodically check that the devcontainer builds successfully without manual intervention and the development environment remains stable and has no missing dependencies. All dependency installation shall be maintained up to date within the dev container either with the respective tools (uv for python, npm for js, gem for ruby, maven for java, conan for c++, cargo for rust, etc.) or within ghr devcontainer.json config itself. Rebuild of the container should be enough for the development environment to remain stable and functional.
- We also use devcontainers to isolate different services and environments during development, having the ability to add or remove without polluting the host computer development environment for any application. We also use devcontainers to be able to use in parallel without global lock on GPUs.
- **Extensions** - all vscode extensions (for vscode compatible IDEs, like cursor, etc) shall be defined in the devcontainer configuration to ensure consistency across all development environments. IDE settings shall be also kept in the devcontainer or in the project repo itself, to make sure the IDE experience is reproducible.

## Envrc
Please keep all credentials in env variables and envrc in order to prevent them from being stored in the codebase for security reasons. You can use tools like `direnv` or vscode environment extensions to autoload credentials from the ENV variables.