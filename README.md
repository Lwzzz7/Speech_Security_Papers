# Speech_Security_Papers

这是一个面向**语音安全**的论文精读库，主要整理生成式与后处理语音水印、语音隐写、对抗样本和音频大模型越狱，同时收录智能体水印及相关安全研究。共收录 **114 篇**精读笔记。点击论文标题可阅读中文笔记，条目下方列出发表信息及可用的原文、代码和演示链接。

By [Weizhi Liu](https://scholar.google.com/citations?user=4y-6mXgAAAAJ&hl=zh-CN)

## 排序与收录说明

- 分级依据：[CCF 2026 第七版正式目录](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml)（2026-03-31 发布，2026-04-09 勘误）；本文统一使用 2026 版分级整理各年份论文，不表示其发表当年的等级。
- 排序规则：保留研究分类；各分类内按**年份从新到旧**，同一年依次为 **A刊 → A会 → B会 → B刊 → 其他正式发表 → 预印本**。同组按会议/期刊名称及论文标题排序。
- “其他正式发表”包括 CCF C 类、未列入目录的正式会议/期刊，以及 Findings；不将 Findings 按对应主会分级。ICLR 按 A会、IJCAI 和 Interspeech 按 B会处理。
- 采用正式发表/接收年份；仅有预印本的条目按预印本年份。旧刊名与更名后刊名按论文发表版本保留，均采用全称加常用简称的写法。
- Links：Paper 为论文 PDF，Code 为代码或研究材料，Demo 为演示。仅列出已核实的链接。

## 快速导航

- [智能体水印](#agent-watermarking)
- [语音水印](#speech-watermarking)：[生成式水印](#generative-watermarking) ｜ [后处理水印](#post-hoc-watermarking)
- [语音隐写](#steganography)：音频隐写、自嵌入与内容取证
- [对抗样本](#adversarial-examples)：面向语音合成与音频大模型的攻击和主动保护
- [越狱](#jailbreak)：音频大模型越狱、红队评测与基准
- [Other Security](#other-security)：跨模态水印、攻击与其他安全研究
- [分级核对表](#分级核对表)

## Agent Watermarking

### 2026

#### A会

- [AgentMark: Utility-Preserving Behavioral Watermarking for Agents](./Agent_Watermarking/2026-AgentMark.md)  
  *Annual Meeting of the Association for Computational Linguistics (ACL), 2026*  
  Citation: Huang, K., Tan, J., Wei, Y., Li, W., Zhang, Z., Tian, H., Yang, Z., & Zhou, L. “AgentMark: Utility-Preserving Behavioral Watermarking for Agents.” *Proceedings of the Annual Meeting of the Association for Computational Linguistics*, 2026.  
  Links: [Paper](https://aclanthology.org/2026.acl-long.573.pdf) | [Code](https://github.com/Tooooa/AgentMark)

- [Watermarking LLM Agent Trajectories](./Agent_Watermarking/2026-ACTHOOK.md)  
  *International Conference on Machine Learning (ICML), 2026*  
  Citation: Meng, W., Gong, C., Zhuo, T. Y., Zhang, F., Li, K., Liu, Z., Yang, Z., Wei, C., & Chen, W. “Watermarking LLM Agent Trajectories.” *Proceedings of the International Conference on Machine Learning*, 2026.  
  Links: [Paper](https://arxiv.org/pdf/2602.18700) | [Code](https://github.com/meng-wenlong/AgentWmk)

#### 其他正式发表

- [MemMark: State-Evolution Attribution Watermarking for Agent Long-Term Memory Systems](./Agent_Watermarking/2026-MemMark.md)  
  *Findings of the Association for Computational Linguistics (Findings of EMNLP), 2026*  
  Citation: Zhang, H., Mao, X., Dong, G., Li, Z., Su, X., Chen, K., Yang, J., & Lin, Z. “MemMark: State-Evolution Attribution Watermarking for Agent Long-Term Memory Systems.” *Findings of the Association for Computational Linguistics: EMNLP*, 2026.  
  Links: [Paper](https://arxiv.org/pdf/2605.25002)

#### 预印本

- [AuxMark: Defending Against Unauthorized Agent Distillation via Auxiliary Behavioral Watermarking](./Agent_Watermarking/2026-AuxMark.md)  
  *arXiv preprint arXiv:2609.34597, 2026*  
  Citation: Feng, Y., Feng, H., Shang, S., Zhang, X., Lou, J., Zhao, H., & Zhou, M. “AuxMark: Defending Against Unauthorized Agent Distillation via Auxiliary Behavioral Watermarking.” *arXiv preprint arXiv:2609.34597*, 2026.  
  Links: [Paper](https://arxiv.org/pdf/2609.34597) | [Code](https://github.com/qx041609/Auxmark)

- [Is This Your Agent? Identity Watermarking for Agent Systems in Dynamic Environments](./Agent_Watermarking/2026-DASMark.md)  
  *arXiv preprint arXiv:2610.24382, 2026*  
  Citation: Zhong, Y., Cheng, Y., Zhou, J., Liu, W., Xie, Y., Hu, Y., Xie, Y., & Yin, Z. “Is This Your Agent? Identity Watermarking for Agent Systems in Dynamic Environments.” *arXiv preprint arXiv:2610.24382*, 2026.  
  Links: [Paper](https://arxiv.org/pdf/2610.24382)

- [LoRo-Mark: Provably Lossless And Robust Agent Watermarking](./Agent_Watermarking/2026-LoRo-Mark.md)  
  *arXiv preprint arXiv:2609.34080, 2026*  
  Citation: Zou, H., Wang, Y., Yao, J., Zhang, W., & Fang, H. “LoRo-Mark: Provably Lossless And Robust Agent Watermarking.” *arXiv preprint arXiv:2609.34080*, 2026.  
  Links: [Paper](https://arxiv.org/pdf/2609.34080)

- [On Protecting Agentic Systems' Intellectual Property via Watermarking](./Agent_Watermarking/2026-AGENTWM.md)  
  *arXiv preprint arXiv:2602.08401, 2026*  
  Citation: Wang, L., Li, Z., Xie, Y., Wang, S., She, D., Wang, W., & Rahmel, J. “On Protecting Agentic Systems' Intellectual Property via Watermarking.” *arXiv preprint arXiv:2602.08401*, 2026.  
  Links: [Paper](https://arxiv.org/pdf/2602.08401)

- [RedAct: Redacting Agent Capability Traces for Procedural Skill Protection](./Agent_Watermarking/2026-RedAct.md)  
  *arXiv preprint arXiv:2606.10813, 2026*  
  Citation: Xu, S., He, Z., & Fung, Y. R. “RedAct: Redacting Agent Capability Traces for Procedural Skill Protection.” *arXiv preprint arXiv:2606.10813*, 2026.  
  Links: [Paper](https://arxiv.org/pdf/2606.10813) | [Code](https://github.com/XuShuwenn/RedAct)

- [Sequential Behavioral Watermarking for LLM Agents](./Agent_Watermarking/2026-SeqWM.md)  
  *arXiv preprint arXiv:2605.11036, 2026*  
  Citation: An, H., Park, S., Kim, D., & Han, Y.-S. “Sequential Behavioral Watermarking for LLM Agents.” *arXiv preprint arXiv:2605.11036*, 2026.  
  Links: [Paper](https://arxiv.org/pdf/2605.11036) | [Code](https://github.com/hsannn/seqwm)

- [TRACE: A Two-Channel Robust Attribution Watermark via Complementary Embeddings for LLM-Agent Trajectories](./Agent_Watermarking/2026-TRACE.md)  
  *arXiv preprint arXiv:2607.08400, 2026*  
  Citation: Gao, Z., Li, X., Feng, X., Jiang, J., Song, Y., Sui, Y., Xing, Z., & Zhu, L. “TRACE: A Two-Channel Robust Attribution Watermark via Complementary Embeddings for LLM-Agent Trajectories.” *arXiv preprint arXiv:2607.08400*, 2026.  
  Links: [Paper](https://arxiv.org/pdf/2607.08400) | [Code](https://github.com/ZhengGao-30/TRACE)

- [TrajMark: Ownership Attribution and Segment-Level Tamper Localization for Coding-Agent Trajectories](./Agent_Watermarking/2026-TrajMark.md)  
  *arXiv preprint arXiv:2609.10416, 2026*  
  Citation: Zeng, B., Gao, Z., Li, X., Feng, X., & Jiang, J. “TrajMark: Ownership Attribution and Segment-Level Tamper Localization for Coding-Agent Trajectories.” *arXiv preprint arXiv:2609.10416*, 2026.  
  Links: [Paper](https://arxiv.org/pdf/2609.10416)

### 2025

#### 预印本

- [Agent Guide: A Simple Agent Behavioral Watermarking Framework](./Agent_Watermarking/2025-Agent-Guide.md)  
  *arXiv preprint arXiv:2504.05871, 2025*  
  Citation: Huang, K., Zhang, Z., Yang, Z., & Zhou, L. “Agent Guide: A Simple Agent Behavioral Watermarking Framework.” *arXiv preprint arXiv:2504.05871*, 2025.  
  Links: [Paper](https://arxiv.org/pdf/2504.05871)

## Speech Watermarking

### Generative Watermarking

#### 2026

##### A会

- [Hidden in Plain Tokens: Simply Robust, Gradient-Free Watermark for Synthetic Audio](./Watermarking/generative_watermarking/2026-HPT.md)  
  *International Conference on Machine Learning (ICML), 2026*  
  Citation: Milis, G., Qin, Y., Wu, Y., & Huang, H. “Hidden in Plain Tokens: Simply Robust, Gradient-Free Watermark for Synthetic Audio.” *Proceedings of the International Conference on Machine Learning*, 2026.  
  Links: [Paper](https://openreview.net/pdf?id=h4bSJMaNgb) | [Code](https://github.com/g-milis/nograd-audio-wm)

##### B会

- [AudioNoisePrints: Model-free audio watermarking using spatial correlation in flow matching TTS](./Watermarking/generative_watermarking/2026-AudioNoisePrints.md)  
  *Annual Conference of the International Speech Communication Association (Interspeech), 2026*  
  Citation: Timothy Tin-Long Tse, Jian Zhu, Aidan Pine, Mengzhe Geng. “AudioNoisePrints: Model-free audio watermarking using spatial correlation in flow matching TTS.” *Proceedings of Interspeech*, pp. 6881–6885, 2026. doi:10.21437/Interspeech.2026-2165.  
  Links: [Paper](https://www.isca-archive.org/interspeech_2026/tse26_interspeech.pdf)

- [DuraMark: Duration-Embedded Watermarking in LLM-based TTS](./Watermarking/generative_watermarking/2026-DuraMark.md)  
  *Annual Conference of the International Speech Communication Association (Interspeech), 2026*  
  Citation: Zhenwei Mou, Weili Jiang, Liping Chen, Zhen-Hua Ling, Kong Aik Lee, Kai Gao, Boyu Zhao. “DuraMark: Duration-Embedded Watermarking in LLM-based TTS.” *Proceedings of Interspeech*, pp. 6876–6880, 2026. doi:10.21437/Interspeech.2026-2298.  
  Links: [Paper](https://www.isca-archive.org/interspeech_2026/mou26_interspeech.pdf) | [Demo](https://muzw.github.io/duramark_demo/)

##### 其他正式发表

- [LAW: A Training-Free Latent Watermark for Diffusion-Generated Audio Attribution](./Watermarking/generative_watermarking/2026-LAW.md)  
  *IEEE Signal Processing Letters (SPL), 2026*  
  Citation: Zhu, R., Zou, L., Lai, S., Shen, Z., Li, Z., & Qiao, T. “LAW: A Training-Free Latent Watermark for Diffusion-Generated Audio Attribution.” *IEEE Signal Processing Letters*, 2026.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11558436) | [Code](https://github.com/Solar1222/LAW-Watermark)

#### 2025

##### A会

- [Robust Distortion-Free Watermark for Autoregressive Audio Generation Models (ALIGNED-IS)](./Watermarking/generative_watermarking/2025-ALIGNED-IS.md)  
  *Conference on Neural Information Processing Systems (NeurIPS), 2025*  
  Citation: Wu, Y., Milis, G., Chen, R., & Huang, H. “Robust Distortion-Free Watermark for Autoregressive Audio Generation Models.” *Advances in Neural Information Processing Systems*, 2025.  
  Links: [Paper](https://openreview.net/pdf?id=YLlpF71IZJ) | [Code](https://github.com/g-milis/AlignedIS)

##### B会

- [Latent Watermarking of Audio Generative Models](./Watermarking/generative_watermarking/2025-Latent-Watermarking.md)  
  *IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP), 2025*  
  Citation: San Roman, R., Fernandez, P., Deleforge, A., Adi, Y., & Serizel, R. “Latent Watermarking of Audio Generative Models.” *Proceedings of the IEEE International Conference on Acoustics, Speech and Signal Processing*, 1–5, 2025.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10889782)

- [Poisoning The Diffusion: A Simple and Robust Watermarking Method for Audio Generation (PTD)](./Watermarking/generative_watermarking/2025-PTD.md)  
  *IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP), 2025*  
  Citation: Tang, Y. “Poisoning The Diffusion: A Simple and Robust Watermarking Method for Audio Generation.” *Proceedings of the IEEE International Conference on Acoustics, Speech and Signal Processing*, 1–5, 2025.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10889187)

- [A Watermark for Auto-Regressive Speech Generation Models](./Watermarking/generative_watermarking/2025-AR-Speech-Statistical-Watermark.md)  
  *Annual Conference of the International Speech Communication Association (Interspeech), 2025*  
  Citation: Wu, Y., Chen, R., Milis, G., Guo, J., & Huang, H. “A Watermark for Auto-Regressive Speech Generation Models.” *Proceedings of Interspeech*, pp. 3474–3478, 2025.  
  Links: [Paper](https://www.isca-archive.org/interspeech_2025/wu25k_interspeech.pdf) | [Code](https://github.com/g-milis/AlignedIS)

##### 其他正式发表

- [Robust and Imperceptible Watermarking Framework for Generative Audio Models (RIWF)](./Watermarking/generative_watermarking/2025-RIWF.md)  
  *IEEE Signal Processing Letters (SPL), 2025*  
  Citation: Feng, Y., Zhang, X., Feng, F., Zhang, G., & Xu, L. “Robust and Imperceptible Watermarking Framework for Generative Audio Models.” *IEEE Signal Processing Letters*, 32, 3196–3200, 2025.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11113251) | [Code](https://github.com/DHUspeech/watermark-framework-for-generative-audio-models)

#### 2024

##### A会

- [Groot: Generating Robust Watermark for Diffusion-Model-Based Audio Synthesis](./Watermarking/generative_watermarking/2024-GROOT.md)  
  *ACM International Conference on Multimedia (ACM MM), 2024*  
  Citation: Liu, W., Li, Y., Lin, D., Tian, H., & Li, H. “GROOT: Generating Robust Watermark for Diffusion-Model-Based Audio Synthesis.” *Proceedings of the ACM International Conference on Multimedia*, 3294–3302, 2024.  
  Links: [Paper](https://dl.acm.org/doi/pdf/10.1145/3664647.3680596) | [Code](https://github.com/Groot-GAW/Groot) | [Demo](https://groot-gaw.github.io/)

##### B会

- [TraceableSpeech: Towards Proactively Traceable Text-to-Speech with Watermarking](./Watermarking/generative_watermarking/2024-TraceableSpeech.md)  
  *Annual Conference of the International Speech Communication Association (Interspeech), 2024*  
  Citation: Zhou, J., Yi, J., Wang, T., Tao, J., Bai, Y., Zhang, C. Y., Ren, Y., & Wen, Z. “TraceableSpeech: Towards Proactively Traceable Text-to-Speech with Watermarking.” *Proceedings of Interspeech*, pp. 2250–2254, 2024.  
  Links: [Paper](https://www.isca-archive.org/interspeech_2024/zhou24b_interspeech.pdf) | [Code](https://github.com/zjzser/TraceableSpeech)

##### 其他正式发表

- [HiFi-GANw: Watermarked Speech Synthesis via Fine-Tuning of HiFi-GAN](./Watermarking/generative_watermarking/2024-HiFi-GANw.md)  
  *IEEE Signal Processing Letters (SPL), 2024*  
  Citation: Cheng, X., Wang, Y., Liu, C., Hu, D., & Su, Z. “HiFi-GANw: Watermarked Speech Synthesis via Fine-Tuning of HiFi-GAN.” *IEEE Signal Processing Letters*, 31, 2440–2444, 2024.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10670282)

### Post-hoc Watermarking

#### 2026

##### A刊

- [When Unlearnable Examples Cooperate With Watermarking: A Dual Voice Data Protection Against Unauthorized Exploitation](./Watermarking/post_hoc_watermarking/2026-Volto.md)  
  *IEEE Transactions on Dependable and Secure Computing (TDSC), 2026*  
  Citation: Ge, Y., Gu, R., Liu, Y., Zhao, L., Du, B., & Wang, Q. “When Unlearnable Examples Cooperate With Watermarking: A Dual Voice Data Protection Against Unauthorized Exploitation.” *IEEE Transactions on Dependable and Secure Computing*, vol. 23, no. 3, pp. 4652–4669, 2026.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11316260)

- [VocaLock: Watermark-Based Detection of Zero-Shot Voice Conversion Manipulation and Timbre Attribution](./Watermarking/post_hoc_watermarking/2026-VocaLock.md)  
  *IEEE Transactions on Information Forensics and Security (TIFS), 2026*  
  Citation: Zhang, Y., Ye, D., Tondi, B., & Barni, M. “VocaLock: Watermark-Based Detection of Zero-Shot Voice Conversion Manipulation and Timbre Attribution.” *IEEE Transactions on Information Forensics and Security*, 2026.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11653413)

##### A会

- [SSTMark: Robust Training-Free Semantic-Level Speech Watermarking](./Watermarking/post_hoc_watermarking/2026-SSTMark.md)  
  *ACM International Conference on Multimedia (ACM MM), 2026*  
  Citation: Chu, K.-L., Chen, J.-C., & Lu, C.-S. “SSTMark: Robust Training-Free Semantic-Level Speech Watermarking.” *Proceedings of the ACM International Conference on Multimedia*, 2026.  
  Links: [Paper](https://arxiv.org/pdf/2607.17592)

- [Asymmetric Phase Coding Audio Watermarking](./Watermarking/post_hoc_watermarking/2026-APC.md)  
  *Conference on Neural Information Processing Systems (NeurIPS), 2026*  
  Citation: Yang, G., Ghasemian, A., Mehrabi, N., & Hosseinmardi, H. “Asymmetric Phase Coding Audio Watermarking.” *Advances in Neural Information Processing Systems*, 2026.  
  Links: [Paper](https://arxiv.org/pdf/2605.07241)

##### B会

- [Countering Neural Audio Codec Distortions in Watermarking with Adaptive Restoration](./Watermarking/post_hoc_watermarking/2026-Adaptive-Restoration.md)  
  *Annual Conference of the International Speech Communication Association (Interspeech), 2026*  
  Citation: Sungho Park, Thien An Nguyen, Souhwan Jung. “Countering Neural Audio Codec Distortions in Watermarking with Adaptive Restoration.” *Proceedings of Interspeech*, pp. 6871–6875, 2026. doi:10.21437/Interspeech.2026-953.  
  Links: [Paper](https://www.isca-archive.org/interspeech_2026/park26d_interspeech.pdf)

- [Latent-Mark: An Audio Watermark Robust to Neural Codec Compression](./Watermarking/post_hoc_watermarking/2026-Latent-Mark.md)  
  *Annual Conference of the International Speech Communication Association (Interspeech), 2026*  
  Citation: Yen-Shan Chen, Shih-Yu Lai, Ying-Jung Tsou, Yi-Cheng Lin, Bing-Yu Chen, Yun-Nung Chen, Hung-yi Lee, Shang-Tse Chen. “Latent-Mark: An Audio Watermark Robust to Neural Codec Compression.” *Proceedings of Interspeech*, pp. 3052–3061, 2026. doi:10.21437/Interspeech.2026-1979.  
  Links: [Paper](https://www.isca-archive.org/interspeech_2026/chen26u_interspeech.pdf) | [Code](https://github.com/yenshan0530/Latent-Mark)

- [Phoneme-Aware Mamba Watermark: An Active Defense System Against Purified Speech Deepfakes](./Watermarking/post_hoc_watermarking/2026-Phoneme-Aware-Mamba-Watermark.md)  
  *Annual Conference of the International Speech Communication Association (Interspeech), 2026*  
  Citation: Yanda Shao, Mengke Zhang, Zhixin Lin, Tianyi Yang. “Phoneme-Aware Mamba Watermark: An Active Defense System Against Purified Speech Deepfakes.” *Proceedings of Interspeech*, pp. 6891–6895, 2026. doi:10.21437/Interspeech.2026-2105.  
  Links: [Paper](https://www.isca-archive.org/interspeech_2026/shao26_interspeech.pdf)

- [VoxWatermark: A Large-Scale Benchmark for Audio Watermark Detection under Perturbations](./Watermarking/post_hoc_watermarking/2026-VoxWatermark.md)  
  *Annual Conference of the International Speech Communication Association (Interspeech), 2026*  
  Citation: Farnaz Sedaghati, Yuxi Wang, Zicheng Weng, Wei Rao. “VoxWatermark: A Large-Scale Benchmark for Audio Watermark Detection under Perturbations.” *Proceedings of Interspeech*, pp. 6886–6890, 2026. doi:10.21437/Interspeech.2026-1771.  
  Links: [Paper](https://www.isca-archive.org/interspeech_2026/sedaghati26_interspeech.pdf) | [Code](https://github.com/wailywang/VoxWatermark)

##### 其他正式发表

- [AudioAuth: A Dual-Watermarking Framework for Robust Audio Integrity and Source Attribution](./Watermarking/post_hoc_watermarking/2026-AudioAuth.md)  
  *IEEE Transactions on Biometrics, Behavior, and Identity Science (T-BIOM), 2026*  
  Citation: Pujari, A., & Rattani, A. “AudioAuth: A Dual-Watermarking Framework for Robust Audio Integrity and Source Attribution.” *IEEE Transactions on Biometrics, Behavior, and Identity Science*, vol. 8, no. 5, pp. 680–694, 2026.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11457908) | [Code](https://github.com/vcbsl/AudioAuth) | [Demo](https://github.com/vcbsl/AudioAuth/tree/main/demo/samples)

#### 2025

##### A会

- [DiscreteWM: Speech Watermarking with Discrete Intermediate Representations](./Watermarking/post_hoc_watermarking/2025-DiscreteWM.md)  
  *AAAI Conference on Artificial Intelligence (AAAI), 2025*  
  Citation: Ji, S., Jiang, Z., Zuo, J., Fang, M., Chen, Y., Jin, T., & Zhao, Z. “Speech Watermarking with Discrete Intermediate Representations.” *Proceedings of the AAAI Conference on Artificial Intelligence*, 2025.  
  Links: [Paper](https://ojs.aaai.org/index.php/AAAI/article/download/34600/36755)

- [XAttnMark: Learning Robust Audio Watermarking with Cross-Attention](./Watermarking/post_hoc_watermarking/2025-XAttnMark.md)  
  *International Conference on Machine Learning (ICML), 2025*  
  Citation: Liu, Y., Lu, L., Jin, J., Sun, L., & Fanelli, A. “XAttnMark: Learning Robust Audio Watermarking with Cross-Attention.” *Proceedings of the International Conference on Machine Learning*, 2025.  
  Links: [Paper](https://arxiv.org/pdf/2502.04230)

- [Audio WAtermArk: Dynamic and Harmless Watermark for Black-box Voice Dataset Copyright Protection](./Watermarking/post_hoc_watermarking/2025-Audio-WAtermArk.md)  
  *USENIX Security Symposium (USENIX Security), 2025*  
  Citation: Guo, H., Guo, J., Chen, B., Wang, Y., Chen, X., Huang, H., Yan, Q., & Xiao, L. “Audio Watermark: Dynamic and Harmless Watermark for Black-box Voice Dataset Copyright Protection.” *Proceedings of the USENIX Security Symposium*, 2025.  
  Links: [Paper](https://www.usenix.org/system/files/usenixsecurity25-guo-hanqing.pdf) | [Code](https://zenodo.org/records/14738544)

- [AudioMarkNet: Audio Watermarking for Deepfake Speech Detection](./Watermarking/post_hoc_watermarking/2025-AudioMarkNet.md)  
  *USENIX Security Symposium (USENIX Security), 2025*  
  Citation: Zong, W., Chow, Y.-W., Susilo, W., Baek, J., & Camtepe, S. “AudioMarkNet: Audio Watermarking for Deepfake Speech Detection.” *Proceedings of the USENIX Security Symposium*, 2025.  
  Links: [Paper](https://www.usenix.org/system/files/usenixsecurity25-zong.pdf) | [Code](https://zenodo.org/records/14722182)

##### B会

- [SyncGuard: Robust Audio Watermarking Capable of Countering Desynchronization Attacks](./Watermarking/post_hoc_watermarking/2025-SyncGuard.md)  
  *European Conference on Artificial Intelligence (ECAI), 2025*  
  Citation: Gan, Z., Hu, X., Li, S., Qian, Z., & Zhang, X. “SyncGuard: Robust Audio Watermarking Capable of Countering Desynchronization Attacks.” *Proceedings of the European Conference on Artificial Intelligence*, 1237–1244, 2025.  
  Links: [Paper](https://ebooks.iospress.nl/pdf/doi/10.3233/FAIA250937)

- [WMCodec: End-to-End Neural Speech Codec with Deep Watermarking for Authenticity Verification](./Watermarking/post_hoc_watermarking/2025-WMCodec.md)  
  *IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP), 2025*  
  Citation: Zhou, J., Yi, J., Ren, Y., Tao, J., Wang, T., & Zhang, C. Y. “WMCodec: End-to-End Neural Speech Codec with Deep Watermarking for Authenticity Verification.” *Proceedings of the IEEE International Conference on Acoustics, Speech and Signal Processing*, 2025.  
  Links: [Paper](https://arxiv.org/pdf/2409.12121) | [Code](https://github.com/zjzser/WMCodec)

- [VoiceMark: Zero-Shot Voice Cloning-Resistant Watermarking Approach Leveraging Speaker-Specific Latents](./Watermarking/post_hoc_watermarking/2025-VoiceMark.md)  
  *Annual Conference of the International Speech Communication Association (Interspeech), 2025*  
  Citation: Li, H., Wu, Z., Xie, X., Xie, J., Xu, Y., & Peng, H. “VoiceMark: Zero-Shot Voice Cloning-Resistant Watermarking Approach Leveraging Speaker-Specific Latents.” *Proceedings of Interspeech*, 2025.  
  Links: [Paper](https://arxiv.org/pdf/2505.21568) | [Demo](https://huggingface.co/spaces/haiyunli/VoiceMark)

- [WAKE: Watermarking Audio with Key Enrichment](./Watermarking/post_hoc_watermarking/2025-WAKE.md)  
  *Annual Conference of the International Speech Communication Association (Interspeech), 2025*  
  Citation: Xu, Y., Yu, J., Chen, H., Wu, Z., Wu, X., Yu, D., Gu, R., & Luo, Y. “WAKE: Watermarking Audio with Key Enrichment.” *Proceedings of Interspeech*, pp. 5093–5097, 2025.  
  Links: [Paper](https://arxiv.org/pdf/2506.05891) | [Code](https://github.com/thuhcsi/WAKE)

##### B刊

- [DeepAWR: An Audio Watermarking Method Against Re-recording Distortions](./Watermarking/post_hoc_watermarking/2025-DeepAWR.md)  
  *Pattern Recognition (PR), 2025*  
  Citation: Lin, G., Luo, W., Zheng, P., & Huang, J. “An Audio Watermarking Method Against Re-recording Distortions.” *Pattern Recognition*, 162, 111366, 2025.  
  Links: [Paper](https://www.sciencedirect.com/science/article/pii/S0031320325000263/pdfft?isDTMRedir=true&download=true) | [Code](https://github.com/gylin2/DeepAWR)

##### 其他正式发表

- [WaveVerify: A Novel Audio Watermarking Framework for Media Authentication and Combatting Deepfakes](./Watermarking/post_hoc_watermarking/2025-WaveVerify.md)  
  *IEEE/IAPR International Joint Conference on Biometrics (IJCB), 2025*  
  Citation: Pujari, A., & Rattani, A. “WaveVerify: A Novel Audio Watermarking Framework for Media Authentication and Combatting Deepfakes.” *Proceedings of the IEEE/IAPR International Joint Conference on Biometrics*, 2025.  
  Links: [Paper](https://arxiv.org/pdf/2507.21150) | [Code](https://github.com/vcbsl/WaveVerify)

- [ASSMark: Dual Defense Against Speech Synthesis Attack via Adversarial Robust Watermarking](./Watermarking/post_hoc_watermarking/2025-ASSMark.md)  
  *IEEE Signal Processing Letters (SPL), 2025*  
  Citation: He, Y., Wang, H., Qiu, Y., & Cao, H. “ASSMark: Dual Defense Against Speech Synthesis Attack via Adversarial Robust Watermarking.” *IEEE Signal Processing Letters*, 32, 1870–1874, 2025.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10971213)

#### 2024

##### A刊

- [DRAW: Dual-Decoder-Based Robust Audio Watermarking Against Desynchronization and Replay Attacks](./Watermarking/post_hoc_watermarking/2024-DRAW.md)  
  *IEEE Transactions on Information Forensics and Security (TIFS), 2024*  
  Citation: Li, B., Chen, J., Xu, Y., Li, W., & Liu, Z. “DRAW: Dual-Decoder-Based Robust Audio Watermarking Against Desynchronization and Replay Attacks.” *IEEE Transactions on Information Forensics and Security*, 19, 6529–6544, 2024.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10559867)

##### A会

- [Proactive Detection of Voice Cloning with Localized Watermarking (AudioSeal)](./Watermarking/post_hoc_watermarking/2024-AudioSeal.md)  
  *International Conference on Machine Learning (ICML), 2024*  
  Citation: San Roman, R., Fernandez, P., Elsahar, H., D\'efossez, A., Furon, T., & Tran, T. “Proactive Detection of Voice Cloning with Localized Watermarking.” *Proceedings of the International Conference on Machine Learning*, 2024.  
  Links: [Paper](https://raw.githubusercontent.com/mlresearch/v235/main/assets/san-roman24a/san-roman24a.pdf) | [Code](https://github.com/facebookresearch/audioseal)

- [Detecting Voice Cloning Attacks via Timbre Watermarking](./Watermarking/post_hoc_watermarking/2024-Timbre-Watermarking.md)  
  *Network and Distributed System Security Symposium (NDSS), 2024*  
  Citation: Liu, C., Zhang, J., Zhang, T., Yang, X., Zhang, W., & Yu, N. “Detecting Voice Cloning Attacks via Timbre Watermarking.” *Proceedings of the Network and Distributed System Security Symposium*, 2024.  
  Links: [Paper](https://www.ndss-symposium.org/wp-content/uploads/2024-200-paper.pdf) | [Code](https://github.com/TimbreWatermarking/TimbreWatermarking)

##### B会

- [IDEAW: Robust Neural Audio Watermarking with Invertible Dual-Embedding](./Watermarking/post_hoc_watermarking/2024-IDEAW.md)  
  *Conference on Empirical Methods in Natural Language Processing (EMNLP), 2024*  
  Citation: Li, P., Zhang, X., Xiao, J., & Wang, J. “IDEAW: Robust Neural Audio Watermarking with Invertible Dual-Embedding.” *Proceedings of the Conference on Empirical Methods in Natural Language Processing*, 4500–4511, 2024.  
  Links: [Paper](https://aclanthology.org/2024.emnlp-main.258.pdf) | [Code](https://github.com/PecholaL/IDEAW)

- [MaskMark: Robust Neural Watermarking for Real and Synthetic Speech](./Watermarking/post_hoc_watermarking/2024-MaskMark.md)  
  *IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP), 2024*  
  Citation: O’Reilly, P., Jin, Z., Su, J., & Pardo, B. “MaskMark: Robust Neural Watermarking for Real and Synthetic Speech.” *Proceedings of the IEEE International Conference on Acoustics, Speech and Signal Processing*, 2024.  
  Links: [Paper](https://interactiveaudiolab.github.io/assets/papers/oreilly_jin_su_pardo_watermark.pdf)

- [SilentCipher: Deep Audio Watermarking](./Watermarking/post_hoc_watermarking/2024-SilentCipher.md)  
  *Annual Conference of the International Speech Communication Association (Interspeech), 2024*  
  Citation: Singh, M. K., Takahashi, N., Liao, W.-H., & Mitsufuji, Y. “SilentCipher: Deep Audio Watermarking.” *Proceedings of Interspeech*, 2024.  
  Links: [Paper](https://www.isca-archive.org/interspeech_2024/singh24_interspeech.pdf) | [Code](https://github.com/sony/silentcipher)

##### B刊

- [Enhancing Robustness of Speech Watermarking Using a Transformer-Based Framework Exploiting Acoustic Features](./Watermarking/post_hoc_watermarking/2024-Transformer-Acoustic-Watermarking.md)  
  *IEEE/ACM Transactions on Audio, Speech, and Language Processing (TASLP), 2024*  
  Citation: Tong, C., Natgunanathan, I., Xiang, Y., Li, J., Zong, T., Zheng, X., & Gao, L. “Enhancing Robustness of Speech Watermarking Using a Transformer-Based Framework Exploiting Acoustic Features.” *IEEE/ACM Transactions on Audio, Speech, and Language Processing*, 32, 4822–4837, 2024.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10748346)

##### 其他正式发表

- [An Imperceptible and Robust Audio Watermarking Algorithm Based on SNGAN](./Watermarking/post_hoc_watermarking/2024-SNGAN-AudioWM.md)  
  *International Joint Conference on Neural Networks (IJCNN), 2024*  
  Citation: Zhou, W., Zhou, J., & Yang, S. “An Imperceptible and Robust Audio Watermarking Algorithm Based on SNGAN.” *Proceedings of the International Joint Conference on Neural Networks*, 1–8, 2024.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10651036)

#### 2023

##### A会

- [DeAR: A Deep-Learning-Based Audio Re-recording Resilient Watermarking](./Watermarking/post_hoc_watermarking/2023-DeAR.md)  
  *AAAI Conference on Artificial Intelligence (AAAI), 2023*  
  Citation: Liu, C., Zhang, J., Fang, H., Ma, Z., Zhang, W., & Yu, N. “DeAR: A Deep-Learning-Based Audio Re-recording Resilient Watermarking.” *Proceedings of the AAAI Conference on Artificial Intelligence*, 2023.  
  Links: [Paper](https://ojs.aaai.org/index.php/AAAI/article/download/26550/26322)

##### B会

- [AudioQR: Deep Neural Audio Watermarks for QR Code](./Watermarking/post_hoc_watermarking/2023-AudioQR.md)  
  *International Joint Conference on Artificial Intelligence (IJCAI), 2023*  
  Citation: Qu, X., Yin, X., Wei, P., Lu, L., & Ma, Z. “AudioQR: Deep Neural Audio Watermarks for QR Code.” *Proceedings of the International Joint Conference on Artificial Intelligence*, 6192–6200, 2023.  
  Links: [Paper](https://www.ijcai.org/proceedings/2023/0687.pdf) | [Code](https://github.com/xinghua-qu/AudioQR)

##### 预印本

- [WavMark: Watermarking for Audio Generation](./Watermarking/post_hoc_watermarking/2023-WavMark.md)  
  *arXiv preprint arXiv:2308.12770, 2023*  
  Citation: Chen, G., Wu, Y., Liu, S., Liu, T., Du, X., & Wei, F. “WavMark: Watermarking for Audio Generation.” *arXiv preprint arXiv:2308.12770*, 2023.  
  Links: [Paper](https://arxiv.org/pdf/2308.12770) | [Code](https://github.com/wavmark/wavmark)

#### 2022

##### 其他正式发表

- [Robust Speech Watermarking by a Jointly Trained Embedder and Detector Using a DNN](./Watermarking/post_hoc_watermarking/2022-RSW-DNN.md)  
  *Digital Signal Processing (DSP), 2022*  
  Citation: Pavlović, K., Kovačević, S., Djurović, I., & Wojciechowski, A. “Robust Speech Watermarking by a Jointly Trained Embedder and Detector Using a DNN.” *Digital Signal Processing*, 122, 103381, 2022.  
  Links: [Paper](https://www.sciencedirect.com/science/article/pii/S1051200421004206/pdfft?isDTMRedir=true&download=true) | [Code](https://github.com/kosta-pmf/dnn-audio-watermarking)

## Steganography

### 2026

#### A刊

- [Generative Image Steganography Algorithm Based on Diffusion Model and Style Transfer](./Steganography/2026-GIS-DMST.md)  
  *IEEE Transactions on Dependable and Secure Computing (TDSC), 2026*  
  Citation: Zhang, X., Qian, X., Peng, F., Fu, D., Li, Z., Wang, F., & Fu, Z. “Generative Image Steganography Algorithm Based on Diffusion Model and Style Transfer.” *IEEE Transactions on Dependable and Secure Computing*, 2026.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11711296) | [Code](https://github.com/qianxiashu/GIS)

- [WavInWav: Time-domain Speech Hiding via Invertible Neural Network](./Steganography/2026-WavInWav.md)  
  *IEEE Transactions on Dependable and Secure Computing (TDSC), 2026*  
  Citation: Fan, W., Chen, K., Wang, X., Zhang, W., & Yu, N. “WavInWav: Time-domain Speech Hiding via Invertible Neural Network.” *IEEE Transactions on Dependable and Secure Computing*, 2026.  
  Links: [Paper](https://arxiv.org/pdf/2510.02915)

#### B会

- [PRoADS: Provably Secure and Robust Audio Diffusion Steganography with Latent Optimization and Backward Euler Inversion](./Steganography/2026-PRoADS.md)  
  *IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP), 2026*  
  Citation: Yan, Y., Li, Y., Xiao, Q., & Ren, Y. “PRoADS: Provably Secure and Robust Audio Diffusion Steganography with Latent Optimization and Backward Euler Inversion.” *Proceedings of the IEEE International Conference on Acoustics, Speech and Signal Processing*, 2026.  
  Links: [Paper](https://arxiv.org/pdf/2603.10314)

- [A Training-Free Proactive Defense Against Partial Speech Manipulation via Self-Embedding Steganography](./Steganography/2026-Self-Embedding-Steganography.md)  
  *Annual Conference of the International Speech Communication Association (Interspeech), 2026*  
  Citation: Özer, Y., Zhang, Z., Ge, W., Wang, X., & Yamagishi, J. “A Training-Free Proactive Defense Against Partial Speech Manipulation via Self-Embedding Steganography.” *Proceedings of Interspeech*, pp. 2444–2449, 2026. doi:10.21437/Interspeech.2026-1822.  
  Links: [Paper](https://www.isca-archive.org/interspeech_2026/ozer26_interspeech.pdf)

### 2025

#### A刊

- [CoAS: Composite Audio Steganography Based on Text and Speech Synthesis](./Steganography/2025-CoAS.md)  
  *IEEE Transactions on Information Forensics and Security (TIFS), 2025*  
  Citation: Li, Y., Chen, K., Wang, Y., Zhang, X., Wang, G., Zhang, W., & Yu, N. “CoAS: Composite Audio Steganography Based on Text and Speech Synthesis.” *IEEE Transactions on Information Forensics and Security*, vol. 20, pp. 5978–5991, 2025.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11036088) | [Demo](https://meterial.github.io/coas.github.io)

- [Provably Secure and Robust Audio Steganography Under Multi-Format Low-Bitrate Compression](./Steganography/2025-PSRAS.md)  
  *IEEE Transactions on Information Forensics and Security (TIFS), 2025*  
  Citation: Li, Y., Xiao, Q., Wang, Z., Ren, Y., & Wang, L. “Provably Secure and Robust Audio Steganography Under Multi-Format Low-Bitrate Compression.” *IEEE Transactions on Information Forensics and Security*, vol. 20, pp. 12596–12608, 2025.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11268380)

#### B刊

- [HIFI-Stego: A High-Fidelity Embedding Audio Steganography Based on Audio Features Decoupling](./Steganography/2025-HIFI-Stego.md)  
  *IEEE Transactions on Audio, Speech and Language Processing (TASLPRO), 2025*  
  Citation: Zhang, S., Tian, B., Gao, Y., Liu, X., & Yang, W. “HIFI-Stego: A High-Fidelity Embedding Audio Steganography Based on Audio Features Decoupling.” *IEEE Transactions on Audio, Speech and Language Processing*, vol. 33, pp. 2032–2044, 2025.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11007018) | [Code](https://github.com/emptybodys/HIFI-Stego)

#### 其他正式发表

- [A Dynamically Interactable Framework with Dual-Channel Security: GAN-Based Speech Steganography for Concealed Dialogues](./Steganography/2025-DialogStego.md)  
  *Knowledge-Based Systems (KBS), 2025*  
  Citation: Ge, X., Zhang, X., Li, Y., & Sun, M. “A Dynamically Interactable Framework with Dual-Channel Security: GAN-Based Speech Steganography for Concealed Dialogues.” *Knowledge-Based Systems*, vol. 330, Article 114618, 2025.  
  Links: [Paper](https://www.sciencedirect.com/science/article/pii/S0950705125016570/pdfft?isDTMRedir=true&download=true)

## Adversarial Examples

### 2026

#### A刊

- [UnVC: Protecting Your Voiceprint by Generative Adversarial Speech](./Adversarial_Examples/2026-UnVC.md)  
  *IEEE Transactions on Information Forensics and Security (TIFS), 2026*  
  Citation: Sun, Z., Huang, Y., Ren, Y., Wang, Z., & Liu, W. “UnVC: Protecting Your Voiceprint by Generative Adversarial Speech.” *IEEE Transactions on Information Forensics and Security*, vol. 21, pp. 7094–7109, 2026.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11621972) | [Demo](https://github.com/mumuyeye/UnVC)

#### A会

- [MUSICSHIELD: Protection for Musicians in the Era of Generative AI](./Adversarial_Examples/2026-MUSICSHIELD.md)  
  *IEEE Symposium on Security and Privacy (S&P), 2026*  
  Citation: Meerza, S. I. A., & Liu, J. “MUSICSHIELD: Protection for Musicians in the Era of Generative AI.” *Proceedings of the IEEE Symposium on Security and Privacy*, pp. 2938–2956, 2026.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11573470) | [Demo](https://artyshield.ai/musicshield/index.html)

#### B会

- [Exploiting Neural Audio Codec Latents for Adversarial Audio Attacks](./Adversarial_Examples/2026-DAC-GAN.md)  
  *Annual Conference of the International Speech Communication Association (Interspeech), 2026*  
  Citation: Bhattacharya, S., Krishnamurthy, B., & Rattani, A. “Exploiting Neural Audio Codec Latents for Adversarial Audio Attacks.” *Proceedings of Interspeech*, pp. 185–189, 2026. doi:10.21437/Interspeech.2026-3055.  
  Links: [Paper](https://www.isca-archive.org/interspeech_2026/bhattacharya26b_interspeech.pdf) | [Code](https://github.com/VCBSL/DAC-GAN)

- [NaVo: Natural Voice Protection against Voice Cloning Attacks via Generative Universal Adversarial Audio](./Adversarial_Examples/2026-NaVo.md)  
  *Annual Conference of the International Speech Communication Association (Interspeech), 2026*  
  Citation: Park, S., Kim, S., Park, S., Kim, D., Nguyen, T. A., Doan, T.-P., Jung, S., & Choi, D. “NaVo: Natural Voice Protection against Voice Cloning Attacks via Generative Universal Adversarial Audio.” *Proceedings of Interspeech*, pp. 5270–5275, 2026. doi:10.21437/Interspeech.2026-2944.  
  Links: [Paper](https://www.isca-archive.org/interspeech_2026/park26g_interspeech.pdf)

- [Spectral Masking and Interpolation Attack (SMIA): A Black-box Adversarial Attack against Voice Authentication and Anti-Spoofing Systems](./Adversarial_Examples/2026-SMIA.md)  
  *Annual Conference of the International Speech Communication Association (Interspeech), 2026*  
  Citation: Kamel, K., Dutta, H. S., Sood, K., & Aryal, S. “Spectral Masking and Interpolation Attack (SMIA): A Black-box Adversarial Attack against Voice Authentication and Anti-Spoofing Systems.” *Proceedings of Interspeech*, pp. 2189–2193, 2026. doi:10.21437/Interspeech.2026-2736.  
  Links: [Paper](https://www.isca-archive.org/interspeech_2026/kamel26_interspeech.pdf)

#### 其他正式发表

- [Attacker’s Noise Can Manipulate Your Audio-based LLM in the Real World (AN-LALM)](./Adversarial_Examples/2026-AN-LALM.md)  
  *Conference of the European Chapter of the Association for Computational Linguistics (EACL), 2026*  
  Citation: Sadasivan, V. S., Feizi, S., Mathews, R., & Wang, L. “Attacker’s Noise Can Manipulate Your Audio-based LLM in the Real World.” *Proceedings of the Conference of the European Chapter of the Association for Computational Linguistics*, 2026.  
  Links: [Paper](https://aclanthology.org/2026.eacl-long.66.pdf)

### 2025

#### A会

- [E2E-VGuard: Adversarial Prevention for Production LLM-based End-To-End Speech Synthesis](./Adversarial_Examples/2025-E2E-VGuard.md)  
  *Conference on Neural Information Processing Systems (NeurIPS), 2025*  
  Citation: Zhang, Z., Wang, D., Mi, Y., Wu, Z., Gao, J., Cao, Y., Ye, K., Xue, M., & Hao, J. “E2E-VGuard: Adversarial Prevention for Production LLM-based End-To-End Speech Synthesis.” *Advances in Neural Information Processing Systems*, 2025.  
  Links: [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/file/281e9aa15d152fb9c1dbd99e49579c5c-Paper-Conference.pdf) | [Code](https://github.com/wxzyd123/E2E-VGuard) | [Demo](https://wxzyd123.github.io/e2e-vguard/)

- [HarmonyCloak: Making Music Unlearnable for Generative AI](./Adversarial_Examples/2025-HarmonyCloak.md)  
  *IEEE Symposium on Security and Privacy (S&P), 2025*  
  Citation: Meerza, S. I. A., Sun, L., & Liu, J. “HarmonyCloak: Making Music Unlearnable for Generative AI.” *Proceedings of the IEEE Symposium on Security and Privacy*, pp. 430–448, 2025.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11023354) | [Demo](https://mosis.eecs.utk.edu/harmonycloak.html)

- [SafeSpeech: Robust and Universal Voice Protection Against Malicious Speech Synthesis](./Adversarial_Examples/2025-SafeSpeech.md)  
  *USENIX Security Symposium (USENIX Security), 2025*  
  Citation: Zhang, Z., Wang, D., Yang, Q., Huang, P., Pu, J., Cao, Y., Ye, K., Hao, J., & Yang, Y. “SafeSpeech: Robust and Universal Voice Protection Against Malicious Speech Synthesis.” *Proceedings of the USENIX Security Symposium*, pp. 4581–4600, 2025.  
  Links: [Paper](https://www.usenix.org/system/files/usenixsecurity25-zhang-zhisheng.pdf) | [Code](https://github.com/wxzyd123/SafeSpeech)

#### B会

- [Adversarial Attacks and Robust Defenses in Speaker Embedding based Zero-Shot Text-to-Speech System (SEAE)](./Adversarial_Examples/2025-SEAE.md)  
  *IEEE International Conference on Multimedia and Expo (ICME), 2025*  
  Citation: Li, Z., Shi, Y., Xu, Y., & Li, M. “Adversarial Attacks and Robust Defenses in Speaker Embedding based Zero-Shot Text-to-Speech System.” *Proceedings of the IEEE International Conference on Multimedia and Expo*, 2025.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11210164)

#### 其他正式发表

- [Universal Acoustic Adversarial Attacks for Flexible Control of Speech-LLMs (UAAA-SLLM)](./Adversarial_Examples/2025-UAAA-SLLM.md)  
  *Findings of the Association for Computational Linguistics (Findings of EMNLP), 2025*  
  Citation: Ma, R., Qian, M., Raina, V., Gales, M., & Knill, K. “Universal Acoustic Adversarial Attacks for Flexible Control of Speech-LLMs.” *Findings of the Association for Computational Linguistics: EMNLP*, 2025.  
  Links: [Paper](https://aclanthology.org/2025.findings-emnlp.990.pdf)

### 2024

#### B会

- [Adversarial Speech for Voice Privacy Protection from Personalized Speech Generation (AS-PSG)](./Adversarial_Examples/2024-AS-PSG.md)  
  *IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP), 2024*  
  Citation: Chen, S., Chen, L., Zhang, J., Lee, K. A., Ling, Z., & Dai, L. “Adversarial Speech for Voice Privacy Protection from Personalized Speech Generation.” *Proceedings of the IEEE International Conference on Acoustics, Speech and Signal Processing*, 2024.  
  Links: [Paper](https://arxiv.org/pdf/2401.11857) | [Demo](https://voiceprivacy.github.io/Adeversarial-Speech-with-YourTTS)

### 2023

#### 其他正式发表

- [VSMask: Defending Against Voice Synthesis Attack via Real-Time Predictive Perturbation](./Adversarial_Examples/2023-VSMask.md)  
  *ACM Conference on Security and Privacy in Wireless and Mobile Networks (WiSec), 2023*  
  Citation: Wang, Y., Guo, H., Wang, G., Chen, B., & Yan, Q. “VSMask: Defending Against Voice Synthesis Attack via Real-Time Predictive Perturbation.” *Proceedings of the ACM Conference on Security and Privacy in Wireless and Mobile Networks*, 2023.  
  Links: [Paper](https://dl.acm.org/doi/pdf/10.1145/3558482.3590189)

### 2021

#### 其他正式发表

- [Defending Your Voice: Adversarial Attack on Voice Conversion (HIN)](./Adversarial_Examples/2021-HIN.md)  
  *IEEE Spoken Language Technology Workshop (SLT), 2021*  
  Citation: Huang, C.-Y., Lin, Y. Y., Lee, H.-Y., & Lee, L.-S. “Defending Your Voice: Adversarial Attack on Voice Conversion.” *Proceedings of the IEEE Spoken Language Technology Workshop*, 552–559, 2021.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=9383529) | [Code](https://github.com/cyhuang-tw/attack-vc)

## Jailbreak

### 2026

#### A刊

- [AudioJailbreak: Jailbreak Attacks Against End-to-End Large Audio-Language Models](./Jailbreak/2026-AudioJailbreak.md)  
  *IEEE Transactions on Dependable and Secure Computing (TDSC), 2026*  
  Citation: Chen, G., Song, F., Zhao, Z., et al. “AudioJailbreak: Jailbreak Attacks Against End-to-End Large Audio-Language Models.” *IEEE Transactions on Dependable and Secure Computing*, 23(3), 2026.  
  Links: [Paper](https://arxiv.org/pdf/2505.14103) | [Code](https://github.com/M3LSP/AudioJailbreak)

#### A会

- [StyleBreak: Revealing Alignment Vulnerabilities in Large Audio-Language Models via Style-Aware Audio Jailbreak](./Jailbreak/2026-StyleBreak.md)  
  *AAAI Conference on Artificial Intelligence (AAAI), 2026*  
  Citation: Li, H., Zhou, C., Wang, C., et al. “StyleBreak: Revealing Alignment Vulnerabilities in Large Audio-Language Models via Style-Aware Audio Jailbreak.” *Proceedings of the AAAI Conference on Artificial Intelligence*, 2026.  
  Links: [Paper](https://ojs.aaai.org/index.php/AAAI/article/download/41093/45054)

- [Audio Jailbreak: An Open Comprehensive Benchmark for Jailbreaking Large Audio-Language Models (AJailBench)](./Jailbreak/2026-AJailBench.md)  
  *Annual Meeting of the Association for Computational Linguistics (ACL), 2026*  
  Citation: Song, Z., Jiang, Q., Cui, M., et al. “Audio Jailbreak: An Open Comprehensive Benchmark for Jailbreaking Large Audio-Language Models.” *Proceedings of the Annual Meeting of the Association for Computational Linguistics*, 2026.  
  Links: [Paper](https://aclanthology.org/2026.acl-long.1259.pdf) | [Code](https://github.com/PbRQianJiang/AudioJailbreak)

- [JALMBench: Benchmarking Jailbreak Vulnerabilities in Audio Language Models](./Jailbreak/2026-JALMBench.md)  
  *International Conference on Learning Representations (ICLR), 2026*  
  Citation: Peng, Z., Liu, Y., Sun, Z., Li, M., Luo, Z., Zheng, J., Dong, W., He, X., Wang, X., Xue, Y., Xu, S., & Huang, X. “JALMBench: Benchmarking Jailbreak Vulnerabilities in Audio Language Models.” *International Conference on Learning Representations*, 2026.  
  Links: [Paper](https://openreview.net/pdf?id=ZMQaoaF5tQ) | [Code](https://github.com/sfofgalaxy/JALMBench)

- [Acoustic Interference: A New Paradigm Weaponizing Acoustic Latent Semantic for Universal Jailbreak against Large Audio Language Models (AIA)](./Jailbreak/2026-AIA.md)  
  *International Conference on Machine Learning (ICML), 2026*  
  Citation: Wang, Y., Huang, Y., Liang, Z., Wu, X., & Liu, L. “Acoustic Interference: A New Paradigm Weaponizing Acoustic Latent Semantic for Universal Jailbreak against Large Audio Language Models.” *Proceedings of the International Conference on Machine Learning*, 2026.  
  Links: [Paper](https://arxiv.org/pdf/2605.18168) | [Demo](https://flaai.github.io/AIA_page)

#### B会

- [On Optimizing Multimodal Jailbreaks for Spoken Language Models](./Jailbreak/2026-JAMA.md)  
  *Annual Conference of the International Speech Communication Association (Interspeech), 2026*  
  Citation: Krishnan, A., Stańczak, K., & Klakow, D. “On Optimizing Multimodal Jailbreaks for Spoken Language Models.” *Proceedings of Interspeech*, pp. 6021–6026, 2026. doi:10.21437/Interspeech.2026-309.  
  Links: [Paper](https://www.isca-archive.org/interspeech_2026/krishnan26_interspeech.pdf) | [Code](https://repos.lsv.uni-saarland.de/akrishnan/multimodal-jailbreak-slm)

### 2025

#### A会

- [AdvWave: Stealthy Adversarial Jailbreak Attack against Large Audio-Language Models](./Jailbreak/2025-AdvWave.md)  
  *International Conference on Learning Representations (ICLR), 2025*  
  Citation: Kang, M., Xu, C., & Li, B. “AdvWave: Stealthy Adversarial Jailbreak Attack against Large Audio-Language Models.” *International Conference on Learning Representations*, 2025.  
  Links: [Paper](https://arxiv.org/pdf/2412.08608) | [Demo](https://violademo.github.io/)

- [Jailbreak-AudioBench: In-Depth Evaluation and Analysis of Jailbreak Threats for Large Audio Language Models](./Jailbreak/2025-Jailbreak-AudioBench.md)  
  *Conference on Neural Information Processing Systems (NeurIPS), Datasets and Benchmarks Track, 2025*  
  Citation: Cheng, H., Xiao, E., Shao, J., et al. “Jailbreak-AudioBench: In-Depth Evaluation and Analysis of Jailbreak Threats for Large Audio Language Models.” *Advances in Neural Information Processing Systems*, 2025.  
  Links: [Paper](https://papers.nips.cc/paper_files/paper/2025/file/0ff38d72a2e0aa6dbe42de83a17b2223-Paper-Datasets_and_Benchmarks_Track.pdf) | [Demo](https://researchtopic.github.io/Jailbreak-AudioBench_Page/)

#### B会

- [Audio Is the Achilles’ Heel: Red Teaming Audio Large Multimodal Models (RT-LALM)](./Jailbreak/2025-RT-LALM.md)  
  *Conference of the Nations of the Americas Chapter of the Association for Computational Linguistics: Human Language Technologies (NAACL-HLT), 2025*  
  Citation: Yang, H., Qu, L., Shareghi, E., & Haffari, G. “Audio Is the Achilles’ Heel: Red Teaming Audio Large Multimodal Models.” *Proceedings of the Conference of the Nations of the Americas Chapter of the Association for Computational Linguistics: Human Language Technologies*, 2025.  
  Links: [Paper](https://aclanthology.org/2025.naacl-long.468.pdf)

#### 其他正式发表

- [Who Can Withstand Chat-Audio Attacks? An Evaluation Benchmark for Large Audio-Language Models (CAA)](./Jailbreak/2025-CAA.md)  
  *Findings of the Association for Computational Linguistics (Findings of ACL), 2025*  
  Citation: Yang, W., Li, Y., Fang, M., Wei, Y., & Chen, L. “Who Can Withstand Chat-Audio Attacks? An Evaluation Benchmark for Large Audio-Language Models.” *Findings of the Association for Computational Linguistics: ACL*, 2025.  
  Links: [Paper](https://aclanthology.org/2025.findings-acl.884.pdf)

## Other Security

### 2027

#### A会

- [AgentShield: Fortifying Web Applications Against AI Agents and Agentic Browsers](./Other_Security/2027-AgentShield.md)  
  *IEEE Symposium on Security and Privacy (S&P), 2027*  
  Citation: Ali, M., Karim, N., Islam, R., Chauhan, J., Kuchhal, D., & Polakis, J. “AgentShield: Fortifying Web Applications Against AI Agents and Agentic Browsers.” *Proceedings of the IEEE Symposium on Security and Privacy*, 2027.  
  Links: [Paper](https://arxiv.org/pdf/2610.41181) | [Code](https://github.com/moizali01/AgentShield-SP27)

- [Bit Accuracy is not Enough: Revisiting User Capacity of Multi-bit Watermarks (IC)](./Other_Security/2027-IC.md)  
  *IEEE Symposium on Security and Privacy (S&P), 2027*  
  Citation: Ren, X., Zhang, Z., Du, L., Gao, Y., & Chen, M. “Bit Accuracy is not Enough: Revisiting User Capacity of Multi-bit Watermarks.” *Proceedings of the IEEE Symposium on Security and Privacy*, 2027.  
  Links: [Code](https://github.com/ZJU-TrustAID/Identity-Capacity) | [Demo](https://pub.trustaid.net/IC/demo/)

- [From GAN-Based Models to GPT-5: A Taxonomy-Guided Study of Human Performance in Detecting Deepfake Face Images (DFAT)](./Other_Security/2027-DFAT.md)  
  *IEEE Symposium on Security and Privacy (S&P), 2027*  
  Citation: Guo, Z., Jia, L., Sun, L., Chen, X., Yu, G., Wang, L., Yang, G., Stillwell, D., Holz, T., & Li, S. “From GAN-Based Models to GPT-5: A Taxonomy-Guided Study of Human Performance in Detecting Deepfake Face Images.” *Proceedings of the IEEE Symposium on Security and Privacy*, 2027.  
  Links: [Paper](https://arxiv.org/pdf/2610.23144) | [Code](https://doi.org/10.5281/zenodo.22843044)

- [ScrambleMark: Zero-Query Watermark-Agnostic Black-Box Evasion of Modern Speech Watermarking](./Other_Security/2027-ScrambleMark.md)  
  *IEEE Symposium on Security and Privacy (S&P), 2027*  
  Citation: Ma, B., Ding, W., Guo, H., Zhao, W., Li, X., Ding, L., Lu, Z., & Duan, R. “ScrambleMark: Zero-Query Watermark-Agnostic Black-Box Evasion of Modern Speech Watermarking.” *Proceedings of the IEEE Symposium on Security and Privacy*, 2027.  
  Links: [Paper](https://binhaoma.github.io/ScrambleMark/ScrambleMark.pdf) | [Code](https://github.com/binhaoma/ScrambleMark) | [Demo](https://scramblemark.github.io/)

### 2026

#### A刊

- [DRAW: Deep Robustness-Adjustable Watermarking](./Other_Security/2026-DRAW.md)  
  *IEEE Transactions on Dependable and Secure Computing (TDSC), 2026*  
  Citation: Fang, H., Chen, K., Qiu, Y., Zhang, J., Zhang, W., & Chang, E.-C. “DRAW: Deep Robustness-Adjustable Watermarking.” *IEEE Transactions on Dependable and Secure Computing*, 2026.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11613195)

- [DeepForgeSeal: Latent Space-Driven Semi-Fragile Watermarking for Deepfake Detection Using Adversarial Reinforcement Learning](./Other_Security/2026-DeepForgeSeal.md)  
  *IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI), 2026*  
  Citation: Fernando, T., Fookes, C., & Sridharan, S. “DeepForgeSeal: Latent Space-Driven Semi-Fragile Watermarking for Deepfake Detection Using Adversarial Reinforcement Learning.” *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 2026.  
  Links: [Paper](https://arxiv.org/pdf/2511.04949)

- [Efficient, Robust, and Anti-Collusion Fingerprinting of Image Diffusion Models](./Other_Security/2026-RFP.md)  
  *IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI), 2026*  
  Citation: Fei, J., Dai, Y., Xia, Z., Cao, X., Zhou, J., Piva, A., & Tondi, B. “Efficient, Robust, and Anti-Collusion Fingerprinting of Image Diffusion Models.” *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 2026.  
  Links: [Paper](https://arxiv.org/pdf/2606.12977)

- [ROBIN++: Unified Copyright Protection and Tamper Localization for Diffusion Models via Dual-Domain Synergistic Watermarking](./Other_Security/2026-ROBIN++.md)  
  *IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI), 2026*  
  Citation: Huang, H., Zeng, S., Wang, Q., Du, B., & Wu, Y. “ROBIN++: Unified Copyright Protection and Tamper Localization for Diffusion Models via Dual-Domain Synergistic Watermarking.” *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 2026.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11652963) | [Code](https://github.com/Hannah1102/ROBIN)

#### A会

- [PathMark: Protecting Intellectual Property of Mixture-of-Expert LLMs via Path Watermarks](./Other_Security/2026-PathMark.md)  
  *ACM SIGSAC Conference on Computer and Communications Security (CCS), 2026*  
  Citation: Gao, Y., Wang, Q., Yuan, Y., Huang, R., Chen, L., Ji, Z., & Wang, S. “PathMark: Protecting Intellectual Property of Mixture-of-Expert LLMs via Path Watermarks.” *Proceedings of the ACM SIGSAC Conference on Computer and Communications Security*, 2026.  
  Links: [Paper](https://arxiv.org/pdf/2607.03688) | [Code](https://github.com/ifen1/PathMark_in)

- [Rel-Zero: Harnessing Patch-Pair Invariance for Robust Zero-Watermarking Against AI Editing](./Other_Security/2026-Rel-Zero.md)  
  *IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2026*  
  Citation: Chen, P., Liu, Y., Gu, X., Chen, X., Liu, W., & Wang, W. “Rel-Zero: Harnessing Patch-Pair Invariance for Robust Zero-Watermarking Against AI Editing.” *Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition*, pp. 3337–3346, 2026.  
  Links: [Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_Rel-Zero_Harnessing_Patch-Pair_Invariance_for_Robust_Zero-Watermarking_Against_AI_Editing_CVPR_2026_paper.pdf) | [Code](https://github.com/JerCCC7/Rel-Zero)

- [SPDMark: Selective Parameter Displacement for Robust Video Watermarking](./Other_Security/2026-SPDMark.md)  
  *IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2026*  
  Citation: Fares, S., Tastan, N., & Nandakumar, K. “SPDMark: Selective Parameter Displacement for Robust Video Watermarking.” *Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition*, pp. 10303–10312, 2026.  
  Links: [Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Fares_SPDMark_Selective_Parameter_Displacement_for_Robust_Video_Watermarking_CVPR_2026_paper.pdf) | [Code](https://github.com/Samar-Fares/SPDMark)

- [MOLM: Mixture of LoRA Markers](./Other_Security/2026-MOLM.md)  
  *International Conference on Learning Representations (ICLR), 2026*  
  Citation: Fares, S., Tastan, N., Hussein, N. H., & Nandakumar, K. “MOLM: Mixture of LoRA Markers.” *International Conference on Learning Representations*, 2026.  
  Links: [Paper](https://openreview.net/pdf?id=1fYQOZovHR) | [Code](https://github.com/Samar-Fares/MOLM-Watermark)

- [Spherical Watermark: Encryption-Free, Lossless Watermarking for Diffusion Models](./Other_Security/2026-Spherical-Watermark.md)  
  *International Conference on Learning Representations (ICLR), 2026*  
  Citation: Hu, X., Jin, J., Li, S., Peng, W., Zhang, X., & Qian, Z. “Spherical Watermark: Encryption-Free, Lossless Watermarking for Diffusion Models.” *International Conference on Learning Representations*, 2026.  
  Links: [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/file/bb97e9a7c811904c9b01f51fde66edcf-Paper-Conference.pdf)

- [Learning to Watermark in the Latent Space of Generative Models (DistSeal)](./Other_Security/2026-DistSeal.md)  
  *International Conference on Machine Learning (ICML), 2026*  
  Citation: Rebuffi, S.-A., Tran, T., Lacatusu, V., Fernandez, P., Souček, T., Jovanović, N., Sander, T., Elsahar, H., & Mourachko, A. “Learning to Watermark in the Latent Space of Generative Models.” *Proceedings of the International Conference on Machine Learning*, 2026.  
  Links: [Paper](https://arxiv.org/pdf/2601.16140) | [Code](https://github.com/facebookresearch/distseal)

- [CLaW: Codec-Guided Adaptive Latent Watermarking for Traceable Diffusion Image Generation](./Other_Security/2026-CLaW.md)  
  *Conference on Neural Information Processing Systems (NeurIPS), 2026*  
  Citation: Song, H., Yu, L., Li, C., Jiang, P., Fang, M., & Xie, H. “CLaW: Codec-Guided Adaptive Latent Watermarking for Traceable Diffusion Image Generation.” *Advances in Neural Information Processing Systems*, 2026.  
  Links: [Paper](https://arxiv.org/pdf/2610.39160)

- [WRATH: Turning Watermark Robustness Against Itself via a Watermark-Agnostic Black-Box Invalidation Attack](./Other_Security/2026-WRATH.md)  
  *IEEE Symposium on Security and Privacy (S&P), 2026*  
  Citation: Jiang, N., Hu, J., Sun, B., Sim, T., & Han, J. “WRATH: Turning Watermark Robustness Against Itself via a Watermark-Agnostic Black-Box Invalidation Attack.” *Proceedings of the IEEE Symposium on Security and Privacy*, pp. 379–397, 2026.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11573391)

- [A Distortion-minimization Watermarking Framework for Large Language Models: Larger Capacity, Stronger Robustness and Higher Quality](./Other_Security/2026-DMW.md)  
  *USENIX Security Symposium (USENIX Security), 2026*  
  Citation: Zhai, L., Shang, X., Zhang, L., & Hu, P. “A Distortion-minimization Watermarking Framework for Large Language Models: Larger Capacity, Stronger Robustness and Higher Quality.” *Proceedings of the USENIX Security Symposium*, 2026.  
  Links: [Paper](https://www.usenix.org/system/files/usenixsecurity26-zhai.pdf)

#### B会

- [Learning to Evade: Adaptive Attacks on Audio Watermarking](./Other_Security/2026-AWM.md)  
  *Annual Conference of the International Speech Communication Association (Interspeech), 2026*  
  Citation: Ding, W., Guo, H., Duan, R., Wang, G., Wang, Y., Chen, M., & Yan, Q. “Learning to Evade: Adaptive Attacks on Audio Watermarking.” *Proceedings of Interspeech*, pp. 3032–3041, 2026. doi:10.21437/Interspeech.2026-814.  
  Links: [Paper](https://www.isca-archive.org/interspeech_2026/ding26b_interspeech.pdf) | [Demo](https://adaptiveaudiowmattack.github.io/)

#### B刊

- [SLIM: Stable Latent Integration for Robust Watermark in Diffusion Model](./Other_Security/2026-SLIM.md)  
  *IEEE Transactions on Circuits and Systems for Video Technology (TCSVT), 2026*  
  Citation: Kong, X., Chen, P., Li, B., Yuan, J., Cai, Z., Wu, H., & Liang, L. “SLIM: Stable Latent Integration for Robust Watermark in Diffusion Model.” *IEEE Transactions on Circuits and Systems for Video Technology*, 2026.  
  Links: [Paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=11449245) | [Code](https://github.com/XiaoxiKong/SLIM)

#### 其他正式发表

- [An Efficient Watermarking Method for Latent Diffusion Models via Low-Rank Adaptation and Dynamic Loss Weighting](./Other_Security/2026-EW-LoRA.md)  
  *Expert Systems With Applications (ESWA), 2026*  
  Citation: Lin, D., Li, Y., Tondi, B., Lin, K., Li, B., & Barni, M. “An Efficient Watermarking Method for Latent Diffusion Models via Low-Rank Adaptation and Dynamic Loss Weighting.” *Expert Systems With Applications*, vol. 331, Article 133172, 2026.  
  Links: [Paper](https://www.sciencedirect.com/science/article/pii/S0957417426020816/pdfft?isDTMRedir=true&download=true)

### 2025

#### A会

- [Scalable Dual Fingerprinting for Hierarchical Attribution of Text-to-Image Models](./Other_Security/2025-FI-LoRA.md)  
  *IEEE/CVF International Conference on Computer Vision (ICCV), 2025*  
  Citation: Fei, J., Dai, Y., Yu, P., Kong, Z., Zhou, J., & Xia, Z. “Scalable Dual Fingerprinting for Hierarchical Attribution of Text-to-Image Models.” *Proceedings of the IEEE/CVF International Conference on Computer Vision*, 2025.  
  Links: [Paper](https://openaccess.thecvf.com/content/ICCV2025/papers/Fei_Scalable_Dual_Fingerprinting_for_Hierarchical_Attribution_of_Text-to-Image_Models_ICCV_2025_paper.pdf) | [Code](https://github.com/jumpycat/FI-LORA)

- [SynTag: Enhancing the Geometric Robustness of Inversion-based Generative Image Watermarking](./Other_Security/2025-SynTag.md)  
  *IEEE/CVF International Conference on Computer Vision (ICCV), 2025*  
  Citation: Fang, H., Chen, K., Ma, Z., Deng, J., Li, Y., Zhang, W., & Chang, E.-C. “SynTag: Enhancing the Geometric Robustness of Inversion-based Generative Image Watermarking.” *Proceedings of the IEEE/CVF International Conference on Computer Vision*, 2025.  
  Links: [Paper](https://openaccess.thecvf.com/content/ICCV2025/papers/Fang_SynTag_Enhancing_the_Geometric_Robustness_of_Inversion-based_Generative_Image_Watermarking_ICCV_2025_paper.pdf)

- [Hidden in the Noise: Two-Stage Robust Watermarking for Images](./Other_Security/2025-WIND.md)  
  *International Conference on Learning Representations (ICLR), 2025*  
  Citation: Arabi, K., Feuer, B., Witter, R. T., Hegde, C., & Cohen, N. “Hidden in the Noise: Two-Stage Robust Watermarking for Images.” *International Conference on Learning Representations*, 2025.  
  Links: [Paper](https://proceedings.iclr.cc/paper_files/paper/2025/file/999fcab97007ebef0cda9949550b4a9e-Paper-Conference.pdf) | [Code](https://github.com/Kasraarabi/Hidden-in-the-Noise)

- [Robust Watermarking Using Generative Priors Against Image Editing: From Benchmarking to Advances (VINE)](./Other_Security/2025-VINE.md)  
  *International Conference on Learning Representations (ICLR), 2025*  
  Citation: Lu, S., Zhou, Z., Lu, J., Zhu, Y., & Kong, A. W.-K. “Robust Watermarking Using Generative Priors Against Image Editing: From Benchmarking to Advances.” *International Conference on Learning Representations*, 2025.  
  Links: [Paper](https://openreview.net/pdf?id=OHp20fyvs2) | [Code](https://github.com/Shilin-LU/VINE)

- [Watermarking Autoregressive Image Generation](./Other_Security/2025-WMAR.md)  
  *Conference on Neural Information Processing Systems (NeurIPS), 2025*  
  Citation: Jovanović, N., Labiad, I., Souček, T., Vechev, M., & Fernandez, P. “Watermarking Autoregressive Image Generation.” *Advances in Neural Information Processing Systems*, vol. 38, 2025.  
  Links: [Paper](https://arxiv.org/pdf/2506.16349) | [Code](https://github.com/facebookresearch/wmar)

### 2024

#### A会

- [AquaLoRA: Toward White-box Protection for Customized Stable Diffusion Models via Watermark LoRA](./Other_Security/2024-AquaLoRA.md)  
  *International Conference on Machine Learning (ICML), 2024*  
  Citation: Feng, W., Zhou, W., He, J., Zhang, J., Wei, T., Li, G., Zhang, T., Zhang, W., & Yu, N. “AquaLoRA: Toward White-box Protection for Customized Stable Diffusion Models via Watermark LoRA.” *Proceedings of the International Conference on Machine Learning*, 2024.  
  Links: [Paper](https://raw.githubusercontent.com/mlresearch/v235/main/assets/feng24k/feng24k.pdf) | [Code](https://github.com/Georgefwt/AquaLoRA)

## 分级核对表

下表仅记录本目录涉及的会议/期刊在 CCF 2026 中的归类；不代表单篇论文质量评级。页码为正式目录 PDF 的页面序号。

| 会议/期刊简称 | CCF 2026 | 本文排序组 | 目录 PDF 页码 |
|---|---|---|---|
| TDSC | CCF A刊 | A刊 | 17 |
| TIFS | CCF A刊 | A刊 | 17 |
| TPAMI | CCF A刊 | A刊 | 51 |
| AAAI | CCF A会 | A会 | 57 |
| ACL | CCF A会 | A会 | 57 |
| ACM MM | CCF A会 | A会 | 47 |
| CCS | CCF A会 | A会 | 20 |
| CVPR | CCF A会 | A会 | 57 |
| ICCV | CCF A会 | A会 | 57 |
| ICLR | CCF A会 | A会 | 57 |
| ICML | CCF A会 | A会 | 57 |
| NDSS | CCF A会 | A会 | 20 |
| NeurIPS | CCF A会 | A会 | 57 |
| S&P | CCF A会 | A会 | 20 |
| USENIX Security | CCF A会 | A会 | 20 |
| ECAI | CCF B会 | B会 | 58 |
| EMNLP | CCF B会 | B会 | 58 |
| ICASSP | CCF B会 | B会 | 48 |
| ICME | CCF B会 | B会 | 48 |
| IJCAI | CCF B会 | B会 | 58 |
| Interspeech | CCF B会 | B会 | 48 |
| NAACL-HLT | CCF B会 | B会 | 58 |
| PR | CCF B刊 | B刊 | 53 |
| TASLP | CCF B刊 | B刊 | 52 |
| TASLPRO | CCF B刊 | B刊 | 52 |
| TCSVT | CCF B刊 | B刊 | 45 |
| DSP | 未列入 CCF 2026 目录 | 其他正式发表 | — |
| EACL | 未列入 CCF 2026 目录 | 其他正式发表 | — |
| ESWA | CCF C刊 | 其他正式发表 | 54 |
| Findings of ACL | Findings；不计入 CCF 目录 | 其他正式发表 | — |
| Findings of EMNLP | Findings；不计入 CCF 目录 | 其他正式发表 | — |
| IJCB | CCF C会 | 其他正式发表 | 60 |
| IJCNN | CCF C会 | 其他正式发表 | 60 |
| KBS | CCF C刊 | 其他正式发表 | 55 |
| SLT | CCF C会 | 其他正式发表 | 50 |
| SPL | CCF C刊 | 其他正式发表 | 46 |
| T-BIOM | 未列入 CCF 2026 目录 | 其他正式发表 | — |
| WiSec | CCF C会 | 其他正式发表 | 22 |
| arXiv | 预印本 | 预印本 | — |

分级来源：[CCF 官方发布说明](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml)；[第七版正式目录 PDF（存档镜像）](https://raw.githubusercontent.com/LovenSar/CCF_RANK/55ca5eae67c26d518c6a8b71ee5827a053086f20/%E7%AC%AC%E4%B8%83%E7%89%88%E4%B8%AD%E5%9B%BD%E8%AE%A1%E7%AE%97%E6%9C%BA%E5%AD%A6%E4%BC%9A%E6%8E%A8%E8%8D%90%E5%9B%BD%E9%99%85%E5%AD%A6%E6%9C%AF%E4%BC%9A%E8%AE%AE%E5%92%8C%E6%9C%9F%E5%88%8A%E7%9B%AE%E5%BD%95%EF%BC%88%E6%AD%A3%E5%BC%8F%E7%89%88%EF%BC%89-CCF-ABC.pdf)。TASLPRO 对应正式目录中更名后的 TASLP，同属 B刊；Findings 不纳入目录分级。
