<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zonghuanfei/zonghuanfei/main/assets/profile-dark.svg">
  <img src="https://raw.githubusercontent.com/zonghuanfei/zonghuanfei/main/assets/profile-light.svg" alt="Huanfei Zong · 宗焕斐 | Shanghai Jiao Tong University | Artificial intelligence and efficient LLM inference" width="100%">
</picture>

<p align="right"><a href="https://github.com/zonghuanfei/zonghuanfei/blob/main/README.zh-CN.md">中文主页</a></p>

I'm **Huanfei Zong (宗焕斐)**, a student in the professional master's program at **Shanghai Jiao Tong University**. My advisor is [Prof. Chengliang Liu](https://me.sjtu.edu.cn/en/FullTimeTeacher/liuchengliang.html) in the [School of Mechanical Engineering](https://me.sjtu.edu.cn/en/). I completed my undergraduate studies at the [School of Mechanical Science and Engineering](https://mse.hust.edu.cn/), Huazhong University of Science and Technology.

I work on efficient inference for large language models. **When a model explores several continuations of the same prompt, how much computation can those branches share?** That question led me to study speculative decoding, beam search and recurrent state compression.

## Selected research

**[Conditional Path Allocation for Multi-Draft Speculative Decoding](https://github.com/zonghuanfei/dual-draft-exchange)**<br>
Two verifiers can accept the first draft token equally often and still differ on the second. I study how the probability assigned to each branch affects the next step.<br>
[English preprint](https://github.com/zonghuanfei/dual-draft-exchange/blob/main/paper/PI-en.pdf) · [中文预印本](https://github.com/zonghuanfei/dual-draft-exchange/blob/main/paper/PI-zh.pdf) · [Three-token example](https://github.com/zonghuanfei/dual-draft-exchange/blob/main/examples/three_tokens.py)

**[Shared Checkpoints and Hierarchical Replay for Recurrent Beam Search](https://github.com/zonghuanfei/beam-state-sharing)**<br>
When two beams share a history, they can load one checkpoint and replay their common prefix once. The experiments measure how much of that saving carries through to decoding time.<br>
[Paper](https://github.com/zonghuanfei/beam-state-sharing/blob/main/paper/paper.pdf) · [中文稿（PDF）](https://github.com/zonghuanfei/beam-state-sharing/blob/main/paper/beam-state-sharing.zh.pdf) · [Experimental protocol](https://github.com/zonghuanfei/beam-state-sharing/blob/main/PROTOCOL.md)

## Other projects

| Project | Research question |
| --- | --- |
| [Cross-candidate checkpoints](https://github.com/zonghuanfei/cross-candidate-checkpoint) | How can we compress several paused candidates together and still restore just one? |
| [DigitLUT](https://github.com/zonghuanfei/digitlut-lm-head) | Can a compact lookup table shortlist tokens before the model scores them with its original weights? |
| [Evidence–Discussion Routing](https://github.com/zonghuanfei/EDR) | When agents disagree, how should they divide their effort between gathering evidence and discussing it? |

## Notes and proofs

[Inference Math](https://github.com/zonghuanfei/inference-math) pairs scheduling and cache problems with derivations, Python implementations and independent checks. I also keep [mathematical research notes in Chinese](https://github.com/zonghuanfei/math-notes), including partial results and open questions.
