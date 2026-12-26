<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zonghuanfei/zonghuanfei/main/assets/profile-dark.svg">
  <img src="https://raw.githubusercontent.com/zonghuanfei/zonghuanfei/main/assets/profile-light.svg" alt="Huanfei Zong · 宗焕斐 | Shanghai Jiao Tong University | Artificial intelligence and efficient LLM inference" width="100%">
</picture>

<p align="right"><a href="https://github.com/zonghuanfei/zonghuanfei/blob/main/README.zh-CN.md">中文主页</a></p>

I'm **Huanfei Zong (宗焕斐)**, a student in the professional master's program at **Shanghai Jiao Tong University**. My advisor is [Prof. Chengliang Liu](https://me.sjtu.edu.cn/en/FullTimeTeacher/liuchengliang.html) in the [School of Mechanical Engineering](https://me.sjtu.edu.cn/en/). I completed my undergraduate studies at the [School of Mechanical Science and Engineering](https://mse.hust.edu.cn/), Huazhong University of Science and Technology.

I work on efficient inference for large language models. **When a model explores several continuations of the same prompt, how much computation can those branches share?** That question led me to study speculative decoding, beam search and recurrent state compression.

## Selected research

**Conditional Path Allocation for Multi-Draft Speculative Decoding**<br>
Two verifiers can accept the first draft token equally often and still differ on the second. I study how the probability assigned to each branch affects the next step.<br>
27 Dec 2026 · On shared single-proposal chains, conditional averaging reaches each depth at least as often as interval sampling. A second branching level can reverse that ordering. Across three Spec-Bench comparisons with 8B, 13B and 14B targets, PI improved decode throughput over UniVer by 0.85% to 2.63%.<br>
[Research note (EN / 中文) · DOI 10.5281/zenodo.25662664](https://doi.org/10.5281/zenodo.25662664) · [Earlier preprint v0.9.0 · DOI 10.5281/zenodo.25470467](https://doi.org/10.5281/zenodo.25470467)

**[Shared Checkpoints and Hierarchical Replay for Recurrent Beam Search](https://github.com/zonghuanfei/beam-state-sharing)**<br>
When two beams share a history, they can load one checkpoint and replay their common prefix once. The experiments measure how much of that saving carries through to decoding time.<br>
[Paper](https://github.com/zonghuanfei/beam-state-sharing/blob/main/paper/paper.pdf) · [中文稿（PDF）](https://github.com/zonghuanfei/beam-state-sharing/blob/main/paper/beam-state-sharing.zh.pdf) · [DOI 10.5281/zenodo.25458953](https://doi.org/10.5281/zenodo.25458953) · [Experimental protocol](https://github.com/zonghuanfei/beam-state-sharing/blob/main/PROTOCOL.md)

**[Joint Compression and Restoration of Recurrent States for Multi-Candidate Generation](https://github.com/zonghuanfei/cross-candidate-checkpoint)**<br>
A decoder may pause many candidates but resume only one. At each position in the state matrix, Cross uses one scale for all candidates and stores a separate code for each. This lets the decoder restore a single candidate.<br>
[English paper (PDF)](https://github.com/zonghuanfei/cross-candidate-checkpoint/blob/main/paper/Cross_English_Manuscript.pdf) · [中文稿（PDF）](https://github.com/zonghuanfei/cross-candidate-checkpoint/blob/main/paper/Cross_%E4%B8%AD%E6%96%87%E8%AE%BA%E6%96%87.pdf) · [DOI 10.5281/zenodo.25458955](https://doi.org/10.5281/zenodo.25458955) · [Selective restore example](https://github.com/zonghuanfei/cross-candidate-checkpoint/blob/main/example.py)

## Other projects

| Project | Research question |
| --- | --- |
| [DigitLUT](https://github.com/zonghuanfei/digitlut-lm-head) | Can a compact lookup table shortlist tokens before the model scores them with its original weights? |
| [Evidence–Discussion Routing](https://github.com/zonghuanfei/EDR) | When agents disagree, how should they divide their effort between gathering evidence and discussing it? |

## Notes and proofs

[Inference Math](https://github.com/zonghuanfei/inference-math) pairs scheduling and cache problems with derivations, Python implementations and independent checks. I also keep [mathematical research notes in Chinese](https://github.com/zonghuanfei/math-notes), including partial results and open questions.
