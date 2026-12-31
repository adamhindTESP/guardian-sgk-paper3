# Guardian SGK v2 | Paper 3

**Abstention, Refusal and the Limits of Offline Assurance in Guardian SGK v2**  
Adam Hind | version 1.0 | 31 December 2026 (UTC)

Read the [manuscript](PAPER_3_MANUSCRIPT.md) or view the [paper3-v1.0 release](https://github.com/adamhindTESP/guardian-sgk-paper3/releases/tag/paper3-v1.0). This research paper studies the limits of archived semantic judgments, environmental observation coverage, and reporting evidence. It is not a hardware qualification or a demonstrated deployment. No peer-review claim is made.

## Archival verification companion

Download [Paper_3_Archival_Docker_Companion_A02.zip](https://github.com/adamhindTESP/guardian-sgk-paper3/releases/download/paper3-v1.0/Paper_3_Archival_Docker_Companion_A02.zip). The companion verifies selected retained archival evidence for Hohenheim cold storage and BYU GETS greenhouse reporting. It is not the Guardian K02 runtime, does not include original analysis and reporting code or raw datasets, and does not reproduce the original experiments. It establishes no real-world safety or timing independence.

SHA-256: 5522bbe306bc928ae5b3737d813a76c157961c268d3902d218ebc52fc0293df6

1. Compare the downloaded ZIP SHA-256 with the value above.
2. Extract the ZIP into a fresh local directory and open its included README.
3. From the extracted directory, run the documented CPython verifier: **python -I -B -S verify.py**. Its PASS result means the selected manifest, arithmetic and evidence checks passed. The README also specifies an offline verification command using a pinned Linux/amd64 Python container; the image is not included and fresh registry retrieval has not been tested.

The original verifier and companion instructions are licensed under Apache-2.0; the archived evidence and dataset sources retain their individual terms and attributions. The manuscript is not included in that code licence. The original RC03 competition release remains separate and unchanged.
