<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/dhyeysanghvi15/dhyeysanghvi15/main/cloudfountain-mobile.svg" />
    <img src="https://raw.githubusercontent.com/dhyeysanghvi15/dhyeysanghvi15/main/security-observability.svg?v=cloudfountain-1" width="100%" alt="Dhyey Sanghvi, Cybersecurity and AI Engineer Intern at CloudFountain Inc. I test AI agents in Salesforce, review cloud access and verify API updates." />
  </picture>
</p>

<p align="center">
  <strong><a href="https://dhyeysanghvi15.github.io/aegis-cloud/">Aegis live demo</a> &nbsp; · &nbsp; <a href="https://dhyeysanghvi.com/">Portfolio</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/dhyeysanghvi/">LinkedIn</a> &nbsp; · &nbsp; <a href="mailto:sanghvidhyey@gmail.com">sanghvidhyey@gmail.com</a> &nbsp; · &nbsp; <a href="https://dhyeysanghvi15.github.io/detection-pack-lab/rules/RULE-002/">Try a detection</a></strong>
</p>

I'm **Dhyey Sanghvi**, a **Cybersecurity and AI Engineer Intern at CloudFountain Inc.** I review cloud permissions and test what AI agents can read and change in Salesforce through OAuth 2.0 and the Model Context Protocol (MCP).

**When a deal stays in the same stage, what stopped the update?** In one test, I ask an agent to advance a Salesforce opportunity without a required next step. I check the tool calls, inspect the API response and read the record back. That tells me whether the agent declined the request or Salesforce rejected the change.

[Try the Salesforce example on my portfolio](https://dhyeysanghvi.com/) &nbsp; · &nbsp; [View my two-page résumé](https://dhyeysanghvi.com/resume)

## Featured project · [Aegis](https://github.com/dhyeysanghvi15/aegis-cloud) · Cloud security and FinOps

**[Open the live demo](https://dhyeysanghvi15.github.io/aegis-cloud/)** &nbsp; · &nbsp; [Case study](https://dhyeysanghvi.com/projects/aegis-cloud) &nbsp; · &nbsp; [Source code](https://github.com/dhyeysanghvi15/aegis-cloud) &nbsp; · &nbsp; [Test results](https://github.com/dhyeysanghvi15/aegis-cloud/actions/workflows/ci.yml)

A checkout service is **$23,137 over forecast**. An archive is **$48 over**. Which should security investigate first? In this simulation, checkout handled more orders at a lower cost per order. The archive had a new external reader with access to restricted data.

I built **Aegis** to connect cloud bills with access changes and business activity across 12 synthetic AWS and Azure workloads. Its Go and Python pipeline processed **70,488 Kafka deliveries** across two passes and recorded each of the **34,560 unique charges** once in PostgreSQL.

[![Aegis dashboard showing cloud spend, risk exposure and a six-action response plan](https://raw.githubusercontent.com/dhyeysanghvi15/aegis-cloud/main/docs/console.png)](https://dhyeysanghvi15.github.io/aegis-cloud/)

Try the [action planner](https://dhyeysanghvi15.github.io/aegis-cloud/#plan). Adding $10,000 to the budget leaves the plan unchanged. Giving the team one more engineering day lets it address a seventh issue.

## More security projects

### [Relay](https://github.com/dhyeysanghvi15/relay-telemetry) · Audit log reliability

**[Try the Relay demo](https://dhyeysanghvi15.github.io/relay-telemetry/)** &nbsp; · &nbsp; [Source code](https://github.com/dhyeysanghvi15/relay-telemetry) &nbsp; · &nbsp; [Benchmarks](https://github.com/dhyeysanghvi15/relay-telemetry/blob/main/docs/benchmark.md) &nbsp; · &nbsp; [Failure tests](https://github.com/dhyeysanghvi15/relay-telemetry/blob/main/docs/failure-drills.md)

If one audit event disappears and another arrives twice, the row count still looks right. I built **Relay** in Go to verify every event ID as it moves from Kafka to ClickHouse, including records sent to quarantine.

[![Relay incident replay showing a worker draining the backlog after a 16-second outage](https://raw.githubusercontent.com/dhyeysanghvi15/relay-telemetry/main/docs/console.png)](https://dhyeysanghvi15.github.io/relay-telemetry/)

The browser demo replays four simulated incidents. In a separate **single-host benchmark** with Kafka and ClickHouse, Relay verified **25,959 IDs per second** at the median across three runs of 100,000 synthetic events. Every ID reached its expected destination.

### [Gatehouse](https://github.com/dhyeysanghvi15/gatehouse-mcp) · Access controls for AI agents

What happens if an agent retries a credit after a timeout? I built a FastAPI gateway that checks the request with Open Policy Agent and stores the outcome in PostgreSQL. A retry returns the original result, so the simulated credit is applied only once. If the balance changes during review, Gatehouse rejects the stale request.

[Try the Gatehouse demo](https://dhyeysanghvi15.github.io/gatehouse-mcp/) &nbsp; · &nbsp; [Source code](https://github.com/dhyeysanghvi15/gatehouse-mcp)

### [AutoTriage](https://github.com/dhyeysanghvi15/autotriage-soar-dashboard) · Alert correlation and triage

I built a FastAPI service that groups related alerts into cases. An append-only SQLite event log lets an analyst replay a decision and see why the service assigned a particular score. After I fixed a worker that paused between queued alerts, a local test processed **1,000 synthetic alerts at 312.9 alerts/sec** with zero failures.

[Read the test report](https://github.com/dhyeysanghvi15/autotriage-soar-dashboard/blob/main/TEST_REPORT.md) &nbsp; · &nbsp; [Run the project](https://github.com/dhyeysanghvi15/autotriage-soar-dashboard/blob/main/autotriage/docs/runbook.md)

### [Detection Pack Lab](https://github.com/dhyeysanghvi15/detection-pack-lab) · Testing detection rules

I wrote 20 Sigma rules and a Python test harness that checks them against labeled events in CI. In one test, replaying **100 synthetic events** produced **all 28 expected alerts**.

[Inspect an AWS admin access alert](https://dhyeysanghvi15.github.io/detection-pack-lab/rules/RULE-002/) &nbsp; · &nbsp; [Explore the rules](https://dhyeysanghvi15.github.io/detection-pack-lab/rules/) &nbsp; · &nbsp; [Test report](https://github.com/dhyeysanghvi15/detection-pack-lab/blob/main/docs/TEST_REPORT.md)

### [ThreatOps](https://github.com/dhyeysanghvi15/ThreatOps) · Incident investigation

I built **10 investigation cases** with synthetic logs, Kibana queries and containment decisions. In one case, an unfamiliar login preceded an admin policy change by six minutes. The investigation traces who used the role three minutes later.

[Follow the IAM investigation](https://github.com/dhyeysanghvi15/ThreatOps/blob/main/reports/completed-examples/CASE-001-tech-report.md) &nbsp; · &nbsp; [Browse all cases](https://github.com/dhyeysanghvi15/ThreatOps#case-catalog)

### [CloudSentinel](https://github.com/dhyeysanghvi15/cloudsentinel) · Cloud access reviews

I built an AWS lab that compares configuration snapshots and flags changes in access, logging and network controls. Its IAM policy checker explains how to narrow wildcard permissions and can run locally without AWS credentials.

[Compare sample scans](https://dhyeysanghvi15.github.io/cloudsentinel/scans/) &nbsp; · &nbsp; [Inspect the policy checker](https://github.com/dhyeysanghvi15/cloudsentinel/blob/main/api/app/policy_doctor.py)

## Technical skills

| Area | Tools |
| --- | --- |
| AI and API security | Salesforce, OAuth 2.0, Model Context Protocol, Open Policy Agent, Postman |
| Security and observability | Elasticsearch, Kibana, Prometheus, Grafana, Suricata, Sigma, MITRE ATT&CK |
| Backend and data | Go, Python, FastAPI, Kafka, ClickHouse, PostgreSQL, SQL, Apache Airflow, Node.js |
| Cloud and infrastructure | AWS CloudTrail, IAM, S3, KMS, Docker, Terraform (lab), Azure (coursework) |
| Testing and delivery | GitHub Actions, pytest, Playwright, Docker Compose |

## Experience

**CloudFountain Inc.** · Cybersecurity and AI Engineer Intern · July 2026 – present

I review cloud access policies, authentication settings and API exposure against NIST guidance and CIS Controls. I also document Salesforce integration tests so the team can reproduce permission checks and verify which updates reach the database.

**Projacs International** · Cybersecurity Analyst Intern · May – July 2024

I built Python and PostgreSQL pipelines in Apache Airflow that processed **over 1 TB of security telemetry daily** and reduced API telemetry latency from **2 seconds to 300 milliseconds**. I normalized CloudTrail events from **12 AWS regions** for Elasticsearch, cutting alert triage time by **35%**.

I also configured least-privilege IAM policies, KMS encryption and audit logging for an S3 data lake serving more than 100 users.

**Arizona State University** · Office Data Aide · August 2023 – January 2024

I automated data validation for 350+ faculty profiles with Python and Excel, reducing manual entry by **75%**.

**Keepet Containers** · Cybersecurity and IT Intern · May – August 2023

I tuned Suricata rules in Docker to reduce false positives by **26%** and correlated firewall, DHCP and application logs in Elasticsearch to reconstruct incidents.

## Education and availability

**Arizona State University** · B.S. in Computer Science (Cybersecurity), May 2026  
Minor in Mathematics and certificate in Business Data Analytics

Based in Tempe, Arizona. I'm open to **security engineering, detection engineering and backend roles** across the U.S. I can relocate and have U.S. work authorization through F-1 OPT.
