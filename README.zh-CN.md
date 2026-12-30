<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zonghuanfei/zonghuanfei/main/assets/profile-dark.svg">
  <img src="https://raw.githubusercontent.com/zonghuanfei/zonghuanfei/main/assets/profile-light.svg" alt="Huanfei Zong · 宗焕斐 | Shanghai Jiao Tong University | Artificial intelligence and efficient LLM inference" width="100%">
</picture>

<p align="right"><a href="https://github.com/zonghuanfei">English</a></p>

我是**宗焕斐**，目前在**上海交通大学机械与动力工程学院**攻读专业硕士学位，师从[刘成良教授](https://me.sjtu.edu.cn/teacher_directory1/liuchengliang)。本科就读于[华中科技大学机械科学与工程学院](https://mse.hust.edu.cn/)。

我的研究方向是人工智能，主要关注大语言模型的推理效率。**当模型从同一段提示出发，尝试多种续写时，这些分支之间有多少计算可以共享？** 围绕这个问题，我在研究投机解码、束搜索和循环状态压缩。

## 研究工作

**[超越单步最优：推测解码中的局部与分层分配](https://doi.org/10.5281/zenodo.25794613)**<br>
两个验证器接受第一个词元的概率相同，在同一棵草稿树上却可能走到不同深度。PI 在候选集合内分配概率，PI-L 让同一层的分支共享尚未用掉的概率。<br>
在 Spec-Bench 的八组目标模型与草稿模型配对中，PI-L 的解码吞吐量比 UniVer 高 1.25%–4.04%。另在三组全词表实验中，端到端吞吐量比 QuotaAccept 高 3.25%–8.61%。<br>
[中文稿（PDF）](https://zenodo.org/records/25794613/files/PI-zh.pdf?download=1) · [英文稿（PDF）](https://zenodo.org/records/25794613/files/PI-en.pdf?download=1) · [源码和实验记录](https://zenodo.org/records/25794613/files/PI-Source.zip?download=1) · [v0.15.2 · DOI 10.5281/zenodo.25794613](https://doi.org/10.5281/zenodo.25794613)<br>
[中英文研究简报](https://doi.org/10.5281/zenodo.25662664) · [选序数学证明](https://doi.org/10.5281/zenodo.25675894) · [早期预印本 v0.9.0（文件受限）](https://doi.org/10.5281/zenodo.25470467)

**[循环状态束搜索中的共享检查点与分层重放](https://github.com/zonghuanfei/beam-state-sharing)**<br>
两条候选路径有共同的历史时，可以只加载一次检查点，共同前缀也只需重算一次。实验进一步检验这些节省能在多大程度上缩短实际解码时间。<br>
[中文稿（PDF）](https://github.com/zonghuanfei/beam-state-sharing/blob/main/paper/beam-state-sharing.zh.pdf) · [英文论文](https://github.com/zonghuanfei/beam-state-sharing/blob/main/paper/paper.pdf) · [DOI 10.5281/zenodo.25458953](https://doi.org/10.5281/zenodo.25458953) · [实验设置](https://github.com/zonghuanfei/beam-state-sharing/blob/main/PROTOCOL.md)

**[面向多候选生成的循环状态联合压缩与恢复](https://github.com/zonghuanfei/cross-candidate-checkpoint)**<br>
模型一次暂停了多条候选路径，如果只想继续其中一条，还要把所有路径都恢复吗？Cross 让各条路径在状态矩阵的同一位置共用量化刻度，分别保存编码，因此可以单独恢复任意一条路径。<br>
[中文稿（PDF）](https://github.com/zonghuanfei/cross-candidate-checkpoint/blob/main/paper/Cross_%E4%B8%AD%E6%96%87%E8%AE%BA%E6%96%87.pdf) · [英文论文（PDF）](https://github.com/zonghuanfei/cross-candidate-checkpoint/blob/main/paper/Cross_English_Manuscript.pdf) · [DOI 10.5281/zenodo.25458955](https://doi.org/10.5281/zenodo.25458955) · [单路恢复示例](https://github.com/zonghuanfei/cross-candidate-checkpoint/blob/main/example.py)

## 其他项目

| 项目 | 研究问题 |
| --- | --- |
| [DigitLUT](https://github.com/zonghuanfei/digitlut-lm-head) | 能否先用紧凑的查找表筛选词表，再用原始权重对少量候选词元精确打分？ |
| [证据与讨论路由 EDR](https://github.com/zonghuanfei/EDR) | 当多个智能体意见不一致时，怎样在搜集证据与继续讨论之间分配计算预算？ |

## 数学与笔记

[推理中的数学问题](https://github.com/zonghuanfei/inference-math)收录调度与缓存问题的推导、Python 实现和独立验证。[数学研究笔记](https://github.com/zonghuanfei/math-notes)记录我整理的局部结果、计算过程和仍待解决的问题。
