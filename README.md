# hirsel.ai/cron

Five-field cron schedules for Hirsel. The package is `hirsel.ai/cron@1`: pure Hirsel,
`authority: []`, and it depends on `std@1` only.

```hirsel
let spec = cron.parse("30 9 * * MON-FRI")?
if cron.matches(spec, civil) {
    // ...
}
let next = cron.next_after(spec, unix_secs) // Option[i64], UTC seconds
```

## Syntax

`cron.parse` reads five fields separated by spaces or tabs.

| Field | Values |
|---|---|
| Minute | 0–59 |
| Hour | 0–23 |
| Day of month | 1–31 |
| Month | 1–12 or Jan–Dec |
| Day of week | 0–7 or Sun–Sat. Both 0 and 7 mean Sunday. |

Each field accepts comma-separated entries, inclusive ascending ranges and
`*`. A positive `/step` selects entries starting from the beginning of a
range. A number followed by `/step` extends through the field maximum. Use
three-letter names in any ASCII case. The supported aliases are `@yearly`,
`@monthly`, `@weekly`, `@daily` and `@hourly`.

## Matching

`cron.matches` checks the containing civil minute. When neither day field
starts with `*`, either day field can match. When either starts with `*`,
both must match, including when the wildcard has a step. The month, hour and
minute always have to match.

`cron.next_after` uses UTC and returns the first matching minute boundary
strictly after the input. It skips disallowed months, hours and minutes with
bit scans. The Gregorian calendar repeats every 400 years, so the search tests
at most 4801 months and up to 31 dates per visited month. `None` means no
occurrence within the supported calendar or an input outside `std.time`'s
years 0–9999.

## Local time

The package holds no time zone data. For a schedule in local time, pass `matches` the
civil time at the offset in force. To search, call
`next_after(spec, t + offset) - offset`, with the offset in seconds. If the result is at
or after the next offset change, search again from one second before the change with the
new offset. A local minute that the clocks skip never runs, and one that they repeat
runs twice.

## Limits

The parser accepts up to 4096 bytes with no nesting. It returns `CronTooLong`
above that size or `CronSyntax` with a byte offset for malformed input.

## Laws

`laws.hirsel` checks `next_after` against UTC timestamps from croniter 6.0.0
(day-of-month OR day-of-week, leap days, impossible dates, field and year
rollovers, aliases), the Vixie rule for starred day fields with a step, and each
refusal. It also checks, over 400 seeded random schedules, that `next_after` returns a
minute that `matches` accepts with no accepted minute before it.

`robfig.hirsel` ports the 96 schedule rows of robfig/cron v3.0.1 `spec_test.go`. 61 are
searched: activations and next runs, with six-field specs whose seconds field is 0 run
as five fields. 27 of them are zoned, through both daylight-saving changes. 13 are
refused: upstream's invalid specs, and specs with `?`, which is not in the crontab
grammar. 22 are skipped: 14 Repeat (an earlier row with its zone written another way), 6
SecondsField (a seconds field other than 0) and 2 VixieStarStep (robfig ORs a `*/n` day
field with the other day field; Vixie cron, which the package follows, ANDs them).

`croniter.hirsel` ports the month-end, leap-year, day-field and daylight-saving cases of
croniter 6.0.0's `test_croniter.py`, and names what it leaves out. Zoned rows check
`matches` minute by minute and the `next_after` search above against the same answer.

## License

MIT. See [LICENSE](LICENSE). The robfig/cron and croniter rows are MIT; see [NOTICES.md](NOTICES.md).
