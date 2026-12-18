# Changelog

## 1.0.0 (2026-12-18)


### 🎉 Features

* **cd-bundled:** support `go-private-git-auth` as a build input ([#86](https://github.com/grafana/data-sources-ci-workflows/issues/86)) ([49fa335](https://github.com/grafana/data-sources-ci-workflows/commit/49fa335698719da927495c639ec539693d82fceb))
* **create-plugin-update:** add a reusable create-plugin update workflow ([#88](https://github.com/grafana/data-sources-ci-workflows/issues/88)) ([a1313c3](https://github.com/grafana/data-sources-ci-workflows/commit/a1313c33925ca47c6a1127fbea381c228eaab7a0))
* name the frontend in bundled image tags and publish every merge to dev ([#46](https://github.com/grafana/data-sources-ci-workflows/issues/46)) ([9e361ff](https://github.com/grafana/data-sources-ci-workflows/commit/9e361ffc2bfd8addd4d6532e66a80577eb29c3d6))
* **notify-cloud-e2e-failure:** group failure notifications into a daily Slack thread ([#41](https://github.com/grafana/data-sources-ci-workflows/issues/41)) ([d7c7696](https://github.com/grafana/data-sources-ci-workflows/commit/d7c76960ed0b4a8ea1134e9c6eb28ff90100adcf))
* **playwright-cloud:** log out the e2e sessions each run creates ([#47](https://github.com/grafana/data-sources-ci-workflows/issues/47)) ([8561ef1](https://github.com/grafana/data-sources-ci-workflows/commit/8561ef161f5548cecebc476a4f01f8cbb90f6155))
* **renovate-approve:** add the reusable Renovate automerge gate ([#84](https://github.com/grafana/data-sources-ci-workflows/issues/84)) ([d2f9e75](https://github.com/grafana/data-sources-ci-workflows/commit/d2f9e7545733b1c4467847a04d3487857c584d44))


### 🐛 Bug Fixes

* bump ci-cd-workflows to v13.0.2 ([#91](https://github.com/grafana/data-sources-ci-workflows/issues/91)) ([e3a0384](https://github.com/grafana/data-sources-ci-workflows/commit/e3a0384a0936939b22a14391179fa82b69b8273c))
* bump plugin-ci-workflows to ci-cd-workflows/v12.0.1 ([#57](https://github.com/grafana/data-sources-ci-workflows/issues/57)) ([0c7d2e2](https://github.com/grafana/data-sources-ci-workflows/commit/0c7d2e2d74cc23b276cb555e3308405ce35d0bd1))
* **cd-bundled:** disable caching in the release build ([#60](https://github.com/grafana/data-sources-ci-workflows/issues/60)) ([e6e04a6](https://github.com/grafana/data-sources-ci-workflows/commit/e6e04a690874c3407bd2723b47c6fbaab8bd88af))
* **cd-dev:** read the go version from go.mod when go-version is empty ([#78](https://github.com/grafana/data-sources-ci-workflows/issues/78)) ([62b5136](https://github.com/grafana/data-sources-ci-workflows/commit/62b5136066f64ff97e24270beb1f5133e08bf628))
* forward golangci-lint version in datasource workflows ([#48](https://github.com/grafana/data-sources-ci-workflows/issues/48)) ([ad39d68](https://github.com/grafana/data-sources-ci-workflows/commit/ad39d683352187e91a3827ef9477ad5403ed651d))
* **renovate-approve:** name decide jobs by PR number and mode ([#92](https://github.com/grafana/data-sources-ci-workflows/issues/92)) ([53e2b91](https://github.com/grafana/data-sources-ci-workflows/commit/53e2b91b0d71884d682dcee62108e63f5a887531))


### 🤖 Continuous Integration

* enrol in release-please and conventional commits ([#45](https://github.com/grafana/data-sources-ci-workflows/issues/45)) ([de12979](https://github.com/grafana/data-sources-ci-workflows/commit/de12979f7661e839c9173d412eabf6a3c582b872))
