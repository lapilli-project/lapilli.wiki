How Lapilli judges alert rules, and how to run it: once over a period with
`lapilli verdict`, or every hour with `lapilli serve`. The same pages are at
[lapilli.dev/docs](https://lapilli.dev/docs/) and in the
[wiki](https://github.com/lapilli-project/lapilli/wiki), a copy of
docs/ written again on each change; the [README](https://github.com/lapilli-project/lapilli/blob/main/README.md) says what
Lapilli is, and how to install it.

## Start here

- [Getting started](https://github.com/lapilli-project/lapilli/wiki/Getting-started): a first report on sample data
  with `lapilli demo`; then install it, write down an incident or two, and
  read a first report on your own alerts; then keep judging with
  `lapilli serve`
- [Words](https://github.com/lapilli-project/lapilli/wiki/Words): stones, firings, incidents, the ledger, and the
  rest of the words these pages use
- [Questions](https://github.com/lapilli-project/lapilli/wiki/Questions): what it needs, what it writes, and what it sends
  anywhere
- [What it reads, keeps and sends](https://github.com/lapilli-project/lapilli/wiki/What-it-reads,-keeps-and-sends): what each command reads, what
  `serve` keeps and for how long, who can reach it, what it sends where, and
  what it can change

## Judging a period

- [How it judges](https://github.com/lapilli-project/lapilli/wiki/How-it-judges): where firings and incidents come from,
  when a firing catches an incident, noisy rules and what to change, what people
  did, what a rule adds, when firings came, near misses, rules that changed
- [Which backtest for which question](https://github.com/lapilli-project/lapilli/wiki/Which-backtest-for-which-question): each week,
  before a merge, a new rule, after an incident, which number or `for`,
  whether a change holds each week, and what it won't answer
- [Use `lapilli verdict`](https://github.com/lapilli-project/lapilli/wiki/Use-lapilli-verdict): the commands, the reports it writes,
  the data sources it reads and how fast, and when it fails
- [The numbers](https://github.com/lapilli-project/lapilli/wiki/The-numbers,-and-how-to-count-them-again): what each number is, and how to count it again
  from the report, without Lapilli
- [What people did when a rule fired](https://github.com/lapilli-project/lapilli/wiki/What-people-did-when-a-rule-fired): `--responses`,
  `--rollouts` and `--deploys`, each firing's response, and rules found noisy
  by whether their firings were useful
- [A cloud's own alarms](https://github.com/lapilli-project/lapilli/wiki/A-cloud's-own-alarms): judging what CloudWatch, Azure
  Monitor, Google Cloud and OCI alarms fired, and Datadog's monitors and
  New Relic's alert conditions
- [New Relic's NRQL conditions](https://github.com/lapilli-project/lapilli/wiki/Use-lapilli-verdict#new-relics-nrql-conditions):
  static conditions replayed against New Relic's own data
- [Rules on logs: Loki](https://github.com/lapilli-project/lapilli/wiki/Rules-on-logs-Loki): LogQL rules replayed against Loki
- [Who a firing reached, worked out](https://github.com/lapilli-project/lapilli/wiki/Who-a-firing-reached,-worked-out): given the
  alert manager's configuration, which receivers each firing reached, which
  notifications page someone, and what muted it; worked out, not recorded
- [Is the replay right?](https://github.com/lapilli-project/lapilli/wiki/Is-the-replay-right): `--check-replay`, the replay
  beside what really fired
- [What an alert says](https://github.com/lapilli-project/lapilli/wiki/What-an-alert-says): `--check-content`, what each rule
  says when it fires, and how it is written

## Before a change

- [Before a change is merged](https://github.com/lapilli-project/lapilli/wiki/Before-a-change-is-merged): `--compare`, the rules proposed
  beside the rules in place, and what a rule is expected to do (`--expect`)
- [Pull request backtests in CI](https://github.com/lapilli-project/lapilli/wiki/Pull-request-backtests-in-CI): the backtest as a comment
  on each pull request that changes alert rules, and a commit status that
  can stop the merge

## Incidents

- [Incidents kept elsewhere](https://github.com/lapilli-project/lapilli/wiki/Incidents-kept-elsewhere): the incident log copied from
  where it is kept, and the alerts its tool linked to each
- [Incidents nobody wrote down](https://github.com/lapilli-project/lapilli/wiki/Incidents-nobody-wrote-down): `--impact`, incidents found in a
  signal of user impact, and `lapilli impact suggest`, which says which
  signal your history has
- [An alert on a dependency](https://github.com/lapilli-project/lapilli/wiki/An-alert-on-a-dependency): `--depends`, a graph of who
  calls whom, so an alert on a database catches the incident of the service
  that calls it

## Reports

- [Every week](https://github.com/lapilli-project/lapilli/wiki/Every-week): the Helm chart's weekly report, to Slack and a
  Pushgateway
- [Showing a report outside](https://github.com/lapilli-project/lapilli/wiki/Showing-a-report-outside): `--redact`, a report with every name
  given an alias

## Every hour: `lapilli serve`

- [Keep judging](https://github.com/lapilli-project/lapilli/wiki/Keep-judging): the ledger and its dashboard, rules and
  proposals, measures and goals, and rules held to expectations
- [Teams and reports](https://github.com/lapilli-project/lapilli/wiki/Teams-and-reports): teams and what they own, the weekly
  digest, reports on a schedule, and who is told what
- [Running lapilli serve](https://github.com/lapilli-project/lapilli/wiki/Running-lapilli-serve): checking it before it is
  deployed, installing and upgrading, the ledger in Postgres, several
  replicas, signing people in and who may change what
- [Connecting lapilli serve](https://github.com/lapilli-project/lapilli/wiki/Connecting-lapilli-serve): pull request backtests,
  New Relic and Datadog, firings recorded elsewhere, and tasks kept in step
  with a tracker
- [A link from a notification to its firing](https://github.com/lapilli-project/lapilli/wiki/A-link-from-a-notification-to-its-firing): a link in
  Slack, PagerDuty or email that opens the alert's firing, where whoever got
  it says whether it needed action
- [Notifications as they were sent](https://github.com/lapilli-project/lapilli/wiki/Notifications-as-they-were-sent): the notifications
  kept beside the firings, and why a firing paged no one
- [Changing rules](https://github.com/lapilli-project/lapilli/wiki/Changing-rules): proposals, approval, and the change
  made where the rule is kept
- [Ask it from an agent](https://github.com/lapilli-project/lapilli/wiki/Ask-it-from-an-agent): MCP at `/mcp`

## Reference

- [Commands](https://github.com/lapilli-project/lapilli/wiki/Commands): every option of `lapilli verdict`, `serve`,
  `preflight`, `ledger`, `impact` and `demo`, as `-h` prints it
- [The HTTP API](https://github.com/lapilli-project/lapilli/wiki/The-HTTP-API): every endpoint `lapilli serve` answers on, and the
  role each needs
- [Metrics](https://github.com/lapilli-project/lapilli/wiki/Metrics): every metric `lapilli serve` exposes at `/metrics`
- [Upgrading](https://github.com/lapilli-project/lapilli/wiki/Upgrading): which version changed the ledger, and going
  back

## And

- [When something goes wrong](https://github.com/lapilli-project/lapilli/wiki/When-something-goes-wrong): what an error or an odd
  number means, and what to do
- [What it doesn't do yet](https://github.com/lapilli-project/lapilli/wiki/What-it-doesn't-do-yet): the queries, states and timings a
  replay can't reproduce yet, and what it reads only in part
- The Helm chart: [charts/lapilli](https://github.com/lapilli-project/lapilli/blob/main/charts/lapilli/README.md)
- Scripts that copy in incidents, firings, tasks and earlier versions of the
  rules, open a pull request for an approved change, and run backtests in
  CI: [recipes](https://github.com/lapilli-project/lapilli/blob/main/recipes)
- How each part was designed: [design](https://github.com/lapilli-project/lapilli/blob/main/docs/design)

---

This page is copied from [docs/README.md](https://github.com/lapilli-project/lapilli/blob/main/docs/README.md), where it is changed: a pull request there changes it here.
