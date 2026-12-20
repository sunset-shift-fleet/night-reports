# Night reports

Each night [Sunset Shift](https://github.com/Prashant-thakur77/sunset-shift) works through the
repositories in `sunset-shift-fleet`, one module at a time, and merges only what its checks accept.
At sunrise its Clerk opens one issue here: [the morning reports](https://github.com/sunset-shift-fleet/night-reports/issues?q=label%3Amorning-report).

Each issue is titled `Morning report: <night>` and carries the label `morning-report`. It says what
needs a person first, what merged and which checks it passed, what the checks refused and why, what
went wrong, and what the night cost.

The issue is written by the crew, not by hand, through the same journal as every other write it
makes: a crew stopped and started again finds the issue it already opened instead of opening a
second one. The report leaves out code from the migrated repositories and local paths; the full
version with diffs stays in the night's `runs/<night>/report.html`.
