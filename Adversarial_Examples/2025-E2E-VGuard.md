# E2E-VGuard: Adversarial Prevention for Production LLM-based End-To-End Speech Synthesis

## 0. 摘要翻译

生产级 LLM-based 端到端语音合成系统让语音克隆变得更容易：用户只需上传一段语音，平台后台可先用 ASR 自动转写，再用音频与转写文本训练或提示 TTS 模型。已有主动防护方法通常假设攻击者拥有人工标注文本，或者只破坏说话人音色；但在真实端到端接口中，ASR 转写本身也成为可攻击环节。E2E-VGuard 因此同时从音色与发音两个层面保护语音：用多说话人/音色编码器与 MFCC 特征抽取器构造可迁移的音色扰动，用针对 ASR 的目标式对抗样本诱导错误转写，再用心理声学频域掩蔽与 $\ell_2$ 约束控制听感。作者在 16 个开源 TTS、3 个商用语音克隆 API、7 个 ASR 系统以及中英文数据集上验证，结果显示该方法能显著降低克隆音频与原说话人的相似度，并提高合成语音的 WER，同时保留受保护原音频的可用性。

## 1. 方法动机

这篇论文的核心动机不是“让原始音频听起来坏掉”，而是让攻击者拿到公开音频后无法稳定复制说话人的声音，也无法得到清晰可用的合成发音。它瞄准的是现实里越来越常见的语音克隆流程：用户上传 reference audio，服务端用 ASR 得到文本，再将音频与文本交给端到端 TTS / LLM-based TTS 训练或条件生成。

现有语音防护方法有三个缺口。第一，只破坏 speaker embedding 或 reference prompt 不一定能覆盖 fine-tuning 场景，因为攻击者可用受保护音频重新训练模型。第二，许多方法假设攻击者已经有正确文本，而真实生产 API 往往直接从音频走 ASR 转写。第三，只让音色不相似还不够，攻击者仍可能生成可懂语音；只破坏发音也不够，攻击者仍可能泄露音色。因此 E2E-VGuard 把保护目标拆成两个互补方向：timbre prevention 与 pronunciation prevention。

## 2. 威胁模型解读

防御者拥有待发布的原始语音 $x$，可在上传前加入小幅扰动，生成受保护语音 $x'$。攻击者之后只能获得 $x'$，可能使用开源 TTS 或商用 API 进行端到端语音克隆。论文特别强调两类攻击路径：

1. fine-tuning-based end-to-end speech synthesis：攻击者用受保护语音与 ASR 自动转写文本微调 TTS，例如 GPT-SoVITS、VITS、CosyVoice 等；
2. zero-shot / LLM-based speech synthesis：攻击者直接把受保护语音作为 prompt/reference，让模型抽取音色并生成目标文本语音，例如 Index-TTS、FireRedTTS、Step-Audio-TTS、Spark-TTS、XTTS、FishSpeech、Dia 等。

攻击者可采用去噪、重采样、mel 重构、量化、滤波、MP3、速度/音高变化、真实录放等方式削弱扰动；也可能绕过 ASR，人工标注正确文本。防御者不假设知道攻击者最终使用哪个 TTS，只使用一组代理编码器、特征抽取器与目标 ASR 优化扰动。因此论文中的“迁移性”是经验验证结论，不是对任意未知商业模型的形式化保证。

## 3. 方法设计与复现级理解

### 3.1 总体目标：同时破坏 ASR 转写、说话人表征和可感知扰动

给定原音频 $x$，E2E-VGuard 优化受保护音频 $x'=x+\delta$。总目标由三部分组成：

$$
L(x') = L_{asr}(x') + \alpha L_{fea}(x') + \beta L_{psy}(x')
$$

约束为：

$$
\|x'-x\|_p \le \epsilon,\quad x'\in[-1,1]^T
$$

其中 $L_{asr}$ 负责让后台 ASR 输出目标错误文本，$L_{fea}$ 负责降低或迁移说话人/音色特征，$L_{psy}$ 负责让扰动低于心理声学掩蔽阈值。论文最终使用 $\alpha=500$、$\beta=5\times 10^{-3}$、$\epsilon=8/255$，并优化 500 次迭代。

这三个损失对应三个不同的安全目标。$L_{asr}$ 不是为了欺骗人耳，而是为了污染端到端系统的自动转写文本；$L_{fea}$ 不是为了改变语义，而是为了让 TTS 学不到或抽不准说话人音色；$L_{psy}$ 则约束扰动不能破坏用户正常发布音频的可用性。

### 3.2 音色防护：encoder ensemble + MFCC 的可迁移特征扰动

E2E-VGuard 使用 6 类特征源：VITS 的 posterior encoder、GPT-SoVITS 的 posterior encoder、MFCC、WavLM、CosyVoice 中的 CAM++、StyleTTS2 的 style encoder。这里的设计意图是覆盖不同 TTS 系统使用的音色/风格表示，而不是只攻击单一 speaker encoder。MFCC 作为传统声学特征补充深度编码器，减少防护只在某一类神经 embedding 上有效的风险。

无目标音色防护的损失为：

$$
L_{fea}(x') =
\sum_{i=1}^{k} CS(E_i(x), E_i(x')) + CS(M(x), M(x'))
$$

其中 $E_i$ 是第 $i$ 个音色编码器，$M$ 是 MFCC 特征抽取器，$CS$ 是 cosine similarity。由于整体目标被最小化，这一项会推动 $x'$ 与 $x$ 在多种音色特征空间中相似度降低。无目标模式的优点是搜索空间更大，不强行把说话人推向某个具体目标，因此更适合泛化破坏。

目标式音色防护则先选择一个与原说话人最不相似的目标音频 $x_t$，再把受保护语音的特征推向该目标：

$$
L_{fea}(x') =
-\sum_{i=1}^{k} CS(E_i(x_t), E_i(x')) - CS(M(x_t), M(x'))
$$

负号表示在最小化时会提高 $x'$ 与 $x_t$ 的相似度。论文沿用类似 AntiFake 的策略选择差异最大的目标说话人，而不是简单随机选择异性说话人。目标式模式的直觉是：与其只让原音色“变远”，不如把攻击者抽取到的音色引向另一个身份。

### 3.3 发音防护：把端到端链路中的 ASR 作为攻击面

端到端语音克隆系统常在后台用 ASR 自动生成训练文本。如果 ASR 转写错了，攻击者后续 fine-tuning 就会使用错误文本-音频对，TTS 学到的文本到发音映射会被污染。E2E-VGuard 因此构造目标式 ASR 对抗样本，使 $ASR(x')$ 接近指定目标文本 $y_t$：

$$
L_{asr}(x') = F(ASR(x'), y_t)
$$

其中 $F$ 可用 CTC loss；论文实验中目标 ASR 主要采用 Wav2vec2，并额外测试 Whisper、Conformer、CitriNet 等 7 个 ASR 系统的迁移与鲁棒性。

目标文本的选择与音色模式绑定。若使用无目标音色防护，系统从一个长文本集合 $Y$ 中截取与原 ASR 文本长度匹配的片段作为 $y_t$；若使用目标式音色防护，则使用目标说话人音频 $x_t$ 的 ASR 转写作为 $y_t$。这样做的关键不是让 ASR 输出乱码，而是让错误文本仍具有自然语言结构，使端到端 TTS 在训练时更容易被“合理但错误”的标签带偏。

### 3.4 感知约束：频域掩蔽 + $\ell_2$ 抑制扰动可听性

论文采用 V-Cloak 中的频域心理声学掩蔽。原始音频 $x$ 被视为 masker，扰动 $x'-x$ 被视为 maskee；只要扰动在每个频点低于原音频的 masking threshold，人耳更难感知。令 $F$ 为频点数，$\theta_x(f)$ 为原音频在频点 $f$ 的掩蔽阈值，$p_{x'-x}(f)$ 为扰动的 log-magnitude PSD，则：

$$
L_{psy}(x') =
\frac{1}{F}\sum_{f=1}^{F}
\max\left(0, p_{x'-x}(f)-\theta_x(f)\right)
$$

此外，作者加入 $\ell_2$ 范数，因为相关工作认为它与人类听感相关性更好：

$$
L_2(x') = \|x'-x\|_2
$$

算法中实际感知项可理解为频域掩蔽惩罚与 $\ell_2$ 扰动约束共同作用。优化结束后，$x'$ 会被 clamp 回 $[-1,1]$，确保仍是合法音频波形。

### 3.5 训练与生成流程

E2E-VGuard 的算法流程如下：

1. 随机初始化扰动 $\delta\in[-\epsilon,\epsilon]$，得到 $x'=x+\delta$；
2. 每轮迭代先计算 ASR 目标损失 $C_1=F(ASR(x'),y_t)$；
3. 根据无目标或目标式模式计算音色损失 $C_2$；
4. 计算心理声学与 $\ell_2$ 感知损失 $C_3$；
5. 合成总损失：

$$
C = C_1 + \alpha C_2 + \beta C_3
$$

6. 用 PGD 风格的符号梯度更新扰动，并投影回 $\epsilon$ 球：

$$
\delta = Clamp\left(-sign(\nabla_x C),-\epsilon,\epsilon\right)
$$

7. 更新受保护音频：

$$
x' = Clamp(x+\delta,-1,1)
$$

这里需要注意一个复现细节：论文算法写的是符号梯度与 clamp，但没有在主文给出步长、随机种子、音频预处理、目标文本池构造等全部工程细节。若复现，重点不只是把损失写出来，还要保证 ASR 前处理、TTS 采样率、MFCC 与多 encoder 的输入格式一致，否则不同模块的梯度尺度会明显影响 $\alpha,\beta$ 的有效范围。

### 3.6 复现配置表

| 项目 | 论文设置 |
|---|---|
| 硬件 | 单张 NVIDIA 4090 GPU |
| 优化迭代 | 500 iterations |
| 扰动半径 | $\epsilon=8/255$ |
| 权重 | $\alpha=500,\ \beta=5\times10^{-3}$ |
| 目标 ASR | Wav2vec2；附录扩展到 Whisper base/small/medium/large、Conformer、CitriNet |
| 音色特征 | VITS posterior encoder、GPT-SoVITS posterior encoder、MFCC、WavLM、CAM++、StyleTTS2 style encoder |
| 数据集 | LibriTTS、CMU ARCTIC、THCHS30；80/20 训练测试划分，需验证集时从训练集取 10% |
| 评估 TTS | fine-tuning：GPT-SoVITS、CosyVoice、Llasa-1B、Llasa-8B、StyleTTS2、VITS；zero-shot：Index-TTS、FireRedTTS-1S、Step-Audio-TTS、Spark-TTS、XTTS、FishSpeech、Dia；ICL：VALLE-X、E2-TTS、F5-TTS |
| 商用 API | ByteDance、Alibaba、MiniMax |
| 指标 | WER、SIM、SNR、PESQ、MOS |

## 4. 与其他方法对比

| 方法 | 主要保护对象 | 优点 | 边界 |
|---|---|---|---|
| AttackVC | 语音识别/声纹识别式攻击迁移到语音克隆 | 可直接生成 waveform 扰动 | 对生产级端到端 TTS 与 ASR-driven 流程覆盖不足 |
| AntiFake | speaker encoder / timbre 表征 | 对零样本语音克隆有较强音色破坏 | 主要关注音色，不显式破坏 ASR 转写与发音 |
| POP / POP+ESP | fine-tuning 语音合成防护 | 针对训练期可用性污染，关注 pivotal objective | 对端到端 ASR 自动标注和 LLM-based 模型覆盖不完整 |
| SafeSpeech | 训练期语音克隆防护 | 同时考虑音色与合成质量，具有较强迁移性 | 仍以 TTS 训练目标为主，对生产 API 的 ASR-driven 链路不是核心建模对象 |
| E2E-VGuard | 端到端/生产级语音克隆，含 ASR+TTS 链路 | 同时攻击 ASR 转写、音色特征和心理声学可感知性；覆盖 fine-tuning、zero-shot、ICL、商用 API | 计算开销较高；对完全人工标注文本的攻击虽仍有效但保护逻辑会少掉 ASR 环节 |

E2E-VGuard 的新意在于把“发音错误”从结果指标提前到攻击链路本身：不是等 TTS 合成后再评估 WER，而是在训练/克隆前用 ASR 对抗样本污染端到端接口自动生成的文本。这使它比只攻击 speaker embedding 的方法更贴近生产 API。

## 5. 实验表现与优势

fine-tuning 场景中，E2E-VGuard 在 6 个模型上均显著降低 SIM 并提高 WER。以 LibriTTS 保护数据为例，无目标模式在 GSV 上达到 WER 66.471、SIM 0.123，在 VITS 上达到 WER 95.740、SIM 0.106；目标式模式进一步提高了部分模型的 WER，例如 VITS 达到 125.299、GSV 达到 94.812。论文还报告，相比最强 baseline，目标式模式平均 WER 有明显提升；无目标模式在音色相似度下降上更强。

zero-shot / LLM-based 场景中，E2E-VGuard 对 Index-TTS、FireRedTTS-1S、Step-Audio-TTS、Spark-TTS、XTTS、FishSpeech、Dia-1.6B 等模型仍具有迁移性。论文报告 E2E-VGuard 的平均 WER 为 21.603%（UT）与 23.604%（T），高于 AntiFake 的 4.932% 与 SafeSpeech 的 19.255%。这说明它不是只对微调式 TTS 有效，也能影响依赖 reference prompt 的工业级或 LLM-based 模型。

ICL-based TTS 测试进一步说明方法不完全依赖某个 speaker encoder。F5-TTS、E2-TTS、VALLE-X 中，无目标模式的 SIM 分别降到 0.053、0.138、0.175；目标式模式则显著提高 F5-TTS 与 E2-TTS 的 WER，分别为 70.034 与 84.913。该结果支持作者关于 encoder ensemble 迁移性的主张。

商用 API 测试是论文中最贴近现实的一部分。ByteDance、Alibaba、MiniMax 三个黑盒平台上，E2E-VGuard 将平均 SIM 从 0.689 降到 0.203，并提高 WER。虽然论文没有公开每个商业系统的内部架构，但这一结果说明扰动不只是针对开源代理模型过拟合。

消融实验表明三个损失项都必要。去掉 $L_{psy}$ 与 $L_2$ 会增强攻击效果，但 SNR/PESQ 明显下降，说明听感约束不是装饰项。去掉 $L_{fea}$ 后，GSV 的 SIM 升到 0.409，音色泄露明显；去掉 $L_{asr}$ 后，GSV 的 WER 降到 49.059，发音破坏变弱。完整 UT 模式在 VITS/GSV 上兼顾较低 SIM 与较高 WER，同时 SNR 18.523、PESQ 1.949，形成较好的防护-听感折中。

鲁棒性方面，论文测试了 spectral gating、denoiser、resample、mel 重构、量化、滤波、speed、Gaussian noise、time masking、pitch shifting、MP3、tanh distortion、BPF/LPF/HPF 等。Mel 重构会明显降低部分保护效果，但 SIM 仍保持较低；去噪后平均 SIM 仍约为 0.238/0.252。真实录放实验中，作者在平均 22 dBA 的安静环境下，用 Lenovo 笔记本扬声器播放、VIVO/XiaoMi 手机约 1 米外录音，再用 GSV 克隆，得到平均 WER 72.615%、SIM 0.068，说明 over-the-air 传输并不会直接抹掉扰动。

## 6. 学习与应用

如果把这篇论文用于自己的语音安全整理，应把它放在“对抗样本/主动语音防护”而不是传统水印。它不嵌入可检测消息，也不追求版权溯源；它追求的是在用户发布语音前加入对抗扰动，使后续端到端语音克隆失效。

复现时最小可行版本可以先做三步：

1. 只用 Wav2vec2 构造 $L_{asr}$，验证受保护语音是否能诱导目标文本；
2. 加入 WavLM 或 ECAPA 类 speaker embedding 损失，观察 SIM 是否下降；
3. 再加入心理声学频域掩蔽与 $\ell_2$，调 $\beta$，观察 SNR/PESQ 与保护效果的折中。

完整复现难点在多模块梯度对齐：ASR、多个 TTS encoder、MFCC、心理声学模型的采样率和归一化方式必须一致。工程上还要考虑每条音频优化约 100 秒量级的开销；论文附录报告 LibriTTS 上 UT 每样本约 97.982 秒，T 每样本约 111.495 秒，目标式模式更慢主要来自 target speaker selection。

## 7. 总结

E2E-VGuard 的贡献是把端到端语音克隆中的 ASR 自动转写纳入防护面，并与多编码器音色扰动和心理声学约束结合起来。它解决的是“公开音频被生产级 LLM/TTS 系统克隆”的实际威胁，而不是单一模型上的 adversarial demo。实验覆盖面较广，包括 fine-tuning、zero-shot、ICL、商用 API、去噪/增强和真实录放；因此证据链比只在少数开源模型上测试的方法更扎实。

主要限制也明确。第一，逐条音频优化开销较高，不适合大规模低延迟在线保护。第二，如果攻击者完全人工标注正确文本，ASR 攻击面的收益会下降；论文显示仍有 timbre 与 pronunciation 层面的保护，但威胁模型已变化。第三，商用 API 测试只能黑盒评估结果，不能证明所有生产系统都会受同样影响。第四，心理声学约束改善了可用性，但 PESQ 仍不算高，受保护语音的轻微噪声在高保真场景中可能被察觉。

## 8. 图表精读与证据链

图 1/2 类似的端到端流程图说明了论文的关键设定：攻击者不需要文本，平台后台用 ASR 自动生成文本，再训练或调用语音合成模型。这是 E2E-VGuard 与传统语音克隆防护最大的区别。

表 1 是 fine-tuning 场景主结果。它同时报告 WER、SIM、SNR、PESQ，因此能判断方法不是单纯靠加大噪声取胜。E2E-VGuard UT 在 SIM 上通常更强，T 在 WER 上通常更强，二者对应不同防护偏好。

表 2 与表 3 支撑迁移性。表 2 覆盖工业级与 LLM-based zero-shot TTS；表 3 覆盖不显式依赖 speaker encoder 的 ICL TTS。两者共同说明 encoder ensemble + MFCC 的设计不只是攻击某个具体模型内部层。

图 2 的商用 API 结果提供真实系统证据。平均 SIM 从 0.689 降到 0.203 是比开源模型更有说服力的黑盒验证，但因为商用系统不可复现，后续研究需要更多公开 benchmark。

表 4 是最重要的消融表。$L_{asr}$、$L_{fea}$、$L_{psy}+L_2$ 分别对应发音、音色、听感三个目标，去掉任一项都会破坏平衡。这张表证明该方法不是简单把 AntiFake 与 ASR attack 拼起来，而是有明确多目标权衡。

表 5 与真实录放实验说明鲁棒性。Mel 重构是较强削弱手段，但仍无法完全恢复；真实扬声器-麦克风链路下仍保持低 SIM 与高 WER，说明扰动具有一定 over-the-air 稳定性。

## 9. 复现难度与适合人群

复现难度：高。原因是它需要同时跑 ASR、多个音色/风格编码器、心理声学模型、多种 TTS 微调/零样本评估，还要做商用 API 或至少黑盒模型验证。若只复现核心思路，可先在 Wav2vec2 + WavLM/ECAPA + 一个 TTS 上做单模型验证；若复现论文级结果，需要较多 GPU 时间、音频预处理一致性和主观/客观评价流程。

适合人群：语音深伪防护、TTS 安全、对抗样本、个人声音隐私保护方向研究者；也适合做生产级语音克隆风险评估的人。若研究重点是水印检测、版权追踪或可验证嵌入消息，这篇不是直接水印论文，但可作为“主动保护”对照方法。

## 10. 简短全面总结

E2E-VGuard 面向生产级 LLM-based 端到端语音合成中的未授权声音克隆。它观察到真实语音克隆 API 往往不要求用户提供文本，而是在后台先用 ASR 转写，再把文本与音频送入 TTS 训练或生成，因此防护不能只关注说话人 embedding。方法将总目标拆为三项：$L_{asr}$ 让 ASR 输出目标错误文本，污染训练标签；$L_{fea}$ 通过多 encoder 与 MFCC 降低或迁移音色表征；$L_{psy}$ 与 $\ell_2$ 约束让扰动尽量不可感知。实验覆盖 16 个开源 TTS、3 个商用 API、7 个 ASR 系统和中英文数据集，显示该方法能同时提高克隆语音 WER、降低 SIM，并在去噪、增强和真实录放下保持一定鲁棒性。它的主要价值是把端到端 ASR+TTS 链路作为一个整体安全对象；主要代价是计算开销高，且对人工标注文本、强自适应攻击和更多闭源系统仍需进一步验证。

## 11. 论文写作逻辑分析

论文的叙事顺序比较清晰：先从生产级 LLM-based TTS 的使用方式切入，指出“上传音频即可克隆”的接口背后隐含 ASR 自动转写；再说明传统 voice protection 只保护音色或假设人工文本，无法完整覆盖端到端链路；随后把方法拆成 pronunciation prevention、timbre prevention、imperceptibility 三个可实验验证的目标。实验部分也按威胁强度递进：先测 fine-tuning，再测 zero-shot/LLM-based，再测 ICL 模型和商用 API，最后用消融与鲁棒性解释为什么每个模块必要。

写作上的强点是指标与威胁目标匹配：WER 对应发音可用性，SIM 对应身份泄露，SNR/PESQ/MOS 对应原音频可用性。弱点是工程细节披露仍不足以无摩擦复现，尤其是多编码器输入格式、目标文本池、PGD 步长和商用 API 评测细节。整体上，这篇更像一篇面向真实系统的主动防护论文，而不是单纯 adversarial attack 论文。
