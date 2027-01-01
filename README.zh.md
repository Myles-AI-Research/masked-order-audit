# 自适应掩码生成的最优固定顺序审计

[English](README.md)

生成器已经填好了位置 1、2 和 4。它能跳过位置 3 的空格，先填位置 5 吗？规则上这么小的变化，就会改变需要测试的固定顺序数。

**对于 22 个二元位置，允许这样跳过空格，会使所需的固定顺序从最少 3 种增加到 121 种。** 我们固定在位置 1 首次抽样，共用同一张表，并将最终输出分布与严格为正的外部参考分布 P 进行比较。每次测试针对一种完整顺序，返回一个精确的前向 KL 分数。

| 首次抽样后可以选择的位置 | 最坏情况下的 KL 倍数 | 最少分数测试次数 | 保存所有预测时的运行次数 | 不同掩码数 |
| --- | ---: | ---: | ---: | ---: |
| A. 第一个空格，或其紧邻的右侧位置（若该位置为空） | 3 | 3 | 2 | 42 |
| B. 第一个或第二个空格，无论两者相距多远 | 121 | 121 | 21 | 232 |

我们用前向 KL 散度 D(P ‖ Q) 衡量生成序列与参考分布的偏离程度。数值越大，偏离越大。策略可以针对不同序列走不同路径，从而遇到任何单一固定顺序都无法同时遇到的误差。

这里的倍数将自适应损失与**所有固定排列中的最大损失**比较，也包括从其他位置开始的排列。对于每份最小测试列表，将其中的分数相加，就能给出所有允许的确定性策略的损失上界。最后两列采用另一种接口，在每个掩码下保存对每个空格的预测。若只检查**一个已知策略**，直接重放每个序列只需调用 22 次。上述计数不包括参考分布的推理开销。

[论文](paper.pdf) · [LaTeX](paper.tex) · [重新编译](BUILD.md) · [测试生成器](audit.py) · [22 位示例](example22.py) · [Lean 结果与局限](FORMAL.md) · [许可](#attribution-and-licenses)

[Order Stability in Masked Generation](https://openreview.net/forum?id=HlLfzdx4Qe) 已经证明了一般情形下自适应顺序与固定顺序之间的差距，并给出了重放公式。这里我们针对一个受限的策略族，给出精确的最坏情况倍数和相应的最小测试列表。即使解码器总是选择置信度严格更高的合法位置，也能在概率介于 1/4 与 3/4 之间时达到上述两个倍数。论文给出了构造实例，并已完成[部分 Lean 核验](FORMAL.md)。

**[v1.1.0 中的 8 位实验](experiment/README.md)。** 我们在同一个合成分布上训练了三个小型网络。对于这三个网络，在两种规则下，即使是最坏的自适应损失，也始终小于所有固定排列中的最大损失。若要求固定顺序也遵守同样的合法操作规则，比较结果就会改变。在六种情形中的一种，选择置信度更高的空格带来的损失比最坏的合法固定顺序高 2.34%。其余五种情形的损失均低于该基准。运行 `python -B experiment/replay.py`，即可在 CPU 上利用保存的预测核验全部六种情形。该实验作为独立补充材料随理论论文一同提供。

## 复现主要数值

仅需 Python 3.10 或更新版本及其标准库。在仓库根目录运行以下命令。

```sh
python -B check_files.py
python -B example22.py
python -B audit.py 5 1
python -B verify.py
```

[example22.py](example22.py) 输出的前两行给出了使用外部参考分布时的结果。

| 规则 | 固定顺序下的最大 KL（奈特） | 自适应 KL（奈特） | 比值 |
| --- | ---: | ---: | ---: |
| 物理相邻位置 | 0.046527852 | 0.139583555 | 3 |
| 第二个空格 | 0.001091563 | 0.132079063 | 121 |

这个示例在中间切分处对按时间顺序记录的全部 2,048 种历史分组，用整数跟踪各自的参考权重，并用数值方法调整二元概率。它检查列表中的每种顺序是否恰好遇到一次计入代价的闭合操作，并核验任意排列都不可能遇到两次这样的操作。22 位计算使用了第 3 至 6 节中的重放恒等式和置信度严格不等的证明。[verify.py](verify.py) 中的 6 位检验独立重建完整输出分布，并比较全部 720 种排列。

## 选择测试列表

```sh
python -B audit.py 22 1 --counts
python -B audit.py 22 21 --counts
python -B audit.py 22 21 --anchor --masks
```

命令 `python -B audit.py 5 1` 会以从 1 开始编号的数组形式输出 12345、13254 和 12435。分别计算从 P 到每种顺序下完整输出分布的前向 KL 散度，再将三个数相加。即使策略是在查看表格后才选定的，也满足这个上界。若概率为正但不设固定下限，则对每个分数向量，都能达到其各分量之和。第 9 节讨论设有固定下限的情形。

* 参数分别为长度 n 和到第二个空格的最大距离 h。物理相邻时取 h = 1，允许第二个空格在任意距离时取 h = n，按顺序直接解码时取 h = 0。
* 在位置 1 首次抽样。每次选择时只能看到已揭示的位置及其取值，且必须在下一次抽样前做出选择。不允许重新掩码、联合批量抽样、使用隐藏的历史信息或提前知道下一位的值。
* 当 n ≥ 2 时，令 D = min(h + 1, n − 1)。使用外部参考分布时的倍数是对 d 从 1 到 D 的 min(d, n − d) 求和。n = 1 时倍数为 1。仅当 P 等于该表自身从左到右生成的分布时，才可使用 `--anchor`。这会将倍数和分数测试次数各减一。长度为 22 且允许选择第二个空格时，需要 120 次分数测试，或 20 次保存所有位置预测的运行，覆盖 230 个相关掩码。
* `--masks` 会改变接口。在**同一条参考序列**上，对每个掩码保留所有位置的预测，包括路径上未采取的操作所对应的预测。这些运行提供了重建分数所需的各行数据。单靠这些运行各自的完整顺序分数，无法获得上述保证。`relevant_masks` 排除已知代价为零的掩码。`--counts` 会省略列表输出。

## 总体、样本与成本

[envelope.py](envelope.py) 对一条抽样序列计算最大路径代价和、所有有效代价之和，以及所需调用的不同有效掩码数。回调函数接收整数位掩码和从 0 开始编号的可选位置，返回从位置到该序列当前可见赋值下的**局部**前向 KL 散度的映射。每条序列调用一次。可运行的示例见 [verify.py](verify.py) 中的 `sampling`。

```python
from envelope import envelope, upper
from math import log
maximum, total, calls = envelope(5, 1, lambda mask, options: dict.fromkeys(options, 0.01))
assert abs(maximum - 0.05) < 1e-12 and calls == 8
limit = upper(mean=0.05, span=5*log(4), N=4096, alpha=0.05)
```

示例使用恒定的行代价和一个用作演示的样本均值。对于相互独立的参考序列，若模型给每个位值的概率至少为 1/4，则路径统计量的取值跨度至多为 n log 4。第 10 节给出了单侧 Hoeffding 界的适用假设，并解释了多重比较。样本上的最大值可以利用未来的位。`exact` 仅以可观测的历史为条件，计算极小规模问题的真正最优值。它需要参考分布和模型的精确条件概率，空间开销可能达到指数级。

当 n = 6 时，规则 B 需要 9 次分数测试。不使用缓存时，每条序列要调用模型 54 次。复用掩码计算只需 16 次。直接重放一个策略需要 6 次。如果已知的候选策略只有少数几个，建议先用重放。所有计数均不考虑参考分布推理、批处理和跨序列复用。本文不对训练后模型的速度、任务质量或一般性的总变差（TV）倍数作出主张。

## 复现与检查

`verify.py` 的预期控制台输出见 [results.txt](results.txt)。核验程序独立探索合法掩码，在 500 种参数组合下检查两类列表，测试删除操作，计算全部 720 种排列下完整的 6 位分布，比较精确决策与事后知晓结果时的决策，对置信度舍入做压力测试，并核验长度从 16 到 24 时的均衡路由。参考概率质量采用精确整数表示，对数和二分法采用浮点计算。不同平台之间可能出现微小数值差异。

**v1.1.1 的论文排版更新。** [PDF](paper.pdf) 现采用 JMLR 官方预印本样式。[LaTeX 源文件](paper.tex)保留了论文 v1.0 的结果、证明、局限和命题编号。核验程序根据示例重新计算三张表中的所有数值行，并与该源文件核对。请按[编译说明](BUILD.md)获取锁定版本的样式、重新生成并检查 PDF。[历史源文件](paper.typ)仍与 [v1.1.0 的 PDF](https://github.com/Myles-AI-Research/masked-order-audit/blob/v1.1.0/paper.pdf) 对应。

## Lean 证明

> *我需要一个能依靠的人（I need someone to Lean on）*

[Audit.lean](Audit.lean) 在明确的结构假设下证明了分块构造、导致下界的障碍和输出 KL 散度的相关结果。从原始解码器推出所有这些假设的论证，目前仍只有纸面证明。[FORMAL.md](FORMAL.md) 将这一核心缺口与其他概率和抽样论证区分开来。其中还给出了在依赖就绪后用一条命令检查全部 72 份公理列表的方法。[SHA256SUMS](SHA256SUMS) 记录了除校验和文件自身以外的包内内容。请在生成构建产物前进行检查，例如运行 `sha256sum -c SHA256SUMS`，或使用随包提供的 `python -B check_files.py`。

<a id="attribution-and-licenses"></a>
## 署名与许可

* 原创程序（包括代码片段）、Lean 源文件和构建配置（项目中的 `*.py` 文件，包括 `experiment/` 下的文件，以及 `requirements.txt`、`Audit.lean`、`lean-toolchain`、`lakefile.toml`、`.gitattributes`）采用 [MIT 许可证](LICENSE-MIT)。分发副本或实质性部分时须保留该声明。`paper.tex` 中的 AI4Math 初始模板以及 `build.py`、`check_pdf.py` 适用单独的 [MIT 许可声明](STYLE-LICENSE)，该声明必须随这些材料保留。
* 原创论文正文、排版源文件、表格和说明文字（`paper.pdf`、`paper.tex` 和 `paper.typ` 中的原创论文内容、两份 README 文件、`BUILD.md`、`FORMAL.md` 和 `results.txt` 中的原创文字）采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。署名时请使用 *Optimal Fixed-Order Audits for Adaptive Masked Generation*，并附上[项目链接](https://github.com/Myles-AI-Research/masked-order-audit)、适用版本（[研究材料 v1.1.1](https://github.com/Myles-AI-Research/masked-order-audit/tree/v1.1.1) 或[论文 v1.0](paper.pdf)）、许可链接、现有声明和改动说明。在版权保护适用的范围内，`experiment/scores.json` 和 `experiment/logits.csv.gz` 在编排及呈现方面的原创贡献也适用相同的 CC BY 4.0 条款。
* 上述各项许可均仅适用于贡献者享有相应权利的原创材料。事实性输出和校验和供核验使用。外部论文、文中注明出处的数学结果、工具输出、库和字体保留各自的条款。本包不含外部模型、权重、数据集、论文副本或依赖项源码树。PDF 嵌入了 [Latin Modern](https://ctan.org/pkg/lm)、[Computer Modern](https://ctan.org/pkg/cm) 和 [AMS 字体](https://ctan.org/pkg/amsfonts)的子集。[JMLR 样式](BUILD.md)需另行获取。外部工具包括 [Python](https://docs.python.org/3/license.html)、[PyTorch](https://github.com/pytorch/pytorch/blob/main/LICENSE)、[Tectonic](https://tectonic-typesetting.github.io/)、[pypdf](https://github.com/py-pdf/pypdf)、[pdfplumber](https://github.com/jsvine/pdfplumber)、[Lean](https://github.com/leanprover/lean4) 和 [Mathlib](https://github.com/leanprover-community/mathlib4)。
* 证明推导、稿件撰写、软件开发和实验核验均使用了 OpenAI Codex 辅助。详见文中的披露和参考文献。这是一份经过内部核验的研究材料。
