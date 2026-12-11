# Support Ticket Updates — calculation rules

The **Support Ticket Updates** page (`pages/support-ticket-updates/`) scores how fast the Product
Manager (PM) handles Halo support tickets escalated to him. This file is the plain-language
reference for how every number on it is calculated, and the record of who decided each rule and why.

The code is the source of truth. Each rule here names the place that implements it, so if the two
ever disagree, the code wins and this file needs fixing. The rules were decided by the PM, Frank
Tian, between 2026-09-30 and 2026-11-11.

## The four numbers

| | Number | Unit | Starts | Stops |
|---|---|---|---|---|
| PM1 | First response | hours | every entry into the PM queue | the PM's first response (see below) |
| PM2 | Requirement → development | days | the **last** entry into the queue before the stop | the first ClickUp **PRD** link the PM posts, or his Schedule Ticket if it comes first |
| PM3 | Requirement → Canny | days | the same | the first **Canny** post link the PM posts (new or existing post) |
| PM4 | Bug → development | days | the same | the PM's hand-off into development: a move to Lucas Chen or anyone in Development, or a ClickUp MB link he posts, whichever is first |

A "day" is 24 hours of working-day time (see [The clock](#the-clock)).

### What counts as a first response (PM1)

Any one of these, done by the PM:

- an email to the customer (`Email User` / `Email Update`);
- a move out of the queue together with a private note: a hand-off;
- a move to Glenn Bugtong (Product), which needs no note;
- **Schedule Ticket**: the request is decided and dated, so it no longer waits on him;
- resolving or closing the ticket himself.

A reply logged within 30 minutes of a move out counts, whichever of the two Halo logged first.

These are **not** a first response: Triage, a private note on its own, or a private note that only
posts a PRD or MB link. The customer receives nothing from any of them.

### Who "the PM" is

The PM's actions are those of `Frank Tian` and `product_zd@mspbots.ai`, which is his account since
July 2026. The queue is the Product department's PM queue. Code: `PM_ACCOUNTS`, `PM_QUEUE_PEOPLE`
in `service/lib/pm/actions.ts`.

## Entering the queue

Every clock starts at an **entry** into the PM queue. An entry is:

1. **A move into the queue** from anywhere else. A move the PM makes himself within 30 minutes
   after replying to the customer is filing, not an entry: the reply already happened.
2. **A reopen while the queue holds the ticket**, by anyone but the PM. Halo keeps the assignee
   when it closes a ticket, so a reopen hands it straight back. A reopen is any status change out
   of Closed or Resolved, whatever the action is called. A reopen within 30 minutes of a move in is
   the same entry. This applies to all four numbers.
3. **The customer answering (PM2–PM4 only).** The hold must have been set with the PM's reply,
   within 2 minutes of it, meaning he was waiting on the requester. When anyone but the PM releases
   that hold while the queue holds the ticket, the ticket is back with him. Holds set without a
   reply, such as Scheduled, do not count.

PM1 times every entry on its own: a ticket that comes back is answered again. PM2–PM4 time only the
round in which the request moved, from the last entry before the stop. Earlier rounds are already
covered by PM1.

Code: `queueEntries` in `service/lib/pm/metrics.ts`.

## The clock

- **Working days only, each 24 h, Asia/Shanghai.** Nights on a working day count. Weekends and CN
  public holidays do not. Official make-up workdays count, except where the PM's real schedule
  differed: 2026-10-07 was a working day and 2026-10-10 a day off. Code: `workdayMsBetween` and
  `clockStart` in `service/lib/pm/workTime.ts`, the calendar in `service/lib/pm/calendar.ts`.
- **Arrivals on a day off** are timed from 00:00 of the next working day. A ticket answered before
  that moment scores **0**, stays in the average, and is labelled. The week's detail also shows the
  average without those rows.
- **Holds:** PM1 leaves out time on SLA Hold, as Halo's own SLA does. PM2–PM4 do not, because the
  PM's own emails set holds on those tickets.
- **30-day rules count calendar days.**
  - A request out of the queue for more than 30 days in one stretch (`AWAY_DAYS`) is listed but kept
    out of every average.
  - A wait of more than 30 days **inside** the queue (`LONG_WAIT_DAYS`) counts in its week, but is
    left out of the benchmark. Time inside the queue is always the PM's time.

## Weeks

- Weeks run Monday to Sunday, labelled like `11-30 – 12-06`.
- A measurement belongs to the week its **stop** falls in, so a finished week never changes.
- **PM1 averages over tickets.** A ticket answered more than once in a week counts once, at the mean
  of that week's entries. A ticket with entries in different weeks counts in each of those weeks.
- **Every number opens the rows behind it.** Rows that are not counted are listed with the reason.
- **Waiting at week end:** tickets whose first-response clock is still running at the end of the
  week, aged to that moment, with time on hold left out. Tickets on hold are listed but not counted.
  For a past week, the list also shows the reply that eventually came, with "time to week end" and
  the total wait.

## Benchmarks and colours

- **Benchmark:** the previous natural quarter's average, held fixed for the whole quarter. A week
  belongs to the quarter its Monday falls in.
- **Left out of a benchmark:**
  - weeks with fewer than 3 working days (`MIN_WORKDAYS`);
  - the week in progress;
  - waits of more than 30 days in the queue.
- **Minimum samples:** a metric needs at least 10 samples (`MIN_SAMPLES`), otherwise it is shown as
  a trend only.
- **Colours:** green when the value is at or below the benchmark, yellow up to 1.25 × the benchmark
  (`YELLOW_FACTOR`), red above that. Values are compared at the one decimal the page shows.
- **Colour comes only from the benchmark.** Week-on-week changes, sparklines and the waiting row are
  shown but not judged.
- **Where the numbers come from:** the 2026 benchmarks are generated by
  `scripts/pm-history-baselines.ts --write` into `service/lib/pm/baselines.data.ts`, sample by sample.
  The benchmark card opens exactly those samples. From 2027-Q1 the benchmark is averaged
  automatically from the log.

Current lines, regenerated 2026-11-11:

| Quarter judged | From | PM1 | PM2 | PM3 | PM4 |
|---|---|---|---|---|---|
| 2026-Q4 | 2026-Q3 | 19.9 h (n 131) | 2.6 d (n 30) | 1.1 d (n 19) | 0.5 d (n 29) |
| 2026-Q3 | 2026-Q2 | 42.4 h (n 83) | 6.6 d | 1.3 d | 0.9 d |

Q2 samples count Frank Tian, Grace Guo, Micus Zhang and product_zd, who shared the queue then. Q3
and later count only the PM's accounts.

## Data

- **Live:** the Halo Actions dataset (setting `dataset.halo_actions`), which keeps about 14 days. The
  app copies reduced facts into its own event log, never note text: who, what, when, which queue.
- **History before the log:** `scripts/pm-history-import.ts` builds an import file from the ODS Halo
  Actions table (full history), loaded once through the page's **Import log** button.
- **Closures the log never saw** are looked up in the Halo tickets dataset
  (`dataset.halo_tickets`), so a ticket closed elsewhere stops counting as waiting.

## Decision log

| Date | Decision | Prompted by |
|---|---|---|
| 2026-09-30 | Three numbers (PM1–PM3). Triage is not a response. A link-only private note is not a response. | — |
| 2026-10-09 | A bug hand-off to Lucas or Development stops PM4: the MB link Lucas logs later is his time. Weeks labelled Mon–Sun. | — |
| 2026-10-14 | PM1 averages over tickets. Filing the ticket after replying is not an entry. | #22314, #51366 |
| 2026-10-14/15 | Benchmarks: the previous quarter, green ≤ line, yellow ≤ 1.25×. Q3 counts the PM only. | — |
| 2026-10-15 | Over 30 days away from the queue: out of every average. Over 30 days in the queue: counts in its week, out of the benchmark. | — |
| 2026-10-15 | PM1 leaves out time on hold. Customer emails do not pause PM2–PM4. | #51738 |
| 2026-10-19 | PM2–PM4 start at the **last** entry before the stop, not the first arrival. | #50481 |
| 2026-10-22 | The clock runs on the PM's working days, 24 h each. Day-off arrivals start the next working day. Replies before then score 0 and stay in the average. 10-07 worked, 10-10 off. | — |
| 2026-10-22 | A reopen in the queue is an entry, for all four numbers. | #49470 |
| 2026-10-22 | PM2 stops at Schedule Ticket if it comes before the PRD link in the same round. | #49914 |
| 2026-10-28 | Schedule Ticket ends a PM1 wait. #44719 (466.7 h) stays in the Q3 sample. | #41410 |
| 2026-10-28 | The PM's own Resolve/Close is a response. A reply beside a move counts. A move to Glenn needs no note. | #51384, #51292, #52287 |
| 2026-10-29 → 11-11 | One quarter scorecard in EOS style, coloured only by the benchmark. | — |
| 2026-11-11 | For PM2–PM4, the customer answering a hold the PM set with his reply is an entry. | #52872 |

Alternatives that were considered and rejected:

- pure clock time;
- weekends-only exclusion;
- timing PM2–PM4 from the first arrival;
- pausing PM2–PM4 while out of the queue or on hold;
- counting every hold release as an entry (this broke #49914);
- an activity-based calendar.

## Upkeep

- **Add the 2027 CN holidays to `service/lib/pm/calendar.ts` before 2027-01-01.** Until then, a 2027
  holiday counts as a working day.
- After changing a rule that affects history, regenerate the benchmarks with
  `NODE_USE_ENV_PROXY=1 pnpm exec tsx scripts/pm-history-baselines.ts --write`. Record the decision
  in the log above, and in the comment beside the code.
- **Still open:** whether a hand-off with a private note should count as a first response at all. The
  customer receives nothing.
