VERIFY: RESOLVED
Verifier: lane 7 code A, 2026-11-05T07:02Z. STATE gated_ok (fb-l7a-a1-0638), snapshot fc1fc6c232 (commit fc1fc6c). Tree WORK_ROOT<PATH_TO_DATA>/figshare_22540213/bids; config nirx_marker_pairs (readers.py read_nirx: consecutive same-code hdr markers -> one event, duration = end - start; raises if the table is not made of pairs).
P1-1 RESOLVED sub-01 run-1 events.tsv: 4 rows, code 2 at 30.464 s duration 10.24, code 1 at 70.4 s 9.984, code 4 at 110.336 s 9.984, code 8 at 150.528 s 9.728 (was 8 rows with duration n/a); 72 events.tsv, 288 events = gate expected 288 (4 per run); events_note rewritten (the interim "both markers are written as events" text is gone).

--- previous ---
VERIFY: UNRESOLVED
P1-1 UNRESOLVED sub-01/nirs/sub-01_task-unknown_run-1_events.tsv still has 8 rows with duration n/a: code 2 at 30.464 and 40.704, code 1 at 70.4 and 80.384, etc. (start/end markers of each block written as two trials). Only the review's interim events_note was applied (configs/figshare_22540213.json). Fix: converter change in readers.py NIRx hdr marker parsing (~236-248 of the reviewed snapshot): when the hdr marker table consists of consecutive same-code pairs and the .evt holds only the first of each pair, write one event per pair (onset = first marker, duration = second - first, end kept e.g. as `offset_sample`), with the gate's expected count following the same rule; or add a config switch `nirx_events: "evt"` and set it here. Then re-convert and drop the interim events_note.

Gate: last STATE gated_ok (2026-11-05T04:11:50Z), snapshot 73d18a11e3.
Subject labels: sub-01..sub-18 (plain digit codes from S1..S18), not name-like.
