# MarsShield

**Can this release ship?** MarsShield turns a Trivy report into a decision for the exact commit waiting to deploy. Developers can see what failed, assign a fix and check the next scan before shipping.

[Try the interactive demo](https://marselotska.github.io/MarsShield/) · [Watch the 60-second walkthrough](https://marselotska.github.io/MarsShield/#film) · [Use the open-source GitHub Action](https://github.com/MarselOtska/marsshield-action)

![Sample security overview showing 12 apps, 1,847 dependencies and three critical findings](docs/dashboard.png)

## From a pull request to a release

1. A trusted workflow sends Trivy JSON with the repository and commit SHA. CycloneDX and Syft inventories are also supported for exploration.
2. The API checks the scan against a versioned policy. Critical, high and unrated findings block the example deployment job. An inventory alone cannot authorize release.
3. The connector requires an explicit allow for that commit. Missing credentials, network errors and mismatched responses fail the check.
4. The worker stores a snapshot for comparison. Developers can review packages, assign findings and export a PDF.

![MarsShield architecture with a synchronous CI gate, asynchronous processing, PostgreSQL and telemetry](docs/architecture.svg)

## What happened when a message failed?

In a local test, five valid submissions produced four distinct PostgreSQL snapshots. One allowed report was submitted twice. The unique delivery key prevented duplicate storage.

I also sent a malformed queue message. The worker failed three times, including two retries. The queue moved that message to the dead-letter queue. OpenTelemetry exported the counters to Prometheus and Grafana.

![Grafana showing two allowed deliveries, three blocked deliveries, three failed attempts and two redeliveries](docs/metrics.png)

These are local integration measurements using emulated S3 and SQS, a real PostgreSQL container and synthetic reports. They do not measure production traffic. The action was exercised locally against the API. A protected runner and a private endpoint are required for live CI.

## Built with

Go · Chi · pgx · PostgreSQL · Next.js · Node.js · AWS SDK · OpenTelemetry · Prometheus · Grafana · Playwright

The public site is a self-contained release simulation and screenshot tour. The application source and ingestion service are private. The [connector](https://github.com/MarselOtska/marsshield-action) is MIT licensed separately. Dashboard assignments are browser-local and cannot override CI policy.

#DevSecOps #PlatformEngineering #GoLang #GitHubActions #SupplyChainSecurity #SBOM #OpenTelemetry

Copyright © 2026 Marsel Otska. All rights reserved for the original showcase materials, subject to applicable law and GitHub’s terms.
