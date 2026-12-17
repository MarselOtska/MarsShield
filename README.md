# MarsShield

A supply chain security dashboard for developers. Import a CI report, investigate a vulnerability, and see whether the next release meets your security policy.

![MarsShield dashboard with 12 production apps, 1,847 dependencies, severity breakdown and priority findings](docs/dashboard.png)

*The screenshot uses illustrative data.*

## From a CI report to a release decision

- Import Trivy, CycloneDX or Syft JSON through the dashboard or a GitHub Actions step.
- Explore the package inventory and compare dependencies across releases.
- Assign a finding, review the recommended fix and record its resolution.
- Check the release against a severity threshold and export a management summary as PDF.

## Engineering and verification

The Next.js dashboard uses TanStack Query, Apache ECharts and React Flow. An optional Go service uses Chi and pgx to store snapshots in PostgreSQL.

A Playwright test imports a critical finding, checks that approval is blocked, resolves the finding, approves the release and verifies the package change in a second import. The Go storage service was tested against PostgreSQL 17 in Docker.

This is a prototype. Assignments and approvals are browser-local. The approval flow demonstrates policy decisions and does not block a live deployment. An inventory alone cannot establish that a release is safe.

## Source availability

This repository showcases the product. The implementation is private.

Copyright © 2026 Marsel Otska. All rights reserved. No license to reuse or redistribute the original project materials is granted beyond applicable law and GitHub’s terms.
