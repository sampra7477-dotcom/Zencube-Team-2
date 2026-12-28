# ZenCube Team 2 — Predictive Maintenance Node

An ESP32-based predictive maintenance system for rotating equipment. The node is designed to collect vibration, temperature, and current measurements, then make the data available through a cloud dashboard for live monitoring, threshold alerts, and trend analysis.

## Project objectives

- Acquire equipment-condition data from vibration, temperature, and current sensors.
- Send readings from an ESP32 node to a cloud service.
- Display live measurements and historical trends on a dashboard.
- Identify readings that cross configured thresholds and raise alerts.
- Keep the system modular, testable, and documented.

## Repository structure

```text
frontend/       Dashboard application
backend/        Data ingestion, processing, and API
docs/           Architecture, API, setup, and project documentation
.github/        Pull request template and CI workflow
CONTRIBUTING.md Contribution and coding guidelines
```

## Getting started

The implementation is being developed. See the README in each component folder and the documents in [docs](docs/) for setup and design details. Add exact hardware pin mappings, sensor models, cloud provider details, and deployment instructions once they are finalized by the team.

## Team workflow

1. Clone the repository.
2. Create a feature branch from `main`.
3. Make a focused change and test it.
4. Push the branch and open a pull request into `main`.
5. Request a teammate review and wait for required CI checks.
6. Merge only after approval and all required checks pass.

See [CONTRIBUTING.md](CONTRIBUTING.md) for coding and pull-request standards.

## Project status

Initial repository scaffold. Hardware selection, firmware, backend, frontend, and deployment details should be documented as the team confirms them.
