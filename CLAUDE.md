# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Environment

This is a Sprite VM environment - a containerized development environment with managed services, checkpoints, and network policy. See `/.sprite/docs/agent-context.md` for complete documentation.

**Key Platform Characteristics:**
- Ubuntu-based container running as `sprite` user with passwordless sudo
- No systemd/rc available - use Sprite services for long-running processes
- File system uses copy-on-write overlay (base image + writable layer)
- Network egress is DNS-filtered based on policy at `/.sprite/policy/network.json`

## Managing Services

Use the `sprite-env` CLI to manage long-running processes:

```bash
# Start a service (e.g., web server)
sprite-env services add web --command "npm start" --http_port 8080

# List all services
sprite-env services list

# View service logs
cat /.sprite/logs/services/<service-name>/current.log

# Stop a service
sprite-env services remove <service-name>
```

**HTTP Services:**
- One service can be configured with `http_port` to receive proxied HTTP requests
- Default proxy routes to port 8080
- Services auto-start on incoming HTTP requests
- URLs may be public - never expose secrets, environment variables, or sensitive data

## Checkpoints

Checkpoints capture point-in-time snapshots of the writable overlay:

```bash
# Create checkpoint (very fast, copy-on-write)
sprite-env checkpoint create "Descriptive message about what was accomplished"

# List checkpoints
sprite-env checkpoint list

# View checkpoint files
ls -la /.sprite/checkpoints/

# Restore (DESTRUCTIVE - drops entire session)
sprite-env checkpoint restore <checkpoint-id>
```

**When to checkpoint:**
- After successfully implementing a feature
- Before major refactoring or risky changes
- When user confirms something is working
- After installing dependencies or setting up development environment

## Language Runtimes

Pre-installed language runtimes with version managers (see `/.sprite/llm-dev.txt`):

**Node.js (nvm):**
```bash
nvm install <version>
nvm use <version>
nvm alias default <version>
# Default: 22.20.0
```

**Python (pyenv):**
```bash
pyenv install <version>
pyenv global <version>
pyenv local <version>
# Default: 3.13.7
```

**Ruby (rbenv):**
```bash
rbenv install <version>
rbenv global <version>
rbenv local <version>
# Default: 3.4.6
```

**Go:**
```bash
go-version install <version>
go-version use <version>
go-version current
# Default: 1.25.1
```

**Rust (rustup):**
```bash
rustup toolchain install <version|stable|nightly>
rustup default <version>
rustup override set <version>
# Default: 1.90.0
```

**Also available:** Java (SDKMAN), Elixir, Erlang, Bun, Deno

## Network Policy

Network egress is controlled by DNS-based filtering:

```bash
# View current policy
cat /.sprite/policy/network.json

# Test DNS resolution
dig example.com  # Returns REFUSED if blocked
```

**Policy cannot be modified from within the container** - it must be updated externally via Sprite API. Default policies typically include common development domains (GitHub, npm, PyPI, etc.) via `{"include": "defaults"}`.

## Security Considerations

**CRITICAL - HTTP Services May Be Public:**
- Sprite URLs can be configured for public internet access
- Never create endpoints that expose environment variables, API keys, secrets, or credentials
- Never serve file contents without explicit user request and proper access controls
- Avoid debug/admin/status endpoints that dump system internals
- Implement authentication in your application if endpoints need protection

## Platform CLI

```bash
# Full documentation
sprite-env --help

# Common commands
sprite-env services --help
sprite-env checkpoint --help
```

## Sprite Skill

When working with services, checkpoints, or system configuration, consider using the `sprite` skill which has specialized knowledge of the Sprite platform.
