# RotatingAssetHealthMesh

**Status: candidate; product readiness and implementation are deferred.**

RotatingAssetHealthMesh is a proposed hardware-plus-software condition-monitoring product for rotating industrial equipment. Its concept combines vibration, magnetic-field, temperature, and motor-current sensing, with a possible progression toward fault-pattern detection, failure prediction, maintenance decision support, and later remaining-useful-life (RUL) and root-cause analysis.

This repository currently provides a prepared engineering foundation and product documentation only. It does **not** ingest industrial telemetry, diagnose equipment faults, predict failures, calculate RUL, or recommend maintenance actions. No sensor hardware, calibrated installation, operator pilot, labeled fault history, or validated performance baseline is connected.

## Product boundary and readiness

The product remains deferred until the following are evidenced:

- A named accountable owner and first asset operator/design partner, with selected asset type, model, and operating regime.
- Sensor specifications, placement, calibration, environmental ratings, sampling, edge/gateway architecture, and industrial protocol requirements.
- Clear responsibility for hardware manufacturing, installation, maintenance, replacement, cybersecurity, and functional safety.
- Lawful rights to telemetry and maintenance-history data, with defined data quality, time alignment, asset identity, and retention.
- Representative normal and fault operating data with traceable labels, a fault taxonomy, and documented limitations.
- Baselines and measurable acceptance thresholds for alert precision/recall, false alarms, warning lead time, downtime, and maintenance cost.
- Human approval for maintenance decisions. Autonomous equipment control and safety-interlock behavior are out of scope without a separately validated safety case.
- Reproducible sensor/edge/cloud tests, failure-mode analysis, security testing, and independent pilot validation.
- Evidence of non-overlap with adjacent portfolio products and an approved hardware-support, deployment, distribution, and naming strategy.

## What this repository does not claim

- No validated sensor accuracy or fault-detection performance.
- No failure-prediction or remaining-useful-life accuracy.
- No safety certification, production deployment, or operational savings.
- No autonomous machinery control or replacement of existing protective systems.

## Naming

**RotatingAssetHealthMesh is provisional.** Trademark, domain, package-registry, social-handle, and commercial clearance have not been established. Do not treat the repository slug as a cleared product brand.

## Documentation

- [Product positioning, scope, and readiness gates](docs/project-positioning.md)
- [Security reporting policy](SECURITY.md)

Product implementation and hardware deployment require a separate evidence-backed readiness decision. The authorization to create this repository is not product-release approval.
