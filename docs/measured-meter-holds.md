# Measured: calls in flight held by the meter, and a meter out of reach

Found in a review on 2026-11-17, then measured before and after on this machine.

## Calls made at once

A grant read what was recorded; a call in flight had recorded nothing yet. So calls made at
once each passed a limit only some of them fit under.

- **Before, in one process** (the real meter and SQLite counters, 20 threads, each granting,
  waiting 50 ms as a call does, then recording): 20 questions granted under a limit of 3; 20
  model calls of 0.3 granted under a ceiling of 1.0, 6.0 spent.
- **After:** 3 questions granted, 3 counted; 3 model calls, 0.9 spent.
- **Live, on the server** (10 requests at once to read 40 characters aloud, a limit of 100 a
  day): before, all 10 were granted; after, 2 answered 200, 8 answered 429 with the person's own
  limit, 80 characters counted, and one more request alone was refused.

What holds now: a grant holds its estimate until it is recorded, released, or 10 minutes old;
reading, deciding and holding are one step. A call that fails releases at once at the model
call and at reading aloud (measured live: a reading the provider refused kept its characters
held); elsewhere the 10 minutes are the limit. The holds are this process's: several processes
need a counter that reserves, which the store's interface does not yet offer.

## A meter out of reach

- **Before:** a counter store that could not be opened raised its own error through the grant,
  the level, and the guard's own never-refused call, the one that reads a message of distress.
- **After:** a grant is refused as `MeterUnavailable` (a refusal, so every step-down applies);
  the level reads "stop", the guardian's own words, which cost nothing; the guard still reads,
  and a count that cannot be written is logged, never raised over an answer. At the route: 503
  with `"unavailable": "meter"`, said in the learner's language, never a 429, which would name a
  limit nobody reached. Live: 503 with the sentence, 0 traceback, the store's path never logged.

## The tests and this machine's library

A guardian test left the library as configured, read the live Neo4j named in `.env`, and failed
each time the instance was paused (2026-10-24, 2026-11-17). Every test now starts with a library
in memory; a live one is a test's own choice, behind its flag.

## Also seen, not changed here

Ten readings aloud at once: the first voice provider refused its key (401), and one request
failed with "the client has been closed" in the shared HTTP client. Both are for another change.

## Held by

`tests/shared/test_meter.py` (calls at once, holds, a failed call, a meter out of reach, the
route), `tests/shared/test_live.py`, `tests/shared/test_pages.py`, `tests/shared/test_architecture.py`,
and 17 mutants in `scripts/mutate.py`.
