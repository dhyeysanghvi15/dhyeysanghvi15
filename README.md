<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/dhyeysanghvi15/dhyeysanghvi15/main/cloudfountain-mobile.svg?v=2" />
    <img src="https://raw.githubusercontent.com/dhyeysanghvi15/dhyeysanghvi15/main/security-observability.svg?v=cloudfountain-2" width="100%" alt="Dhyey Sanghvi, Cybersecurity and AI Engineer at CloudFountain Inc. I test AI agents in Salesforce, review cloud access and verify API updates." />
  </picture>
</p>

[Portfolio](https://dhyeysanghvi.com/) · [Résumé](https://dhyeysanghvi.com/resume) · [LinkedIn](https://www.linkedin.com/in/dhyeysanghvi/) · [Email](mailto:sanghvidhyey@gmail.com)

I’m **Dhyey Sanghvi**, a full-time **Cybersecurity and AI Engineer at CloudFountain Inc.** I review cloud permissions and test how AI agents use Salesforce APIs through OAuth 2.0 and the Model Context Protocol (MCP).

One test asks an agent to advance a deal with a required field missing. I trace the tool call, inspect the API response and read the record back to distinguish an agent refusal from a Salesforce validation error.

At [**Projacs International**](#projacs-international), I built pipelines that processed **over 1 TB of security telemetry per day** and helped analysts investigate AWS alerts across **12 regions**.

I graduated from **Arizona State University** in May 2026 with a B.S. in Computer Science (Cybersecurity), a Mathematics minor and a certificate in Applied Business Data Analytics. I’m based in Tempe, AZ and open to relocation across the U.S. for **cloud security, detection engineering and backend engineering** roles.

## [Aegis](https://github.com/dhyeysanghvi15/aegis-cloud) · Cloud security and FinOps

In this simulation, checkout ran **$23,137 over forecast** because orders grew. An archive ran just **$48 over**, but a new external reader had access to restricted data. Aegis brings billing, permissions and business activity together so engineers can spot the higher-risk change.

I built the Go and Python pipeline for 12 synthetic AWS and Azure workloads. Across two passes, it processed **70,488 Kafka deliveries** and stored each of the **34,560 unique charges** once in PostgreSQL.

**[Open the live demo](https://dhyeysanghvi15.github.io/aegis-cloud/)** &nbsp; · &nbsp; [Case study](https://dhyeysanghvi.com/projects/aegis-cloud) &nbsp; · &nbsp; [Source code](https://github.com/dhyeysanghvi15/aegis-cloud) &nbsp; · &nbsp; [Test results](https://github.com/dhyeysanghvi15/aegis-cloud/actions/workflows/ci.yml)

[![Aegis dashboard showing cloud spend, risk exposure and a six-action response plan](https://raw.githubusercontent.com/dhyeysanghvi15/aegis-cloud/main/docs/console.png)](https://dhyeysanghvi15.github.io/aegis-cloud/)

## More projects

### [Relay](https://github.com/dhyeysanghvi15/relay-telemetry) · Audit log reliability

Verified individual Kafka event IDs through ClickHouse ingestion and quarantine. A single-host benchmark reached a median of **25,959 IDs/sec** across three synthetic runs.

[Try the Relay demo](https://dhyeysanghvi15.github.io/relay-telemetry/) &nbsp; · &nbsp; [Source code](https://github.com/dhyeysanghvi15/relay-telemetry) &nbsp; · &nbsp; [Benchmarks](https://github.com/dhyeysanghvi15/relay-telemetry/blob/main/docs/benchmark.md) &nbsp; · &nbsp; [Failure tests](https://github.com/dhyeysanghvi15/relay-telemetry/blob/main/docs/failure-drills.md)

### [Gatehouse](https://github.com/dhyeysanghvi15/gatehouse-mcp) · Access controls for AI agents

Built a FastAPI gateway with Open Policy Agent and PostgreSQL. Retrying a simulated credit returns the original result. A balance change invalidates a pending approval.

[Try the Gatehouse demo](https://dhyeysanghvi15.github.io/gatehouse-mcp/) &nbsp; · &nbsp; [Source code](https://github.com/dhyeysanghvi15/gatehouse-mcp)

### [AutoTriage](https://github.com/dhyeysanghvi15/autotriage-soar-dashboard) · Alert correlation and triage

Grouped alerts into cases and recorded scoring decisions in an append-only SQLite log so analysts can replay them.

[Read the test report](https://github.com/dhyeysanghvi15/autotriage-soar-dashboard/blob/main/TEST_REPORT.md) &nbsp; · &nbsp; [Run the project](https://github.com/dhyeysanghvi15/autotriage-soar-dashboard/blob/main/autotriage/docs/runbook.md)

### [Detection Pack Lab](https://github.com/dhyeysanghvi15/detection-pack-lab) · Testing detection rules

Wrote 20 Sigma rules and a Python test harness. A 100-event synthetic replay produced all 28 expected alerts.

[Inspect an AWS admin access alert](https://dhyeysanghvi15.github.io/detection-pack-lab/rules/RULE-002/) &nbsp; · &nbsp; [Explore the rules](https://dhyeysanghvi15.github.io/detection-pack-lab/rules/) &nbsp; · &nbsp; [Test report](https://github.com/dhyeysanghvi15/detection-pack-lab/blob/main/docs/TEST_REPORT.md)

### [ThreatOps](https://github.com/dhyeysanghvi15/ThreatOps) · Incident investigation

Created 10 investigations using synthetic logs, Kibana queries and documented containment decisions.

[Follow the IAM investigation](https://github.com/dhyeysanghvi15/ThreatOps/blob/main/reports/completed-examples/CASE-001-tech-report.md) &nbsp; · &nbsp; [Browse all cases](https://github.com/dhyeysanghvi15/ThreatOps#case-catalog)

### [CloudSentinel](https://github.com/dhyeysanghvi15/cloudsentinel) · Cloud access reviews

Compared AWS configuration snapshots and built a local IAM checker that suggests narrower permissions.

[Compare sample scans](https://dhyeysanghvi15.github.io/cloudsentinel/scans/) &nbsp; · &nbsp; [Inspect the policy checker](https://github.com/dhyeysanghvi15/cloudsentinel/blob/main/api/app/policy_doctor.py)

## Engineering experience

### CloudFountain Inc.

Cybersecurity and AI Engineer · Full-time · July 2026 – present

I review authentication settings, IAM policies and API exposure against NIST guidance and CIS Controls. I document reproducible Salesforce tests for access checks and record updates.

### Projacs International

**Cybersecurity Analyst Intern** · May – July 2024

- **Detection and response** — I normalized AWS CloudTrail events from 12 regions for Elasticsearch, cutting alert triage time by **35%**.
- **Data pipelines** — I built Python and PostgreSQL pipelines in Apache Airflow that processed over 1 TB of security telemetry daily and reduced API telemetry latency from **2 seconds to 300 milliseconds**.
- **Cloud access** — I configured least-privilege IAM policies, KMS encryption and audit logging for an S3 data lake serving more than 100 users.

### Eazy Route

Backend lead, ASU capstone with Evolve HealthTech Solutions

I built API endpoints for clinician scheduling, mileage tracking and agency reporting with Node.js, Express, Prisma and PostgreSQL. I also integrated messaging with the React Native app and deployed services on AWS EC2.

### Arizona State University

Office Data Aide · August 2023 – January 2024

I automated data validation for 350+ faculty profiles with Python and Excel, reducing manual entry by **75%**.

### Keepet Containers

Cybersecurity and IT Intern · May – August 2023

I tuned Suricata rules in Docker to reduce false positives by **26%** and correlated firewall, DHCP and application logs in Elasticsearch to reconstruct incidents.

## Technical skills

| Area | Tools |
| --- | --- |
| AI and API security | Salesforce, OAuth 2.0, Model Context Protocol, Open Policy Agent, Postman |
| Security and observability | Elasticsearch, Kibana, Prometheus, Grafana, Suricata, Sigma, MITRE ATT&CK |
| Backend and data | Go, Python, FastAPI, Kafka, ClickHouse, PostgreSQL, SQL, Apache Airflow, Node.js, TypeScript |
| Cloud and infrastructure | AWS CloudTrail, IAM, S3, KMS, Docker, Terraform (lab), Azure (coursework) |
| Testing and delivery | GitHub Actions, pytest, Playwright, Docker Compose |

I’m authorized to work in the U.S. through F-1 OPT. [Get in touch](mailto:sanghvidhyey@gmail.com) or [view my résumé](https://dhyeysanghvi.com/resume).
