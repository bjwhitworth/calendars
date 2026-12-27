# Project handoff

## Purpose

This repository publishes downloadable iCalendar files for school term dates.

## Haringey calendar

- File: `haringey_term_dates/haringey_term_dates.ics`
- Scope: Haringey primary-school term and holiday dates, with St Michael's C of E Primary School, Highgate/North Hill inset days included where published.
- iCalendar convention: all events are all-day events; `DTEND` is exclusive, so an inclusive holiday ending on Friday uses the following Saturday as `DTEND`.

## Sources and findings

- Official council term dates: https://haringey.gov.uk/schools-learning/schools/school-term-dates
- The official 2027/28 page and linked PDF were used for the 2027/28 council dates.
- The local reference PDF `resources/26-27/St Michael's Term Dates 2026-27.pdf` identifies the school as St Michael's C of E Primary Highgate and lists 2026/27 inset days:
  - 2 September 2026
  - 23 October 2026
  - 4 January 2027
  - 28 May 2027
  - 7 June 2027
- Haringey states that each school sets its own five teacher-availability/inset dates. No published 2027/28 St Michael's inset dates were found, so they should not be guessed.

## Recent work

The 2027/28 Haringey council dates were added to the ICS and pushed in commit `3868bd3` (`Add Haringey 2027/28 term dates`). The existing 2026/27 St Michael's inset entries were already present. Commit `3c11ea9` (`Fix 2027 summer holiday range`) corrected the 2027 summer holiday to run from 23 July through 31 August, with the next term beginning on 1 September.

## Future update checklist

1. Check the official Haringey term-date page for revised council dates.
2. Check St Michael's own published calendar/PDF for the next five inset days.
3. Add school-specific inset events only when sourced; preserve the exclusive `DTEND` convention.
4. Validate the ICS structure and review `git diff --check` before committing.
