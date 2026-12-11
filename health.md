# Is the endpoint answering? (part 4)

Read these from **Serving > trainer-case-selection > Metrics**, with the time range set to cover your burst (cell 11 prints when it started and ended, in UTC: right after the burst, **Last 30 mins** covers it). Hover over a point to read its value. `calls.json`, written by cell 11, keeps your twenty calls and what came back.

The endpoint is shared and its charts may not show your broken calls: `calls.json` is the record of your own failures.

| Number | Value | Unit |
|---|---|---|
| Request rate (chart: Response rate) | 0.32 | per second |
| Error rate (chart: Response error rates; add the 4XX and 5XX lines) | 0.017 (4XX 0.017 + 5XX 0) | per second |
| Latency P50 (chart: Latency, p50) | 17.5 | ms |
| Latency P99 (chart: Latency, p99) | 39.6 | ms |

Read for the minute that holds my burst (cell 11: 2026-12-11 15:54:38 to 15:54:39 UTC; the metrics point stamped 15:55 UTC): 19 requests, 1 4XX, 0 5XX. The shared endpoint counts everyone's calls.

Failures I caused on purpose: 3 of my 20 calls. Call 4 used a wrong token (401), call 11 left out a required field (400), and call 17 had a timeout far too short (no answer in time). All three got "no score now".

Share of my unbroken calls that failed: 0% (0 of 17; cell 11 printed unbroken_failed_share 0.0)

Is the endpoint answering as it should, against the limits in README.md? Write yes or no after "Verdict:".

Verdict: yes

Why: 0% of my 17 unbroken calls failed, which is within the 15% limit. P99 latency was 39.6 ms, far under the 30,000 ms limit, and the chart showed no 5XX errors. The 4XX errors came from my own broken calls (a wrong token and a missing field), and call 17 timed out on my side. Those failures were caused by me, not by the endpoint, so they don't count against it.
