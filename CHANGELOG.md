# Changelog

Notable changes to this role. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## Unreleased

## 1.2.1 - 2026-12-02

### Changed

- About this run, the report's properties, is at the top of the HTML and the Markdown, under the verdict, instead of at the end, so what was tested (a version, a scenario, a pipeline run) is the first thing read.

## 1.2.0 - 2026-12-02

### Changed

- The HTML shows each suite in a panel of its own, with its counts, when it started and finished, how long it took and its properties at its head, then its checks, instead of one table of every result and a separate table of properties. A pipeline that reports each stage as a suite now reads stage by stage.
- A failed or errored check's **More** is open in the HTML.

### Added

- Relative links: a property or `docs` value that is a relative path to a file beside the report (with a directory in it, ending in a file's extension or a `/`) is a link in the HTML, as web links already were, so a report can point at the logs and other reports in its artifact.

## 1.1.1 - 2026-12-01

### Fixed

- Checking that the facts named in `test_results_report_facts` exist no longer reads the internal `vars` dictionary, which ansible-core 2.19 and later deprecate (it goes in 2.24) with a warning on every run; it uses the `varnames` lookup.

## 1.1.0 - 2026-12-01

### Added

- What changed in the numbers: a report compared with an earlier one lists, for every metric of a check that ran in both, its value then and now and the change, absolute and in per cent, largest relative change first, with metrics only one report has marked new or no longer reported and any limit's verdict alongside. In the HTML and Markdown, in the JSON as `comparison.metrics` (with `comparison.metrics_unchanged`), and as a line in the console summary. The report's JSON Schema has both fields.
- Number columns in the HTML are right aligned.

## 1.0.1 - 2026-11-16

### Added

- Diagrams: Mermaid flowcharts in the README (how the report is built, and how a result is judged), and `docs/diagrams/test-results-report.drawio` with the same two pages in more detail.

## 1.0.0 - 2026-11-16

### Added

- First release.
- Reads the results checks roles leave on each host (facts ending in `_test_results`, format `libre_devops.test_results/v1`) and writes one report on the control node as JSON (`libre_devops.test_results_report/v1`), Markdown and JUnit XML, with both formats published as JSON Schemas.
- Thresholds per host (`fail_severity`, `max_failures`, `min_pass_rate`, `min_checks`, `expected_checks`) and for the run (`max_failed_hosts`), waivers with reasons, references and expiry dates, and limits on metrics, absolute or relative to an earlier report.
- Comparison with an earlier report by host label: regressions, fixes, new checks and checks no longer reported.
- An HTML report for people, on by default: one self-contained page in the style of `ldo-cli -o html`, light and dark, with filter, sort and copy as CSV on every table, nothing fetched and a content security policy that runs only its own style and script. A CSV report, one row per result, on request.
- GitLab CI support: skip and waiver reasons as JUnit element text (which GitLab's test reports read), a `dotenv` format (the verdict and counts for later jobs), a `metrics` format (`name value` lines for GitLab's metrics report, and Prometheus), and links on the job's page to the report (`artifacts:reports:annotations`), written automatically in GitLab CI.
- Host files and a locked rebuild, so parallel per-host runs (terraform-ansible-role) and `serial` batches add up to one report; the GitHub job summary is replaced, not appended, on each rebuild.
- A suite that breaks the format shows as a critical error instead of vanishing; a limit on a metric a check did not report is an error instead of a silent pass.
- Unit tests for the report script and Molecule scenarios `default`, `gate` and `serial`.
- `docs/using-without-galaxy.md`.
