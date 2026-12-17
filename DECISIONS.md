# Decisions

## 2026-12-17 One check counts once, every check in order, verdict from the check's own file
Chosen: port status-mitchind#32 unchanged (status-predivo's 13.12 "one check counts once" (#100) plus the two fixes Codex asked for on #32): scripts/last-check.mjs lists every successful Uptime CI check the recent runs hold, oldest first; the workflow pins a copy of history/ per check under checks/<end>/; incident-sync runs decide() once per check in that order with opts.check, so a check is never counted twice and never skipped; the verdict of a check is read from history/<slug>.yml, which the check itself commits (summary.json lags by seconds and only fills a gap).
Alternatives: leave this repo on the old code until it maps services to Statuspage (rejected: statuspage.json maps no component today, so nothing changes now, but the old code counts every sync run and would open an incident on one blip the day a service is mapped); a leaderanswers-only variant (rejected: one behaviour on all three status pages).
Whose: technical, settled.
