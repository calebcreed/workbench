# CLAUDE.md

This file provides guidance to Claude Code when working with code in this repository.

## Repository Purpose

Linga Workbench is a **meta-repository** that serves as a central hub for Claude AI tooling, agents, commands, and skills used across Linga development repositories. This repository does NOT contain application code - it contains the Claude configuration and automation tools used to work with the actual project repositories.

## Architecture

- **This repository**: Contains Claude-specific files (agents, commands, skills, configurations)
- **Subdirectories**: Each subdirectory contains a separate git repository with actual project code
  - `linga-control-center-android/` - Android mobile application
  - `linga-control-center-iOS/` - iOS mobile application
  - `linga-control-center-api/` - Backend API
  - Additional repos as needed
- **Git isolation**: Subdirectories are added to .gitignore to keep the repositories independent

## Working with Multiple Repositories

When working in this environment:
1. The root directory contains Claude tooling and configuration
2. Each subdirectory is an independent git repository with its own git history
3. Changes to application code should be made within the appropriate subdirectory
4. Claude agents and commands in this repository can orchestrate work across all projects

## Important Notes

- Do NOT commit application code to this repository
- Each subdirectory has its own git configuration and should be treated as a separate project
- This repository is for team-wide Claude tooling only

## Related Linga Repositories

| Repository | Location | Purpose |
|------------|----------|---------|
| linga-control-center-tools | GitHub (phase2interactive) | Local mock environment, Unison Charts |
| golden-images | GitLab (lingaros1) | CI and devcontainer base images |
| linga-sample-angular-app | GitHub (phase2interactive) | Jenkins/GitHub integration sample |
| linga-sample-go-app | GitHub (phase2interactive) | Jenkins/GitHub integration sample |

## Linga Infrastructure

| Service | URL/Value |
|---------|-----------|
| Jenkins | jenkins.lingaros.com |
| SonarQube | sonarqube.lingaros.com |
| GitLab | gitlab.com/lingaros1/ |
| GitHub | github.com/phase2interactive/ |
| AWS Account | 722583422787 |
| ECR | 722583422787.dkr.ecr.us-west-2.amazonaws.com |
| Jira | lingapos.atlassian.net (P2 project) |
