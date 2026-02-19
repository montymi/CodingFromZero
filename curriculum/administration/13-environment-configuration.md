# Module 13: Environment Configuration

| | |
|---|---|
| **Audience** | Technical Leaders |
| **Prerequisites** | Module 12 |
| **Duration** | 45 min |

## Learning Objectives
By the end of this module, you will be able to:
1. Configure build instructions for a project
2. Securely add environment variables and secrets
3. Choose the appropriate validation level for your project
4. Configure submodule access for multi-repo projects

## Key Concepts

### What Environment Configuration Does
Environment configuration tells Blitzy how to build, test, and validate generated code. A properly configured environment improves code generation quality because Blitzy can verify that the code it produces actually compiles, passes tests, and runs correctly in your project's context.

### Build Instructions
Build instructions are the commands Blitzy runs to compile and build your project. These might include:
- Package installation commands (e.g., `npm install`, `pip install -r requirements.txt`)
- Compilation steps (e.g., `npm run build`, `go build ./...`)
- Any project-specific setup commands

Configure these in your project settings so Blitzy can validate generated code against your actual build pipeline.

### Environment Variables and Secrets
Projects often depend on external configuration such as API keys, database URLs, and service credentials. Blitzy allows you to securely provide these values:
- **Environment variables** — non-sensitive configuration values
- **Secrets** — sensitive values (API keys, tokens, passwords) that are encrypted at rest and masked in logs

These values are injected into the build and validation environment so Blitzy can run your code against real (or staging) services.

### Validation Levels
Blitzy supports a spectrum of validation rigor:
- **Basic runtime testing** — verifies that the generated code compiles and passes syntax checks
- **Full end-to-end validation** — runs your test suite with access to databases, APIs, and external services

Higher validation levels produce higher-quality code but require more environment configuration. Start with basic validation and progressively add environment access as your confidence grows.

### The Relationship Between Environment Config and Code Generation Quality
The more context Blitzy has about your environment, the better the generated code. When Blitzy can actually run and test the code it produces, it catches errors during generation rather than leaving them for you to find later.

### Submodule Support
For multi-repo projects that use Git submodules, Blitzy can be configured to pull and build submodule dependencies. This ensures that generated code is validated in the context of the full project, not just the primary repository.

### Best Practices
- **Start with basic validation** and progressively add environment access
- **Use secrets** for any sensitive values rather than hardcoding them
- **Keep build instructions up to date** as your project's build process evolves
- **Test your environment configuration** by running a generation and reviewing the validation output

## Hands-on Exercise
1. Open a project in Blitzy and navigate to the environment configuration settings
2. Add **build instructions** for your project (e.g., install dependencies, run the build)
3. Set up at least one **environment variable** (e.g., a non-sensitive config value)
4. Run a code generation and observe the **validation output** to confirm the environment is working
5. Review the validation results and note any build or test failures

## Checkpoint
1. What is the purpose of environment configuration in Blitzy?
2. What is the difference between environment variables and secrets?
3. Why would you choose full end-to-end validation over basic runtime testing?
4. How does submodule support benefit multi-repo projects?
5. What is the recommended approach for progressively configuring an environment?

## Further Reading
- [Environments](~/Lab/Work/Blitzy/archie-docs/administration/environments.mdx)
- [Submodules](~/Lab/Work/Blitzy/archie-docs/administration/submodules.mdx)
