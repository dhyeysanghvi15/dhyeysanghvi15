<p align="center">
  <img src="https://raw.githubusercontent.com/dhyeysanghvi15/dhyeysanghvi15/main/security-observability.svg" width="100%" alt="Dhyey Sanghvi, security engineering. At Projacs I processed over 1 TB of security logs daily, monitored 12 AWS regions and cut alert triage time by 35%." />
</p>

<p align="center">
  <strong><a href="https://dhyeysanghvi.com/">Portfolio</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/dhyeysanghvi/">LinkedIn</a> &nbsp; · &nbsp; <a href="mailto:sanghvidhyey@gmail.com">Email</a> &nbsp; · &nbsp; <a href="https://dhyeysanghvi15.github.io/detection-pack-lab/rules/RULE-002/">Try a detection</a></strong>
</p>

I'm **Dhyey Sanghvi**, a **Cybersecurity and AI Engineer Intern at CloudFountain** and a 2026 computer science graduate of Arizona State University. I build Python services that help analysts trace alerts back to the events that triggered them.

At **Projacs International**, I normalized CloudTrail events from 12 AWS regions and sent them to Elasticsearch for anomaly detection. Automating that work cut alert triage time by **35%**.

## Featured project · [AutoTriage](https://github.com/dhyeysanghvi15/autotriage-soar-dashboard)

I built a FastAPI service that groups related alerts into cases. Each step writes to an append-only SQLite event log so an analyst can replay a decision and see why the service assigned a particular score.

**Why the first load test timed out** — The worker paused after every alert, even when more were waiting. I changed it to pause only when the queue was empty. Here's one local run after the fix.

| Local test | Ingestion rate | Failed events | Automated checks |
| :--- | :--- | :--- | :--- |
| 1,000 synthetic alerts | 312.9 alerts/sec | 0 | 26 tests + 3 browser tests passed |

[Read the test report](https://github.com/dhyeysanghvi15/autotriage-soar-dashboard/blob/main/TEST_REPORT.md) &nbsp; · &nbsp; [Run the project](https://github.com/dhyeysanghvi15/autotriage-soar-dashboard/blob/main/autotriage/docs/runbook.md)

## Explore the security labs

These projects use synthetic data. The demos and investigation reports open in your browser.

### [Detection Pack Lab](https://github.com/dhyeysanghvi15/detection-pack-lab) · Testing detection rules

I wrote 20 Sigma rules and a Python test harness that checks them against labeled events in CI. In one test, replaying **100 synthetic events** produced **all 28 expected alerts**.

[Inspect an AWS admin access alert](https://dhyeysanghvi15.github.io/detection-pack-lab/rules/RULE-002/) &nbsp; · &nbsp; [Explore the rules](https://dhyeysanghvi15.github.io/detection-pack-lab/rules/) &nbsp; · &nbsp; [Test report](https://github.com/dhyeysanghvi15/detection-pack-lab/blob/main/docs/TEST_REPORT.md)

### [ThreatOps](https://github.com/dhyeysanghvi15/ThreatOps) · Incident investigation

I built **10 investigation cases** with synthetic logs, Kibana queries and containment decisions. In one case, an unfamiliar login preceded an admin policy change by six minutes. The investigation traces who used the role three minutes later.

[Follow the IAM investigation](https://github.com/dhyeysanghvi15/ThreatOps/blob/main/reports/completed-examples/CASE-001-tech-report.md) &nbsp; · &nbsp; [Browse all cases](https://github.com/dhyeysanghvi15/ThreatOps#case-catalog)

### [CloudSentinel](https://github.com/dhyeysanghvi15/cloudsentinel) · Cloud access reviews

I built an AWS lab that compares configuration snapshots and flags changes in access, logging and network controls. Its IAM policy checker explains how to narrow wildcard permissions and can run locally without AWS credentials.

[Compare sample scans](https://dhyeysanghvi15.github.io/cloudsentinel/scans/) &nbsp; · &nbsp; [Inspect the policy checker](https://github.com/dhyeysanghvi15/cloudsentinel/blob/main/api/app/policy_doctor.py)

## Experience

**CloudFountain Inc.** · Cybersecurity and AI Engineer Intern · July 2026 – present

I test what AI agents can read and change in Salesforce through OAuth 2.0 and the Model Context Protocol (MCP). I compare tool calls, error messages and saved records to tell whether an agent declined a request or Salesforce blocked an update.

**Projacs International** · Cybersecurity Analyst Intern · May – July 2024

I built Python and PostgreSQL pipelines in Apache Airflow that reduced API telemetry latency from **2 seconds to 300 milliseconds**. I also configured IAM permissions, encryption and audit logging for an S3 data lake serving more than 100 users.

**Arizona State University** · Office Data Aide · August 2023 – January 2024

I automated data validation for 350+ faculty profiles with Python and Excel, reducing manual entry by **75%**.

**Keepet Containers** · Cybersecurity and IT Intern · May – August 2023

I tuned Suricata rules in Docker to reduce false positives by **26%** and correlated firewall, DHCP and application logs in Elasticsearch to reconstruct incidents.

## Technical skills

| Area | Tools |
| --- | --- |
| Security and observability | Elasticsearch, Kibana, Prometheus, Suricata, Sigma, MITRE ATT&CK |
| Backend and data | Python, FastAPI, SQL, PostgreSQL, Apache Airflow, Node.js |
| Cloud and infrastructure | AWS CloudTrail, IAM, S3, KMS, Docker, Terraform (lab), Azure (coursework) |
| Testing and delivery | GitHub Actions, pytest, Playwright, Docker Compose |

## Education and availability

**Arizona State University** · B.S. in Computer Science (Cybersecurity), May 2026  
Minor in Mathematics and certificate in Business Data Analytics

Based in Tempe, Arizona. I'm open to **security engineering, detection engineering and backend roles** across the U.S. I can relocate and have U.S. work authorization through F-1 OPT.
