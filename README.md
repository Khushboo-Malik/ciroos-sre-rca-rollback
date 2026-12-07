# Ciroos Concept — AI SRE Incident RCA & Safe Rollback Playbook

> **Unofficial concept by Khushboo Malik for Ciroos.**
> I was going through Ciroos's AI SRE workflow and thought about how on-call engineers hesitate to let an agent execute rollbacks unless they can verify the correlated evidence and blast radius first. So I built a quick prototype of an RCA hypothesis ranker and dry-run rollback playbook using sample k8s telemetry. Would love to hear what you think!

## What it shows
- **Correlated RCA ranking:** Inspects ranked root-cause hypotheses backed by git diffs, pod OOM events, and DB metrics across two sample incidents.
- **Human-in-the-loop rollback gate:** Requires pre-flight safety checks and a canary dry-run before enabling the rollback execution button.
- **Signal timeline:** Links deployment events, metric spikes, and AI SRE correlation timestamps in one view.

## Tech
Self-contained static HTML/CSS/JS with mock Kubernetes incident data, hosted on GitHub Pages.
