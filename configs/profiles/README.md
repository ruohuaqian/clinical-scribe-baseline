# 设备 Profile

> 当前 Baseline 仅以 `hospital-network` 和等价的本地工作站部署为交付基线：服务端使用 MOSS-Transcribe-Diarize。所有 `android-*` Profile 是后续设备兼容性实验设计，不是首期支持范围或性能承诺。

Profile 是 Provider 与资源预算的组合配置。它不改变核心 `ClinicalDraft`、`DraftPatch`、模板或 EMR Adapter 契约。

| Profile | 目标设备 | 语音 | 病历推理 | 适用范围 |
| --- | --- | --- | --- | --- |
| `hospital-network` | 医生电脑或平板终端 + 院内服务 | MOSS-Transcribe-Diarize | 院内 Qwen 服务 | 当前基线/医院生产部署 |
| `android-6gb-baseline` | 6GB RAM Android 平板 | 系统或轻量离线 ASR | Qwen3 0.6B Q4 | 后续实验 |
| `android-8gb-local` | 8GB RAM Android 平板 | 受控离线 ASR | Qwen3 1.7B Q4 | 后续实验 |
| `android-16gb-experimental` | 16GB RAM Android 平板 | 可选离线说话人分离或量化 MOSS | Qwen3 1.7B Q4 | 后续实验 |

## 6GB 基础版约束

6GB 版本不是“实时大模型版”。它采用持续轻量转写、医生快捷键触发的分段推理，并且让 ASR 与 LLM 串行运行，避免峰值内存叠加。输入只包含新增片段、当前草稿和短事实记忆；不把完整长转写反复放入 0.6B 模型。

默认不加载 LoRA、说话人分离和大上下文。药品词典、参考范围、模板和草稿版本仍保留，因此它可以独立完成病例草稿、药物候选和数值提示。

### 断句与说话人

Android 系统听写通常只提供文本和不稳定的标点，不能被假设为拥有可靠的诊室说话人分离。Baseline 因此将这两项拆成独立能力：

- **断句**：`vad-turn-segmenter` 结合本地 VAD 的静音边界、ASR 最终结果和标点恢复，将连续录音切为短转写片段；最长片段被强制截断，避免小 LLM 接收无限长输入。
- **说话人归属**：6GB Profile 默认 `unknown-speaker`，不做虚假的医患分类；8GB/16GB 允许加载轻量匿名说话人嵌入 Provider，但仅作 best-effort 线索。
- **病例推理**：始终允许无归属对话。LLM 依赖完整问诊上下文、问答结构、后续确认与病例模板做医生式归纳；说话人标签是加分项，不是生成草稿的前提。

重叠发言、极短插话、环境噪声和无声停顿无法可靠恢复为轮次。6GB 平板 Profile 的产品文案和 UI 必须明确显示“无说话人分离”，但不得要求医生手工标注角色。对于需要可审计的精细逐轮记录，应切换到 `hospital-network` 或能提供成熟 diarization 的离线 ASR Provider。

系统启动前必须检查：设备可用内存、Provider 是否离线、模型 ABI 兼容性和剩余存储。任一条件不满足时，提示用户选择更轻 Profile 或切换到 `hospital-network`，不可在后台静默降级到可能联网的系统 ASR。
