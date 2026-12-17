# subtitle-generator

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yuka9611/subtitle-generator/blob/main/subtitle_generator.ipynb)

使用 MOSS 生成带说话人和时间戳的 SRT/ASS 字幕。

## 使用

1. 在 Colab 中选择当前 GPU 运行时。若 Colab 预装 NumPy 低于 pyannote 4 所需的 2.2.2，初始化会先将 NumPy 固定到 2.2.6 并自动重启一次 kernel；重连后再次运行全部单元格即可。对于 2.2.2 以上且低于 3 的 NumPy（含 2.4.x），优先保留 Colab 原生版本，并按已安装 Numba/SciPy 等包声明的依赖检查实际兼容性，不再固定上限为 2.3。其余 SciPy/Numba/Torch/Transformers 保持 Colab 配套版本。
2. 配置 `HF_TOKEN`（pyannote 全局说话人识别需要）：先打开 https://huggingface.co/pyannote/speaker-diarization-community-1 点击 **Agree and access repository** 接受许可，再在 https://huggingface.co/settings/tokens 创建 **Fine-grained** Access Token，勾选 **Read access** 与 **Access to public gated repositories / gated models**，最后在 Colab 右侧 **🔑 Secrets** 新建 `HF_TOKEN` 并打开本 Notebook 的访问开关。
3. 按顺序运行 Notebook（未配置 `HF_TOKEN` 时会自动回退到 MOSS 拼接 + 后处理合并，不会中断）。pyannote 核心子依赖仍固定到原有版本组合，MOSS 本体使用 `--no-deps` 安装；初始化新增 Numba/librosa 导入自检。若提示原生依赖不兼容，请使用配套的 Colab 运行时，不要单独强制降级 NumPy。若初始化提示内存/磁盘 NumPy 或 SciPy 版本不一致，请删除当前 Colab 运行时后重新连接。
4. 选择音频或视频。
5. 设置语言、热词和预期说话人数。
6. 下载与视频同名的 SRT/ASS 或诊断包。

`ja` 使用日语原文转写提示。每个 MOSS 推理单元（包括 Rescue）都会检查疑似整段英语翻译：正文的拉丁字母占比至少 95%，且达到 80 个拉丁字母，或达到 48 个拉丁字母及 8 个词时，先换提示重试一次；持续异常的主识别单元继续缩短分块，无法再拆分时停止，Rescue 异常结果不进入正式字幕。短英文词、专有名词和正常日英混说通常保留。这是字符启发式，不能判断音频里是否确实存在长英语发言，也不能证明日文转写准确；检查过程记录在 `moss_language_diagnostics.json`。改变语言或语言提示开关后，需要重新运行参数、参考音频及后续单元。

预期说话人数：留空为自动；整数 1–99 会把最终说话人固定为该数量；`8+` 表示至少 8 人。人数由 pyannote community-1 在整段音频上全局约束（`num_speakers` / `min_speakers=8` / 自动），再把 MOSS 各分块的 local speaker 按时间 overlap 映射到全局 `S01…S0N`；检测到的人数不足目标时不虚构，保留实际人数并记录警告。pyannote 不可用时回退到证据拼接 + 确定性合并。热词预设（原神/星铁）已扩充为游戏内专有名词（概念、地名、人名及日语声优名）。ClearVoice 默认关闭。

详细架构和验证要求见 [docs/architecture.md](docs/architecture.md) 与 [docs/runbooks/notebook-validation.md](docs/runbooks/notebook-validation.md)。
