# Semgrep rules

`datasource-cicd.yml` runs the rules in this directory on each pull request of every data source that calls it. A finding fails the job. The job loads the rules from `main`, whatever ref the caller pins.

## Add a rule

This repository is public. If a rule finds an undisclosed vulnerability, add the rule only after the public release of the fix.

1. Add the rule as `<rule-id>.yaml` in this directory. The rule message says what is wrong and how to correct it.
1. Add a test file with the same name and the extension of the rule language, for example `<rule-id>.go`. Put a `ruleid: <rule-id>` comment above each line that the rule must flag. Put an `ok: <rule-id>` comment above each line that the rule must not flag.
1. Before the rule merges, run it on every data source that calls `datasource-cicd.yml`. Fix each finding or add an exception, so that the rule does not make a passing pipeline fail.

The `Test semgrep rules` workflow runs `semgrep test --strict` on this directory. To run the same checks locally, use these commands:

```sh
export SEMGREP_SEND_METRICS=off
semgrep test --strict semgrep
semgrep scan --error --config semgrep <path-to-data-source>
```

## Add an exception

To accept a finding, add a `nosemgrep: <rule-id> <reason>` comment on the flagged line. The reason says why the code is safe.

```go
schemas map[string]Schema // nosemgrep: example-rule-id filled at start-up, read-only after
```
