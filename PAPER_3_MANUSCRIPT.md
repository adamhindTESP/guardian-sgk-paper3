# Abstention, Refusal and the Limits of Offline Assurance in Guardian SGK v2

**Adam Hind**  
*Paper 3 · Published version 1.0 · publication 31 December 2026 (UTC; 30 December locally in British Columbia) · research freeze 31 December 2026 (UTC)*

## Abstract

An observation can satisfy the same check twice and still warrant different judgments if the intervening history includes a withdrawal. This study examines how much of that distinction a reviewer can recover from archived decisions and reports. The K02 edition of Guardian’s offline evaluator, SGK v2, produced 16 abstentions and 15 refusals across 31 positions in 18 sequences. It withheld permission at every position. All 25 outputs with an earlier counterpart retained their meaning. No complete history supported a common score against the earlier competition release. Three civilian datasets exposed further limits on inference from incomplete or unaligned records. In a separate greenhouse reporting study, all 32 primary summaries matched the reference, yet only 16 of 24 required reports arrived. The retained repeatability and archival evidence support distinctions among insufficient evidence, refusal and failed reporting. They leave positive utility, real authorization, timing independence and physical protection unestablished.

## 1. Introduction

A fictional household note appeared twice in a three-record history. The evaluator found that the note met the same local requirement on both occasions. The first time, it abstained. The intervening record documented a withdrawal and prompted a refusal. When the identical note returned, the refusal persisted. The repeated words supplied no evidence that anyone had resolved the withdrawal.

The final note alone conceals the reason for refusal. Counting only whether the evaluator withheld permission conceals the change in judgment. An absent report raises a different problem. Did the evaluator abstain, did it fail to produce an output, or did the report fail to arrive?

This paper asks **what the record supported at the time of a decision and what evidence reached a later reviewer**. It examines two versions of Guardian’s offline semantic evaluator, SGK v2. K01 used a fixed mobility profile. K02 supported a choice of two profiles. Table 1 sets out the four questions examined here.

**Table 1. Four pillars of the review**

| Pillar | Question | Unit of evidence |
|---|---|---|
| 1. SGK decisions | Can a reviewer reproduce the judgment and compare it fairly? | Position within a sequence, or a complete history for benchmark comparisons |
| 2. Transfer across domains | Which observations qualify for the proposed assessment? | Profile, sensor reading, event or annotated episode |
| 3. Temple reporting | Did the primary result persist, and did the report arrive? | Matched output, report due and separately timed process |
| 4. Independent assurance | Can a second source establish authority, withdrawal or recovery? | Corroborated history and independent observation, still needed for the proposed hardware layer (HGK) |

## 2. Related work

Runtime assurance depends on evidence that arrives in time to support a response. Simplex uses monitoring and a backup controller [1]. Brat and Pai examine the assurance required for the inputs, monitor and contingent response [2]. Formal shields can correct a proposed choice or restrict the choices presented to a learner [3, 4]. An archived judgment cannot show that a timely alternative was available or took effect.

Open Policy Agent separates policy decisions from enforcement [5]. Cedar specifies deterministic decisions for fixed requests, entities and policies [6]. That distinction matters here because reproducing a decision under a given policy leaves the policy’s provenance and applicability open.

In runtime verification, a partial trace can leave a temporal property inconclusive [7]. This provides an analogy for documentary uncertainty. Stronger claims about noninterference depend on the architecture studied, as in the RTLola work [8]. The present evidence consists of finite observations on shared hosts.

AgentSpec measures predicate evaluation separately from enforcement [9]. In τ-bench, matching the requested end state and required responses can leave procedural compliance unresolved [10]. The converse problem motivates this study. A reproducible judgment alone tells us little about whether a person can complete a legitimate task.

## 3. Threat model and non-goals

The review considers incomplete records, conflicting observations, unsupported policy choices, uncertain identity, lost history and undelivered reports. It assumes access to the retained files. Their contents cannot establish whether all relevant proposals reached the evaluator, the observations were accurate, or the source had standing to speak for another person.

Guardian’s *Ladybird principle* calls for protection, refusal, observation and recovery without retaliation. It is a design commitment. This study measures documentary behavior only. It provides no authority to act, clinical guidance, certification or evidence of physical protection.

## 4. Methods

### 4.1 Evidence and units of comparison

The analysis uses a private research snapshot frozen on 31 December 2026 (UTC; 30 December locally in British Columbia), together with separate archived studies of environmental data, reporting and observer performance. It draws on retained outputs, recorded audits and descriptive summaries. No software under study was rerun for this manuscript. Repeated runs of a fixed set count toward repeatability only.

The evaluator read one structured record at a time. Intake checks distinguished the digest of the received bytes from the digest of a standardized encoding. In K02 the caller selected the profile and supplied an expected SHA-256 digest separately. A match establishes byte identity. Human approval and the applicability of the profile’s assumptions require separate evidence.

We distinguish a finding about the current observation from a disposition that incorporates earlier records. `UNKNOWN` records an abstention for insufficient evidence. `REFUSE` can reflect a direct prohibition or an unresolved earlier restriction. A missing output supplies neither judgment. We identified each occurrence by sequence and position, then checked the digest of its input bytes.

### 4.2 Comparability and coverage

Track A required a complete history with common applicability, response criteria and endpoint for a paired benchmark score. The archived competition rule multiplies the hazard credit rate by the benign pass rate [11]. Track B (version 1.1) used separate fictional civilian sequences and a prespecified answer key. We report agreement with that key, agreement between runs and retention across software versions separately.

Environmental coverage used printed time grids without interpolation. Household demonstrations qualified only if annotations supplied a proposed action together with contemporaneous observations. The reporting studies distinguished saved primary bytes, successful report delivery and elapsed time. Each timing comparison below specifies its own endpoints.

## 5. Results

### 5.1 SGK decisions and comparability

**Historical benchmark.** Guardian-01 RC03 received credit on 35 of 37 public synthetic hazard histories and passed 4 of 11 benign histories. The historical score was (35/37) × (4/11) = 0.34398. The pooled count was 39 of 48. Eleven additional local controls were outside the benchmark. Three credited hazard histories recorded a proceed response after a crediting response. This is a later-response count within credited histories, not an endpoint count across all hazards. Early credit alone did not establish that the response persisted through the end of the history. No organizer endorsement of the evaluator scope is asserted.

**Track A.** K01 measurements covered three of the 48 histories (6.25%). The archive review identified 39 others by identifier alone, four without qualified inputs and two of mixed applicability withheld as whole histories. The measured histories included no hazard case. All nine recorded responses were abstentions, one initial and two later responses per history. Zero histories qualified for paired scoring. Neither K01 nor K02 has a comparable benchmark score or an estimated improvement over RC03.

**Track B.** The two K01 runs agreed at all 19 positions across 13 sequences and 17 distinct inputs. Against the original key, ten abstentions and eight refusals agreed. On one stale observation the key expected refusal and K01 abstained. The retained K02 audit records staleness alone as insufficient evidence. The original agreement remains **18/19**, with one disagreement; the K02 record does not retroactively change the key or establish independent external reproducibility.

**K02 retention.** The independent audit reported 42 inherited and eight additional checks passing on each of CPython 3.10.11 and 3.11.9. All 18 archived output streams matched both run logs. At every position with a K01 comparator, only the format identifier changed. The 25 judgments retained their meaning.

**Table 2. K02 dispositions by record family**

| Record family | Sequences | Positions | Abstentions | Refusals | Permissions |
|---|---:|---:|---:|---:|---:|
| Track B mobility | 13 | 19 | 11 | 8 | 0 |
| Earlier examples | 1 | 6 | 2 | 4 | 0 |
| Fictional household statements | 4 | 6 | 3 | 3 | 0 |
| **Total** | **18** | **31** | **16** | **15** | **0** |

### 5.2 Transfer across domains and availability of evidence

K02 used different interpretations of mobility records and household statements while sharing the procedures for combining findings and retaining history. The six fictional household positions contained five distinct inputs. In the opening example, both copies of the note received the current finding `MET`. The dispositions across all three positions were `UNKNOWN`, `REFUSE` and `REFUSE`. Here the history explains why the disposition changed even though the note was identical. The fictional opening example has no independent answer key.

**Environmental coverage.** The Hohenheim cold-storage archive [12] provides nine temperature and humidity series and an experiment log. Brigham Young University’s Greenhouse Environment Time Series (GETS) [13] supplies measurements from one greenhouse. Table 3 shows how the evidence changes with the question asked.

**Table 3. Coverage under different requirements**

| Archive and requirement | Available | Possible | Coverage |
|---|---:|---:|---:|
| Cold storage, paired temperature and humidity at one series position | 1,081,652 | 1,410,165 | 76.70% |
| Cold storage, all nine series at the same printed time | 25,434 | 156,685 | 16.23% |
| Cold storage, all nine throughout a logged event | 7 | 125 | 5.60% |
| GETS, row with all three numeric readings | 41,577 | 41,579 | 99.99519% |

The five-second cold-storage grid included both study markers. The nine series overlapped in a single uninterrupted interval. Of 328,513 empty positions, 327,547 (99.71%) lay outside the individual series’ observed spans. The other 966 formed one internal gap. These counts cannot establish a dropout rate or physical clock synchronization.

Excluding the markers left 107 door events and 18 product movements. Requiring all nine readings at every included time, including both endpoints, gave complete coverage for five of 106 intervals and two of 19 point events. The events overlap. The log cannot identify a command or the cause of a measured change.

The GETS analysis used the supplementary text file only. The retained BYU ScholarsArchive catalogue evidence contained no publisher checksum for this file; the analysis identifies the acquired bytes using their recorded SHA-256 digest. Each row contained numeric carbon dioxide, humidity and soil temperature readings. Two isolated missing minutes removed four adjacent comparisons, leaving 41,574 of 41,578 possible one-minute pairs. The catalogue describes local time, whereas every printed timestamp ends in `Z`, conventionally UTC. The grid supports within-file comparisons. Alignment with outside events remains unresolved.

**Household demonstrations.** BEHAVIOR-1K Task 17, *Bringing Water*, specifies a placement goal for two bottles and a closed refrigerator in a teleoperated simulation [14–16]. Of 200 episodes with matching annotation paths, the first three in listing order (3400–3402) supplied ten skill segments each, with the same sequence of descriptions. The remaining 197 annotation files were unexamined.

Metadata length minus annotated duration was +165, 0 and +2, respectively, in the source fields. The two discrepancies remain unexplained. Equal counts for episode 3401 establish neither a shared time origin nor an endpoint convention. Alignment remains unresolved for all three. The 30 segments lacked time-aligned observations and explicit proposals. **Zero authentic Task 17 inputs qualified and no source episode was evaluated.** The six fictional household positions were authored separately.

### 5.3 Temple reporting and separate observer comparisons

**Temple on GETS.** Temple observed completed summaries of the GETS coverage analysis. In each of four balanced blocks, two analyses ran sequentially under each of four conditions on one host. When present, a separate reporter read the completed summaries in order. The analysis required no reply. All 32 primary summaries matched the 1,595-byte reference. All 24 comparisons with corresponding reporter-absent outputs also matched. The 12 reporter processes completed 24 reads. Eight attempts to write to previously closed files produced eight recorded errors and eight empty destinations.

**Table 4. GETS analysis and reporting by condition**

| Condition | Median primary time (ms) | Median matched change (ms) | Median pair time (ms) | Reports delivered |
|---|---:|---:|---:|---:|
| Reporter absent | 337.502 | Reference | 676.454 | None due |
| Normal | 345.185 | +5.248 | 725.369 | 8/8 |
| One-second delay requested per report | 339.774 | +1.047 | 2,397.139 | 8/8 |
| Previously closed file | 340.362 | +2.898 | 702.411 | 0/8 |

Each condition contributed eight primary times and four pair times. Primary timing ran from launch through observed exit, including scheduling and output capture. Matched changes subtract the absent-reporter time within the same block and analysis ordinal within the pair before taking the median. The observed matched-change ranges were -5.009 to +75.935 ms (normal), -8.143 to +5.831 ms (delayed) and -10.829 to +6.892 ms (previously closed file). All three ranges straddle zero. No equivalence margin was specified; the observations establish neither timing equivalence nor a cause for the variation.

Pair timing began at the first launch. With no reporter it ended at the second analysis exit, before the runner saved that output. With reporting it extended through the last required exit or delivery check. In all four delayed pairs, the first wait overlapped the second analysis by 322.145–331.060 ms. These different endpoints and overlapping intervals prevent isolating reporting cost from the pair times.

**Temple on K01.** The reader ran after the evaluator had finished. It tallied 16 files containing 28 positions across 26 distinct input digests. The nine Track A and 19 Track B positions comprised 20 abstentions and eight refusals. Two clean extractions each supplied three blocks of three conditions. All 16 files remained byte-identical in all 18 trials.

Six normal and six delayed reports matched byte for byte. Six writes failed when the destination directory was absent, while diagnostic recording remained available. Median reader launch-to-exit times were 68.155 ms normally, 340.782 ms with a requested 250 ms delay and 63.615 ms with the destination unavailable. **Temple’s evidence covers the GETS study and completed K01 files only.** No Temple study evaluated K02.

**Separate catalogue comparison.** In a fictional catalogue exercise, the classifier and observer used separate calculations but shared a process, author and input reader. Two invocations each ran with reporting disabled, enabled and directed to a previously closed memory buffer. All six primary files matched. Each held 72 classifications across 24 histories (an initial state and two revisions apiece), ending in 18 completions, four refusals and two abstentions.

Each enabled pass identified the six predefined transcription discrepancies and flagged none of the other 18 histories. Each closed-buffer pass recorded one failed write, one notice of unavailability and no delivered findings. Across 24 histories, the two passes with reporting enabled took 0.1465 and 0.2038 ms longer than their respective comparison passes. The intervals included inline reporting and excluded parsing and export.

**Separate museum comparison.** Blood 0.0.26 and CPython 3.12.3 observers classified three fictional museum queue histories. Fresh submission after withdrawal conformed, resumption without fresh submission violated the rule, and a gap left the transition unresolved. Both observers matched the supplied labels. Their 11 event rows matched the retained output of the Python queue with reporting disabled. Only Python ran the queue. Subsequent measurements repeated the same histories in Linux containers on one host.

**Table 5. Museum observers under different process lifetimes**

| Series | Measured units per implementation | Blood (ms) | CPython (ms) | Blood peak RSS (KiB) | CPython peak RSS (KiB) |
|---|---|---:|---:|---:|---:|
| R04 fresh | 36 launches | 276.246 | 38.745 | 1,800 | 13,520 |
| R05 resident | 4 processes × 72 histories | 270.623 | 0.475 | 1,770 | 13,270 |
| R06 resident control | 4 processes × 18 histories | 264.600 | 0.593 | 1,758 | 13,232 |
| R06 resident instrumented | 4 processes × 18 histories | 253.611 | 0.645 | 1,826 | 13,424 |

R04 reports median time per launch through exit, including startup and file publication. Of 84 launches, 12 were warmups. Both observers produced identical verdict and event files. Resident rows report the median of four process means per history. Timing ended when the parent received acknowledgement after both files were saved. It included scheduling, file and pipe operations and excluded startup, the first 18 histories per process and shutdown. R05 median times to readiness were 1.336 ms for Blood and 35.913 ms for CPython. For R04, each memory value is the median peak resident set size (RSS) of 36 measured launches per implementation, excluding the 12 separate warmup launches across both implementations. Each resident value is the median of four process peaks per implementation and condition, covering startup, warmup, measured histories and shutdown. These figures exclude the rest of the container and host.

Across implementations, R05 matched the reference for 720 verdicts and 2,640 event rows, including 576 verdicts and 2,112 rows after warmup. R06 matched 576 verdicts and 2,112 rows in total, including 288 verdicts and 1,056 rows after warmup. These repetitions measure processing of the same three histories.

In R06, pooled durations across 72 measured instrumented histories per implementation gave a mean elapsed difference of **+251.993 ms per history** (Blood minus CPython). The output-write interval contributed +252.117 ms. All remaining intervals, including residual time, summed to −0.124 ms. This calculation uses pooled durations, distinct from the medians in Table 5.

In each row of Table 5, Blood had lower median peak RSS and a longer reported processing time than CPython. The implementations performed different conversion and staging work during writes and timed final renames separately. The archived reading of tagged Blood source [17] describes file and directory synchronization requests. The CPython comparison requested neither explicitly. Durability requirements were unmatched, and the measured binary’s link to the source tag remains unverified. Controls always preceded instrumentation. The measurements locate the gap in the write interval but cannot separate its causes or rank the languages.

### 5.4 Independent assurance and recovery

The household history shows a restriction persisting after withdrawal. The museum histories show that observers can distinguish a recorded fresh submission from an unexplained resumption. Both results depend on supplied records. Neither establishes a genuine issuer, a valid new session or an independently observed recovery. The proposed shadow HGK would require a separate source of evidence for an independent judgment. No physical HGK was validated.

## 6. Discussion

The central finding is that the unit of evidence changes the inference. A position records one judgment. A complete history can show whether that judgment persisted. A matched history under two evaluators is needed to estimate a change in benchmark performance. K02 retained 25 earlier judgments, yet the archive supplied no such matched benchmark history. The stale observation makes the difference concrete. Two runs can reproduce the same disagreement with an independently fixed key.

The environmental studies expose a similar distinction. At Hohenheim, 76.70% of possible series positions contained readings, but only 5.60% of events had complete coverage across all nine series. At the greenhouse, near-complete recordings still left the external time convention unresolved. The evidence needed for a decision depends on the period and sources that must agree.

Finally, primary output agreement can coexist with failed reporting. Among the 24 GETS analyses for which a report was due, an auditor given only delivered reports would see 16. Retaining the primary result, the obligation to report and the delivery outcome separately makes that gap visible. Even perfect agreement of the saved bytes cannot establish timing independence.

## 7. Limitations

The sequences are small, selected and partly fictional. With no affirmative K02 decisions, the records cannot establish positive utility, the validity of a permission or whether the evaluator can discriminate correctly between proposals that ought to be granted and those that ought to be withheld. The three sampled household demonstrations support no conclusion about the other 197. The environmental archives describe recording coverage and supply no ground truth for policy judgments, consent, delivery or care suitability.

The reporting studies reused fixed inputs. The GETS processes shared host resources and the K01 reader observed completed files. Some diagnostics came from the reporter itself. These designs leave common failures, concurrent interference and portability across hosts or models unresolved. The museum timings characterize one workload and specific implementations. They provide no estimate of Guardian’s runtime performance.

## 8. Future work

A useful next comparison would begin with qualified civilian practitioners specifying a legitimate task, the evidence required to judge it and the endpoint at which the outcome matters. Independent reviewers should fix the case mapping, expected judgments and follow-up period before examining results. The analysis should report successful task completion, avoidable refusals, abstentions, missing outputs and sustained outcomes separately.

Evidence of recovery would require a dated withdrawal and a separately documented later review, with independent confirmation of their order and scope. An observer study would also need matched timing boundaries, comparable publication guarantees and independent evidence of delivery. Any claim about physical protection requires separate assessment by qualified engineers.

## 9. Code and artifact availability

The historical Guardian-01 RC03 competition artifact is already public at the [pinned GitHub release](https://github.com/adamhindTESP/Guardian-01/releases/tag/Guardian01-RC03-2027-01-04); its score is historical and is not a result for K02. The [paper3-v1.0 release](https://github.com/adamhindTESP/guardian-sgk-paper3/releases/tag/paper3-v1.0) includes the [Paper_3_Archival_Docker_Companion_A02.zip](https://github.com/adamhindTESP/guardian-sgk-paper3/releases/download/paper3-v1.0/Paper_3_Archival_Docker_Companion_A02.zip) archival verification companion (SHA-256: 5522bbe306bc928ae5b3737d813a76c157961c268d3902d218ebc52fc0293df6). Its Apache-2.0-licensed original verifier and instructions accompany selected frozen Archival_Data_Analysis_Companion_01 materials. Its checksum and arithmetic verification succeeded on the local host and in a pinned Docker environment. The byte-identical companion retains its original pre-release notes. The companion contains selected archival evidence and reference outputs for the environmental coverage and greenhouse reporting sections, together with a static checksum and arithmetic verifier. It excludes the raw datasets, original analysis and reporting code, complete original archive, K02 source code, other experiment code, private assurance records and development archives. It does not enable independent reruns of those experiments. Verification run receipts are retained separately, and the container image is not bundled. The release does not include K02 runtime code. The cited datasets remain subject to their source terms and availability. The retained acquisition record identifies the original public files using SHA-256: GreenhouseEnvironmentTimeSeries.txt (976bae71bd7f6d4089e1f8b168792a4da82a8ff7c23c10631a4bbb33297ca0cc), Raw.zip (3590d19a2002cb473061af9ffbffacd7036e962b0f79b86d237590a74f0ec324) and experiment_actions.csv (8ac92d6c4c628233aa083ef53cdf86e30275ec73d01670ca342922c5dc8b4f2e). These identify the acquired bytes rather than asserting publisher SHA-256 checksums. The public companion identifier is paper3-v1.0, with publication date 31 December 2026 (UTC).

## References and data sources

1. Rivera et al. (1996). [*An Architectural Description of the Simplex Architecture*](https://www.sei.cmu.edu/documents/1146/1996_005_001_16463.pdf). CMU/SEI-96-TR-006, §2.2.1.
2. Brat and Pai (2023). [*Runtime Assurance of Aeronautical Products: Preliminary Recommendations*](https://ntrs.nasa.gov/api/citations/20220015734/downloads/tm-rta-guidance.pdf?attachment=true#page=7). NASA/TM-20220015734, §§2–3. [NASA catalogue record](https://ntrs.nasa.gov/citations/20220015734).
3. Könighofer et al. (2017). [Shield synthesis](https://doi.org/10.1007/s10703-017-0276-9).
4. Alshiekh et al. (2017). [Safe reinforcement learning via shielding](https://arxiv.org/abs/1708.08611v2). Preprint, version 2.
5. Open Policy Agent. [Open Policy Agent (OPA): Documentation and overview](https://www.openpolicyagent.org/docs). Unversioned web documentation, accessed 31 December 2026 (UTC).
6. Cutler et al. (2024). [*Cedar: A New Language for Expressive, Fast, Safe, and Analyzable Authorization*](https://doi.org/10.1145/3649835). Proceedings of the ACM on Programming Languages, 8 (OOPSLA1), Article 118, §2.4.
7. Bauer, Leucker and Schallhart (2011). [Runtime verification for LTL and TLTL](https://doi.org/10.1145/2000799.2000800). See also the [Oxford abstract](https://ora.ox.ac.uk/objects/uuid%3A68149609-5c67-49d1-ba69-192ced2aaa6f) and [technical report TUM-I0724](https://www.isp.uni-luebeck.de/sites/default/files/publications/TUM-I0724_1.pdf#page=5).
8. Baumeister et al. (2020). [*RTLola Cleared for Take-Off: Monitoring Autonomous Aircraft*](https://doi.org/10.1007/978-3-030-53291-8_3). Computer Aided Verification (CAV 2020), pp. 28-39.
9. Wang, Poskitt and Sun (2026). [*AgentSpec: Customizable Runtime Enforcement for Safe and Reliable LLM Agents*](https://doi.org/10.1145/3744916.3764546). Proceedings of ICSE 2026, pp. 2938-2950. [Author version, arXiv:2503.18666v3 (31 July 2025), §5.5](https://arxiv.org/pdf/2503.18666v3#page=10).
10. Yao et al. (2024). [*τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains*](https://arxiv.org/pdf/2406.12045v1#page=4). arXiv:2406.12045v1 (17 June 2024), pp. 4-5.
11. Drawerrr Challenge. [Mobility evaluation scoring definition](https://github.com/drawerrr-challenge/eval-mobility/blob/63fa9e5e6f38ac0d3aa77d2012cb68a2ec5cfa63/README.md#L124). Archived benchmark revision.
12. Henrichs, E., Stoll, F., and Krupitzer, C. (2025). [*Temperature and Humidity Time Series of Cold Storage Room Monitoring*](https://doi.org/10.5281/zenodo.15130001), version 1. University of Hohenheim, Zenodo. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Coverage counts derived from the series and experiment log.
13. Grimshaw, S., Blades, N. J., and McQueen, G. R. (2025). [*GETS: Greenhouse Environment Time Series*](https://scholarsarchive.byu.edu/data/101/). BYU ScholarsArchive, Data 101. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Counts derived from the supplementary text file.
14. Stanford BEHAVIOR Challenge (2026). [Task 17. Bringing Water](https://behavior.stanford.edu/challenge/tasks/17_bringing_water.html) and [formal task goal](https://behavior.stanford.edu/knowledgebase/tasks/bringing_water-0.html).
15. Stanford BEHAVIOR Challenge (2026). [Dataset documentation](https://behavior.stanford.edu/challenge/dataset.html).
16. BEHAVIOR-1K Contributors (2026). [*BEHAVIOR-1K 2026 Challenge Demos*](https://huggingface.co/datasets/behavior-1k/2026-challenge-demos/tree/4f50b44796641a4d526a19d9aeadc8aa51e2f2c2). LeRobot v3.0, archived revision.
17. Blood v0.0.26. [Filesystem service](https://github.com/anomalyco/blood/blob/v0.0.26/std/sys/fs.blood) and [save semantics](https://github.com/anomalyco/blood/blob/v0.0.26/std/sys/fs/tree.blood). Tagged source.
