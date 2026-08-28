# Project Organization Specification

## Purpose

Define a language-independent repository layout that separates application development from Infrastructure as Code while preserving platform-required paths.

## Requirements

### Requirement: Canonical project layout
The repository-organization skill SHALL establish `01-application/` and `02-infrastructure/` as the required top-level directories for a project it organizes.

#### Scenario: Organizing a new repository
- **WHEN** the skill organizes a new project repository
- **THEN** it defines `01-application/` for application work and `02-infrastructure/` for Infrastructure as Code

### Requirement: Application development artifacts
The skill SHALL classify application source code, tests, application `Dockerfile` files, Docker Compose files used for local development, and application-local configuration under `01-application/`.

#### Scenario: Classifying local container tooling
- **WHEN** a repository uses Docker Compose to provide dependencies for local application development
- **THEN** the skill places or retains the Compose configuration under `01-application/`

### Requirement: Infrastructure as Code boundary
The skill SHALL restrict `02-infrastructure/` to Infrastructure as Code and its supporting configuration, including tools such as Terraform, Kubernetes manifests, and Ansible.

#### Scenario: Separating deployment infrastructure from local tooling
- **WHEN** a repository contains both Kubernetes manifests and a Docker Compose file for local development
- **THEN** the skill classifies the manifests under `02-infrastructure/` and the Compose file under `01-application/`

### Requirement: Platform-required and repository-root files
The skill SHALL preserve `.github/workflows/` as the location for GitHub CI/CD workflows and SHALL allow repository metadata such as `README.md`, `.gitignore`, and license files at the repository root.

#### Scenario: Handling GitHub Actions workflow
- **WHEN** a project uses GitHub Actions for CI/CD
- **THEN** the skill keeps its workflows in `.github/workflows/` rather than under `02-infrastructure/`

### Requirement: Existing repository assessment
Before recommending or performing a structural migration of an existing repository, the skill SHALL inspect the current layout and obtain explicit user confirmation for the proposed moves.

#### Scenario: Reorganizing an existing repository
- **WHEN** a user asks the skill to apply the layout to a repository that already contains files
- **THEN** the skill presents the proposed classification and waits for confirmation before moving files
