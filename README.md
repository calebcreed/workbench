# Linga Workbench

A meta-repository for Claude AI tooling, automation, and shared developer resources used across Linga development projects.

## Purpose

This repository serves as a central hub for:
- Claude AI agents, commands, and skills
- Shared automation and tooling configurations
- Cross-repository orchestration tools
- Team-wide development standards and scripts

## Repository Structure

```
workbench/
├── CLAUDE.md               # Claude-specific guidance and configuration
├── README.md               # This file
├── .gitignore              # Excludes project subdirectories
├── scripts/                # Shell and Python helpers
├── configs/                # Shared configuration files
├── templates/              # Project templates and boilerplate
│
│ # Project subdirectories (cloned separately, not tracked here)
├── linga-control-center-android/
├── linga-control-center-iOS/
├── linga-control-center-api/
└── ...
```

## How It Works

1. **This Repository**: Contains Claude-related configuration, tooling, and scripts
2. **Project Subdirectories**: Each subdirectory hosts a separate git repository with actual application code
3. **Git Isolation**: Project directories are listed in `.gitignore` to maintain repository independence

## Getting Started

1. Clone this repository:
   ```bash
   git clone git@github.com:calebcreed/workbench.git
   cd workbench
   ```

2. Clone individual project repositories into their respective directories:
   ```bash
   git clone git@github.com:phase2interactive/linga-control-center-android.git
   git clone git@github.com:phase2interactive/linga-control-center-iOS.git
   git clone git@github.com:phase2interactive/linga-control-center-api.git
   ```

3. Each project repository maintains its own:
   - Git history and branches
   - Build and test commands
   - Dependencies and configurations

## Related Repositories

| Repository | Description |
|------------|-------------|
| [linga-control-center-tools](https://github.com/phase2interactive/linga-control-center-tools) | Local mock environment and Unison Charts library |
| [golden-images](https://gitlab.com/lingaros1/golden-images) | CI and devcontainer base images (Chainguard) |
| [linga-sample-angular-app](https://github.com/phase2interactive/linga-sample-angular-app) | Sample app for Jenkins/GitHub integrations |
| [linga-sample-go-app](https://github.com/phase2interactive/linga-sample-go-app) | Sample Go app for Jenkins/GitHub integrations |

## Scripts

Shell utilities in `scripts/` that support development workflows.

*(Add scripts as needed)*

## Contributing

When adding something new:

1. Put it in the smallest sensible place (`scripts/`, `configs/`, `templates/`, etc.)
2. Add a short README or comment header explaining what it does
3. Include setup/run/test instructions where applicable
4. Prefer reusable, team-friendly defaults over personal one-off configuration

### Important Notes

- **DO NOT** commit application code to this repository
- Each subdirectory is an independent git repository
- This repository tracks only Claude tooling and configuration files
- Project-specific code changes should be made within the appropriate subdirectory

## Working with Claude

When using Claude AI with this setup:
- Claude can access and work across all project repositories
- The CLAUDE.md file provides context about the repository structure
- Claude agents and commands defined here can orchestrate work across projects
