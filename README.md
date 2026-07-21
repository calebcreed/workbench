# Workbench

Shared tooling repository for the Linga development team.

## Purpose

This repository provides consistent access to development tools, scripts, and configurations that the team uses across projects. Instead of each developer maintaining their own ad-hoc setup, this workbench serves as the single source of truth for team tooling.

## Contents

| Directory | Description |
|-----------|-------------|
| `scripts/` | Utility scripts for common tasks |
| `configs/` | Shared configuration files |
| `templates/` | Project templates and boilerplate |

## Getting Started

```bash
git clone <repo-url>
cd workbench

# Add to your PATH (optional)
export PATH="$PATH:$(pwd)/scripts"
```

## Contributing

We welcome contributions from all team members. To add a new tool:

1. **Create a feature branch**
   ```bash
   git checkout -b add-<tool-name>
   ```

2. **Add your tool** to the appropriate directory:
   - Scripts go in `scripts/`
   - Config files go in `configs/`
   - Templates go in `templates/`

3. **Document your addition**
   - Add a comment header explaining what the tool does
   - Update this README if adding a new category
   - Include usage examples

4. **Open a pull request**
   - Describe what the tool does and why it's useful
   - Tag relevant reviewers

### Guidelines

- Keep scripts portable (POSIX-compatible when possible)
- Include error handling and helpful usage messages
- Test on both macOS and Linux when applicable
- Avoid hardcoded paths; use environment variables

## Related Resources

- [Golden Images](../golden-images) - CI and devcontainer base images
- Control Center App Canvas (see PNC Slack channel)
