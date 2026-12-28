# Project overview

## Problem

Rotating equipment can develop abnormal operating conditions that are difficult to identify through occasional manual inspection.

## Proposed solution

An ESP32-based monitoring node collects vibration, temperature, and current measurements. A backend/cloud service makes the readings available to a dashboard, which presents live values, trends, and threshold-based alerts.

## High-level data flow

1. Sensors measure equipment conditions.
2. ESP32 samples and packages readings with timestamps and device identity.
3. The node transmits telemetry to the backend/cloud endpoint.
4. The backend validates and stores/processes readings.
5. The dashboard presents current status and historical trends.
6. Threshold evaluation highlights abnormal readings and generates alerts.

## Decisions to document

- Exact ESP32 board and sensor models.
- Sensor wiring, pin mapping, sampling rates, and measurement units.
- Communication protocol and network assumptions.
- Backend framework, API contract, and database.
- Cloud platform and deployment process.
- Threshold configuration and alert delivery method.
- Authentication, authorization, and device identity.

Do not treat unspecified choices as finalized; update this document as the team makes and tests decisions.
