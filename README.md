# PAI System Documentation

## Overview
This repository serves as the canonical documentation source for the PAI (Claude Code) ecosystem. It captures the architectural philosophy, system schema, and operational logic governing the PAI framework. This documentation is intended for system architects, developers, and autonomous agents operating within or integrating with the PAI environment.

## Repository Manifest
The documentation is structured to mirror the logical system architecture:

- `src/`: The root directory containing all markdown source files.
  - `Agents/`: Definitions and lifecycle management of PAI agents.
  - `Algorithm/`: Core logic and computational workflows.
  - `Fabric/`: Interconnects and communication layers.
  - `Security/`: Threat models, injection mitigations, and safety protocols.
  - `Tools/`: Interface definitions and tool-use architecture.
  - `LifeOs/`: High-level thesis and schema for the LifeOS framework.

## Automated Deployment
This documentation is compiled using [mdBook](https://github.com/rust-lang/mdBook). 
- **Source:** Markdown files located in `/src`.
- **Pipeline:** Automated via GitHub Actions on every push to `main`.
- **Live Site:** [Insert your GitHub Pages URL here once deployed]

## For Autonomous Agents
If you are an agent tasked with auditing or working within the PAI ecosystem:

1. **Hierarchy:** The system is hierarchical; always start with `ARCHITECTURE_SUMMARY.md` before diving into individual system subsystems.
2. **Context:** Consult the `Security/` directory for containment protocols and threat models prior to modifying any logic within the `Tools/` or `Hooks/` directories.
3. **Traceability:** References to the "Pulse" and "Fabric" systems are foundational; ensure changes respect the dependencies defined in those modules.

## Development & Contribution
To update this documentation:
1. Edit the relevant markdown files in `src/`.
2. Update `src/SUMMARY.md` if adding new pages or rearranging the chapter structure.
3. Commit and push your changes. The CI pipeline will automatically rebuild the site.

## License & Safety
This system contains sensitive architectural patterns. Ensure that all modifications to `Security/` are peer-reviewed or subjected to the defined threat modeling process before merging.