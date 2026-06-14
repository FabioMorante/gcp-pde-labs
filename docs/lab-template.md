# Lab Template

## 1. Metadata

| Field | Value |
|---|---|
| Module ID | |
| Module name | |
| Exam objectives | |
| Delivery mode | `local_lab`, `sandbox`, `architecture_case`, `documentation_drill` |
| Status | `planned`, `in_progress`, `completed` |
| Estimated effort | |
| Last reviewed | |

## 2. Learning objectives

After completing this lab, I should be able to:

- Explain the problem being solved.
- Select an appropriate Google Cloud architecture.
- Justify each service choice.
- Explain why the main alternatives were rejected.
- Identify security, reliability, performance, and cost risks.
- Recover the workload after intentionally introduced failures.

## 3. Scenario

Describe the business context without mentioning specific Google Cloud services.

Include:

- Data producers.
- Data consumers.
- Expected volume.
- Required latency.
- Data formats.
- Availability requirements.
- Recovery objectives.
- Security and compliance restrictions.
- Budget constraints.

## 4. Requirements

### Functional requirements

- [ ] Define the required processing behavior.
- [ ] Define expected inputs and outputs.
- [ ] Define data quality rules.
- [ ] Define retention requirements.

### Non-functional requirements

- [ ] Latency.
- [ ] Throughput.
- [ ] Availability.
- [ ] Scalability.
- [ ] Consistency.
- [ ] RPO and RTO.
- [ ] Data residency.
- [ ] Security.
- [ ] Cost.

## 5. Constraints

- No billing account required.
- No paid Google Cloud resources.
- No real customer or employer data.
- Local emulators and open-source tools are preferred.
- Services that cannot be reproduced for free must be studied through architecture cases or documentation drills.

## 6. Architecture decision

### Proposed architecture

Describe the selected components and data flow.

### Decision table

| Requirement | Selected component | Justification |
|---|---|---|
| | | |

### Alternatives considered

| Alternative | Advantages | Disadvantages | Reason rejected |
|---|---|---|---|
| | | | |

## 7. Google Cloud mapping

Map the local implementation to its Google Cloud equivalent.

| Local component | Google Cloud equivalent | Differences and limitations |
|---|---|---|
| | | |

The local implementation must not be presented as identical to the managed Google Cloud service.

## 8. Implementation

### Prerequisites

- Required software.
- Required versions.
- Environment variables.
- Ports.
- Expected local resource consumption.

### Execution

```bash
# Commands required to run the lab
```

### Validation

```bash
# Commands required to validate the result
```

## 9. Data contract

Document:

- Schema.
- Required and optional fields.
- Primary or natural keys.
- Event time and ingestion time.
- Schema evolution policy.
- Invalid-record handling.
- Deduplication strategy.

## 10. Failure scenarios

At least three failures must be intentionally introduced.

| Failure | Expected impact | Detection | Recovery |
|---|---|---|---|
| Duplicate records | | | |
| Invalid schema | | | |
| Dependency unavailable | | | |

Possible additional scenarios:

- Late-arriving data.
- Out-of-order events.
- Partial writes.
- Worker restart.
- Network interruption.
- Poison messages.
- Storage exhaustion.
- Incorrect permissions.
- Concurrent executions.

## 11. Idempotency and recovery

Explain:

- Which operations are safe to retry.
- Which operations are not naturally idempotent.
- How duplicate writes are prevented.
- Where checkpoints are stored.
- How historical data is reprocessed.
- How partial executions are recovered.

## 12. Security and governance

Evaluate:

- Authentication.
- Authorization.
- Least privilege.
- Encryption at rest and in transit.
- Sensitive-data handling.
- Audit logs.
- Retention.
- Data residency.
- Separation between development and production.

## 13. Observability

Define:

- Logs.
- Metrics.
- Alerts.
- Dashboards.
- Data quality indicators.
- Service-level indicators.
- Failure thresholds.

## 14. Performance and cost

Document:

- Main performance bottlenecks.
- Scaling strategy.
- Cost drivers in Google Cloud.
- Measures to limit resource consumption.
- Trade-offs between cost, latency, and reliability.

## 15. Exam questions

Answer without consulting notes:

1. Why was this architecture selected?
2. Under which requirement would the design need to change?
3. Which managed Google Cloud service corresponds to each local component?
4. What is the most likely failure mode?
5. How would the architecture change for ten times the data volume?
6. How would the architecture change for stricter latency?
7. Which alternative would be cheaper?
8. Which alternative would require less operational effort?
9. Which security control is mandatory?
10. Which answer would Google likely prefer in a managed-service scenario?

## 16. Completion criteria

The lab is complete only when:

- [ ] The implementation runs from a clean environment.
- [ ] Automated tests pass.
- [ ] At least three failure scenarios were reproduced.
- [ ] Recovery procedures were validated.
- [ ] Architecture decisions were documented.
- [ ] Alternatives were compared.
- [ ] Security and cost implications were evaluated.
- [ ] Exam questions were answered without assistance.
- [ ] Relevant exam objectives were marked as covered.

## 17. Evidence

Include:

- Architecture diagram.
- Commands executed.
- Test results.
- Relevant logs.
- Query plans or execution metrics.
- Screenshots only when they provide evidence not represented in text.
