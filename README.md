# An Adaptive IoT Recovery Agent with Few-Shot Selection of Graph and Non-Graph Models

**Po-Yen Hsu and Mu-Yen Chen**  
Department of Engineering Science, National Cheng Kung University, Tainan, Taiwan

[**Read Supplementary Materials, Part I — Supporting Studies and Methods**](./main.pdf) · PDF · 18 pages

## Which service should recover first?

Two edge services fail, their demand counters stop updating, and only one checkpoint can move at a time. Restoring the busier service first can reduce the number of calls that wait for the second transfer. But how can a gateway tell which service is busier when its counters are missing?

The study examines when calls from neighboring services reveal more than local history and how an agent can use a few completed recovery decisions to choose between graph and non-graph models. It also tests whether a better recovery order leads to earlier verified replies once inference, transfer, and startup time are included.

## Reading guide

Start with **Figure 1 on page 2** for the four studies. **Figure 3 on page 5** shows why sharing a transfer link can reverse which service should go first.

| Question | Where to look in Part I |
| --- | --- |
| How do the decisions change when counters disappear? | Section III, pp. 2–5 · Figure 2 |
| How does the agent select a model and restore services? | Section IV, pp. 5–7 · Algorithms 1 and 2, pp. 8–9 |
| How do analytical and learned planners compare with complete telemetry? | Section V-B, pp. 9–10 · Table IV and Figure 5, p. 11 |
| When do graph relationships help on Alibaba call traces and PeMS traffic data? | Sections V-C and V-D, pp. 10–13 · Tables V–VII |
| How do transfer costs and cold starts affect client replies? | Sections V-E and V-F, pp. 10–14 · Figure 7 and Tables VIII–IX |
| When does choosing an expert change the outcome? | Section V-G and Section VI, pp. 13–17 · Figure 8 |

## Interpreting the results

**Deferred calls** measure the demand assigned to the service restored second. **Deadline misses** count requests that do not receive a verified reply in time. A better ordering can reduce deferred calls while startup or scoring delays still cause clients to miss their deadlines.

This repository contains **Part I**. Its historical comparisons use the original context-based selector. The main article reports the paired evaluation of the final age-aware agent. References to Tables S1–S53 and Appendices A–C point to a separate Part II. Neither the article nor Part II is included here.
