# Trivy DB Mirror

An automated, up-to-date public mirror of the Aqua Security Trivy vulnerability database (`trivy-db`). 

This repository automatically syncs with the official upstream database every 24 hours using GitHub Actions.

## 🚀 How to Use This Mirror

To configure your Trivy CLI or Docker container to pull the vulnerability database from this mirror, use the `--db-repository` flag.

### Via Trivy CLI
```bash
trivy fs --db-repository ghcr.io/gigaflux/trivy-db:2 .
```

### Via Docker
```bash
docker run --rm \
  -v \$(pwd):/apps \
  -v \$(pwd)/.trivy-cache:/root/.cache/trivy \
  aquasec/trivy:latest fs \
  --db-repository ghcr.io/gigaflux/trivy-db:2 \
  /apps
```

### Via GitHub Actions Workflow
If you are using `aquasecurity/trivy-action` in your CI/CD pipeline, add the `db-repository` parameter to your steps:

```yaml
- name: Run Trivy vulnerability scanner
  uses: aquasecurity/trivy-action@master
  with:
    scan-type: 'fs'
    scan-ref: '.'
    db-repository: 'ghcr.io/gigadlux/trivy-db:2'
```

## 🔄 Sync Schedule

* **Frequency:** Every 24 hours (via cron job).
* **Upstream Source:** `ghcr.io/aquasecurity/trivy-db:2`
* **Schema Version:** V2 (Compatible with Trivy v0.20.0 and newer).

## 🛡️ License

This mirror project is distributed under the [MIT License](LICENSE). The underlying vulnerability data remains subject to the original licenses and terms provided by Aqua Security and the respective upstream data feeds.
