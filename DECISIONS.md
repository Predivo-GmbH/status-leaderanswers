# Decisions

## 2026-12-17 One check counts once, every check in order, verdict from the check's own file
Chosen: port status-mitchind#32 unchanged (status-predivo's 13.12 "one check counts once" (#100) plus the two fixes Codex asked for on #32): scripts/last-check.mjs lists every successful Uptime CI check the recent runs hold, oldest first; the workflow pins a copy of history/ per check under checks/<end>/; incident-sync runs decide() once per check in that order with opts.check, so a check is never counted twice and never skipped; the verdict of a check is read from history/<slug>.yml, which the check itself commits (summary.json lags by seconds and only fills a gap).
Alternatives: leave this repo on the old code until it maps services to Statuspage (rejected: statuspage.json maps no component today, so nothing changes now, but the old code counts every sync run and would open an incident on one blip the day a service is mapped); a leaderanswers-only variant (rejected: one behaviour on all three status pages).
Whose: technical, settled.

## 2026-12-17 Second Codex review (status-mitchind#32): how a batch of checks is replayed
Chosen: (a) while any stored record has no check mark (state written before this change), only the latest check of a batch is used, as before; (b) an older check in a batch is judged at its own end time and skipped entirely if already counted, only the latest one at the clock (so a hold, the 60-minute silence or the reopen window never fires on a past result); (c) last-check reads the stored state and pages back until the oldest mark of a mapped service is covered (bounded by 50 pages), dropping checks older than the mark; (d) every snapshot of a batch is read and validated before anything is published, and progress is saved if decide() still throws mid-batch.
Alternatives: (a) treat the oldest listed check as the migration point (rejected by Codex: replays recoveries against an open incident); (c) refuse to carry a streak across a gap instead of paging back (rejected: needs a notion of "gap" the runs list cannot give reliably).
Whose: technical, settled.

## 2026-12-17 Third Codex review (status-mitchind#32): older checks in a batch only count
Chosen: replaced "judge every check of a batch in full" with "older checks only count": they move the streak numbers and the check mark, nothing else (no colour, no incident action, no hold, no timer); only the latest check is judged in full, at the clock, against the incident as Statuspage shows it now - exactly the old single-check behaviour. A streak is not carried across checks nobody read: a mark that is older than the batch and not in it, or a catch-up snapshot with no verdict for a service, starts that service's streaks again (this can only delay a change by a few checks). Legacy detection and the oldest mark look at mapped services only.
Alternatives: keep replaying in full and fix each finding (rejected: the third review found six new cases, all from actions and timers on past results - manual resolutions undone, silence measured from history, failed actions skipped); one sync per check (rejected: the concurrency group drops queued syncs).
Known limit, accepted: if publishing an incident fails and the service has already recovered by the next sync, no incident is published for that past outage (same as the code before this change).
Whose: technical, settled.
