# An Adaptive IoT Recovery Agent with Few-Shot Selection of Graph and Non-Graph Models

**Po-Yen Hsu and Mu-Yen Chen**  
Department of Engineering Science, National Cheng Kung University, Tainan, Taiwan

## Supplementary materials

| PDF | Pages | Contents |
| --- | ---: | --- |
| [Part I — Supporting Studies and Methods](./main.pdf) | 18 | Study design, recovery algorithms, experiments, and references |
| [Part II — Detailed Tables and Replication Notes](./Part_II.pdf) | 34 | Tables S1–S56, Figures S1–S2, and Appendices A–C |

## Which service should recover first?

Two edge services fail, their demand counters stop updating, and only one checkpoint can move at a time. Restoring the busier service first can reduce the number of calls that wait for the second transfer. But how can a gateway tell which service is busier when its counters are missing?

The study examines when calls from neighboring services reveal more than local history and how an agent can use a few completed recovery decisions to choose between graph and non-graph models. It also tests whether a better recovery order leads to earlier verified replies once inference, transfer, and startup time are included.

## Part I · Supporting studies and methods

Start with **Figure 1 on page 2** for the four studies. **Figure 3 on page 5** shows why sharing a transfer link can reverse which service should go first.

| Question | Where to look in Part I |
| --- | --- |
| How do the decisions change when counters disappear? | Section III, pp. 2–5 · Figure 2 |
| How does the agent select a model and restore services? | Section IV, pp. 5–7 · Algorithms 1 and 2, pp. 8–9 |
| How do analytical and learned planners compare with complete telemetry? | Section V-B, pp. 9–10 · Table IV and Figure 5, p. 11 |
| When do graph relationships help on Alibaba call traces and PeMS traffic data? | Sections V-C and V-D, pp. 10–13 · Tables V–VII |
| How do transfer costs and cold starts affect client replies? | Sections V-E and V-F, pp. 10–14 · Figure 7 and Tables VIII–IX |
| When does choosing an expert change the outcome? | Section V-G and Section VI, pp. 13–17 · Figure 8 |

## Part II · Detailed results and replication notes

Start with **Table S48 on page S-28** for the comparison in Table V of the article. The study replays the same 807,090 service-pair decisions twice, once with current reports and once with reports delayed by one observation interval.

- **Panel A** reports rates at both ages. The History row serves as a control in both comparison families.
- **Panel B** groups policies that make the same delayed decisions as History on every pair. Their shared delayed rate is **24.457%**. The fresh gap shows how much the order changes deferred demand when current reports are available. In the equal mixture, the gap is half the fresh gap before rounding.

**Adaptive Agent (Ours)** had the lowest weighted deferral in the prespecified 50:50 mixture (**23.283%**) and tied for the lowest rate at each age separately. The mixed reduction was 0.767 percentage points versus fixed ImputeFormer and 0.119 points versus the graph model with history fallback. The comparison with the MLP using the same fallback remained inconclusive.

### Which clients met the 120 ms deadline?

The original process experiment and two follow-up replays answer different questions. They share trace data, so the follow-ups are exploratory.

| Article Table VI | Where to look | What happened |
| --- | --- | --- |
| A · Original process exits | Tables S51–S53, pp. S-31–S-32 | Adaptive Agent (Ours) and MLP with history chose the same order on all 46 case–age combinations. They missed 44 and 40 deadlines, respectively, out of 212 writes each. |
| B · Cases with different orders | Table S54, p. S-33 | With fresh reports, the policies disagreed on 794 of 55,832 eligible pairs. Across those 794 pairs the agent missed 120 fewer deadlines in 2,876 writes, although its median first reply took 7.43 ms longer. The 95% interval for the miss-rate difference included zero. |
| C · Sample including matching orders | Table S56, p. S-34 | The weighted miss rate was **23.467% for Adaptive Agent (Ours)**, 24.730% for fixed ImputeFormer and 23.481% for MLP with history. |

In panel C we ran all three policies on 960 sampled cases with an empty standby, two 256 KiB transfers paced at 60 ms each, and a 120 ms deadline. We sampled disagreements more often and weighted the results to reflect the original mix. Relative to fixed ImputeFormer, the agent reduced the estimated miss rate by **1.263 percentage points** (adjusted 95% interval 0.125 to 2.244). The difference from MLP with history was 0.015 points (−0.080 to 0.130). These are local measurements. The results do not establish a general latency advantage.

**Table S55 on p. S-33** separates startup time from the choice of model. Starting an empty worker before failure helped both policies. With the worker ready, each missed 116 of 636 writes across three transfer speeds.

| Question | Where to look in Part II |
| --- | --- |
| How were the original planning, ranking, and recovery experiments evaluated? | Tables S1–S22, pp. S-1–S-9 |
| How do directed attention and the history gate affect a decision? | Figures S1–S2 and Tables S24–S25, pp. S-10–S-11 |
| What changes under compound faults, missing reports, or unequal transfers? | Tables S26–S32, pp. S-12–S-14 |
| Which features and calibration procedures were used? | Appendix A and Table S33, pp. S-15–S-19 |
| How was the risk router trained and tested? | Appendix B and Tables S34–S47, pp. S-19–S-27 |
| How sensitive is Adaptive Agent (Ours) to the fraction of delayed reports? | Appendix C and Tables S48–S50, pp. S-28–S-30 |

## Interpreting the results

**Deferred calls** measure the demand assigned to the service restored second. **Deadline misses** count requests that do not receive a verified reply in time. Table V weights deferred demand. Table VI, panel C, uses sampling weights for measured replies. Their percentages have different denominators. A better ordering can reduce deferred calls while startup or scoring delays still cause clients to miss their deadlines.

## Which policy does each experiment test?

| Policy | Decision rule | Where it is evaluated |
| --- | --- | --- |
| **Binary agent** | Selects one expert for each of two context groups. For paired services, the groups depend on the gap between their historical demand totals. | Part I, Algorithm 2 and the historical comparisons. Part II, Tables S12–S22. |
| **Risk router** | Estimates loss for each expert on each pair. It keeps the MLP unless switching lowers estimated risk by more than 0.05. | Part II, Appendix B, Tables S34–S47. |
| **Adaptive Agent (Ours)** | Chooses the lowest-risk expert without a switching margin on fresh reports. With delayed reports, it uses local history. | Part II, Appendix C, Tables S48–S56. |

Table S48 compares all three policies. The binary agent with matched labels and **Adaptive Agent, no calibration** are separate controls. Numbered citations in Part II refer to the bibliography in Part I. The main article is separate from these two supplements.
