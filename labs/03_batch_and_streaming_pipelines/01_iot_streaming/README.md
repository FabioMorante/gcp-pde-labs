# Lab 01 — IoT Streaming Pipeline

## 1. Metadata

| Field | Value |
|---|---|
| Module ID | 03 |
| Module name | Batch and streaming pipelines |
| Exam objectives | 1.2, 2.1, 2.2, 2.3, 5.4, 5.5 |
| Delivery mode | `local_lab`, `documentation_drill` |
| Status | `in_progress` |
| Estimated effort | 8–12 hours |
| Last reviewed | 2026-06-14 |

## 2. Scenario

A logistics company operates refrigerated warehouses containing temperature and humidity sensors.

Each sensor publishes telemetry continuously. The platform must process events in near real time, identify abnormal readings, calculate aggregate metrics, and isolate invalid records.

The implementation must tolerate duplicate events, delayed events, malformed messages, and temporary dependency failures.

## 3. Data producers

Simulated IoT sensors publish JSON events containing:

- Sensor identifier.
- Warehouse identifier.
- Temperature.
- Humidity.
- Event timestamp.
- Ingestion timestamp.
- Event identifier.

## 4. Data consumers

- Operations dashboard.
- Alerting system.
- Historical analytics platform.
- Data quality monitoring process.

## 5. Functional requirements

- [ ] Generate synthetic telemetry events.
- [ ] Publish events to Pub/Sub Emulator.
- [ ] Consume events using Apache Beam.
- [ ] Validate the event schema.
- [ ] Separate valid and invalid records.
- [ ] Deduplicate events using `event_id`.
- [ ] Calculate metrics using fixed windows.
- [ ] Detect temperature threshold violations.
- [ ] Persist processed results locally.
- [ ] Persist rejected events in a dead-letter output.

## 6. Non-functional requirements

| Requirement | Target |
|---|---|
| Processing latency | Under 10 seconds locally |
| Delivery model | At least once |
| Duplicate handling | Idempotent by `event_id` |
| Event ordering | Not guaranteed |
| Late data | Supported |
| Availability | Recoverable after consumer restart |
| Data source | Synthetic only |
| Cloud cost | Zero |

## 7. Initial architecture

```text
Synthetic sensor generator
          |
          v
Pub/Sub Emulator
          |
          v
Apache Beam DirectRunner
          |
          +--> Valid telemetry output
          |
          +--> Aggregated window metrics
          |
          +--> Temperature alerts
          |
          +--> Dead-letter output
```

## 8. Local-to-Google-Cloud mapping

| Local component | Google Cloud equivalent | Limitation |
|---|---|---|
| Pub/Sub Emulator | Pub/Sub | Does not reproduce production scalability or availability |
| Apache Beam DirectRunner | Dataflow | Runs locally without distributed workers |
| Local files | Cloud Storage or BigQuery | No managed durability or warehouse capabilities |
| Local logs | Cloud Logging | No centralized managed observability |

## 9. Planned failure scenarios

| Failure | Expected behavior |
|---|---|
| Duplicate event | Only one logical result is retained |
| Invalid JSON | Event is written to dead-letter output |
| Missing required field | Event is rejected |
| Late event | Event is processed according to window policy |
| Out-of-order event | Metrics use event time rather than arrival order |
| Consumer restart | Processing resumes without corrupting output |

## 10. Initial completion criteria

- [ ] Local Pub/Sub Emulator starts successfully.
- [ ] Synthetic events can be published and consumed.
- [ ] Beam pipeline processes valid events.
- [ ] Invalid events are isolated.
- [ ] Automated tests validate schema and transformations.
- [ ] At least three failure scenarios are reproduced.
- [ ] Architecture decisions are documented.
- [ ] Exam questions are answered without consulting notes.
