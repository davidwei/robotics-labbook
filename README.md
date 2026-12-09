# Robotics Lab Book

The public home for robotics project results and previously published lab records. The reusable skills, templates, and installer now live in [MoissanClub/labbook-toolkit](https://github.com/MoissanClub/labbook-toolkit). New private experiment records belong in a separately configured private notebook.

## Why this exists

Physical robot access is the bottleneck. Development and analysis can happen away from the robot, while lab time is dominated by validation, sim-to-real differences, and rapid troubleshooting. During those sessions Codex and Claude may iterate faster than a human can carefully review every change.

The lab book therefore optimizes for **learning per hour of physical robot access** and for careful reconstruction and analysis afterward.

## Research workflow

1. **Ideation / development / simulation (out of lab)** — develop hypotheses, code, simulations, and test plans.
2. **Physical validation (in lab)** — validate on hardware, troubleshoot sim-to-real differences, and capture evidence with minimal interruption.
3. **Post-lab analysis (out of lab)** — carefully review agent/code changes and results; distinguish observations, hypotheses, and conclusions.
4. **Share** — turn reviewed work into videos, short posts, demos, and monthly newsletters.
5. **Publish** — rigorously prepare open-source changes, technical articles, and reproducible results.

See [docs/design.md](docs/design.md) for the original labbook design and the [Labbook Toolkit overview](https://github.com/MoissanClub/labbook-toolkit#readme) for the current storage design, implemented features, and planned measurement-improvement process.

## Research indexes and operating synthesis

- [Session-to-idea/project audit](docs/session-reference-audit.md): every checked-in session and evidence boundaries.
- [Draft session-derived lab protocol](docs/lab-protocol.md): staged preparation, execution, stop verification and closeout.
- Projects: [Unitree G1](projects/unitree-g1/README.md), [PICO evaluation](projects/pico-4-loan/README.md), [SO-101](projects/so101/README.md).

## Source-of-truth principle

This repository is the **research index and knowledge layer**, not a copy of every artifact.

- Source code and diffs remain in their Git/GitHub repositories.
- Agent transcripts remain in their native/archive locations.
- Large videos, ROS bags, telemetry, and simulation artifacts live outside normal Git.
- The lab book records experiments, observations, analyses, findings, decisions, and stable references to the evidence.

The central relationship is:

    Project -> Experiment -> Session -> Run -> Evidence
                                          |
                                          v
                             Analysis -> Finding/Decision
                                          |
                                          v
                                Share / Publish

## Agent skill

Install the current Codex or Claude Code skill from the [Labbook Toolkit](https://github.com/MoissanClub/labbook-toolkit#install). The skill files here document the earlier repository layout.

## Privacy and licensing

This repository contains public project material. Individual publications and linked code or datasets may carry their own licenses. The separate Labbook Toolkit is MIT-licensed.
