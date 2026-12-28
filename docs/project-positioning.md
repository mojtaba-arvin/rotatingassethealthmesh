# Product Positioning and Readiness

## Product identity

- **Proposed name:** RotatingAssetHealthMesh
- **Repository:** `mojtaba-arvin/rotatingassethealthmesh`
- **Name status:** Provisional; not legally or commercially cleared.
- **Product status:** Candidate; product implementation and hardware deployment are deferred.

## Product concept

A proposed hardware-plus-software condition-monitoring system for rotating industrial equipment. The initial concept combines vibration, magnetic-field, temperature, and motor-current sensing. A possible future progression includes continuous asset-health monitoring, fault-pattern detection, failure prediction, maintenance decision support, and later remaining-useful-life (RUL) estimation and root-cause analysis.

The intended distinction is sensor-enabled rotating-equipment monitoring, not a generic software-only analytics package. The product boundary and its overlap with adjacent industrial asset-health capabilities must be validated before implementation is authorized.

## Current implementation state

This repository is an engineering foundation and documentation record only. It currently has no connected industrial telemetry, validated sensor installation, calibrated measurement pipeline, operator pilot, representative labeled fault history, or validated model baseline.

The repository must not claim that it currently:
- detects or diagnoses equipment faults;
- predicts failures or estimates RUL;
- recommends or schedules maintenance;
- controls machinery or safety systems;
- demonstrates sensor accuracy, predictive performance, safety certification, or operational savings.

## Intended users and environment

The candidate is aimed at industrial operators responsible for rotating assets in environments such as steel, mining, cement, oil and gas, petrochemical, and power generation. These are potential sectors, not confirmed customers or validated deployment environments. The first asset class, operating regime, site, and design partner remain undecided.

## Readiness gates

Product implementation and hardware deployment remain deferred until all material prerequisites are resolved and evidenced:

1. **Ownership and pilot:** name an accountable product owner and first asset operator/design partner; select the asset type, model, and operating regime.
2. **Sensing and installation:** specify sensor type, range, accuracy, placement, calibration, environmental rating, sampling, edge/gateway architecture, and industrial protocols.
3. **Hardware lifecycle:** assign responsibility for manufacturing, installation, maintenance, replacement, field support, cybersecurity, and functional safety.
4. **Data rights and quality:** establish lawful telemetry and maintenance-history rights, retention, asset identity, timestamp alignment, missing-data handling, and provenance.
5. **Fault evidence:** obtain representative normal and fault operating data, traceable labels, a defined fault taxonomy, and known limitations.
6. **Measurable acceptance:** define baseline methods and thresholds for alert precision/recall, false-alarm tolerance, warning lead time, downtime, and maintenance cost.
7. **Safety boundary:** require human approval for maintenance decisions. No autonomous machinery control, protective-system bypass, or safety-interlock behavior is authorized without a separate validated safety case.
8. **Verification:** define reproducible sensor/edge/cloud tests, failure-mode analysis, security testing, and independent pilot validation.
9. **Portfolio and naming:** demonstrate non-overlap with adjacent capabilities and resolve hardware support, deployment, distribution, and product-name clearance.

## Deferred decisions

The following remain open and must not be silently decided by documentation or scaffolding:
- first asset class, operator, site, and design partner;
- sensor selection, installation geometry, calibration, sampling, and industrial protocol;
- edge/cloud deployment topology and hardware lifecycle ownership;
- telemetry and maintenance-data rights, retention, and quality thresholds;
- fault taxonomy, labeled-data coverage, baselines, and alert acceptance thresholds;
- model approach, RUL methodology, and root-cause-analysis scope;
- safety case, cybersecurity responsibilities, support model, and distribution;
- final product name and legal/commercial clearance.

## GitHub About metadata proposal

**Description:** Online condition monitoring for rotating industrial equipment using vibration, magnetic-field, temperature, and motor-current sensors, with a path from continuous asset monitoring to AI-based fault-pattern detection, failure prediction, maintenance decision support, and later RUL/root-cause analysis.

**Suggested topics:** `rotating-machinery`, `condition-monitoring`, `vibration-sensing`, `magnetic-sensors`, `predictive-maintenance`, `industrial-iot`, `asset-health`.

These are proposed discovery metadata, not evidence that the corresponding product capabilities are implemented.

## Decision boundary

The 2026-12-25 authorization covers creation of the repository from the public Bootstrap template. It does not override the product's deferred readiness status or authorize implementation, hardware procurement, deployment, or release. A separate reviewed decision backed by the readiness evidence above is required before those activities begin.
