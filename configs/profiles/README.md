# 设备 Profile

> 当前 Baseline 仅以 `hospital-network` 和等价的本地工作站部署为交付基线：服务端使用 MOSS-Transcribe-Diarize。所有 `android-*` Profile 是后续设备兼容性实验设计，不是首期支持范围或性能承诺。

Profile 是 Provider 与资源预算的组合配置。它不改变核心 `ClinicalDraft`、`DraftPatch`、模板或 EMR Adapter 契约。

| Profile | 目标设备 | 语音 | 病历推理 | 适用范围 |
| --- | --- | --- | --- | --- |
| `hospital-network` | 医生电脑或平板终端 + 院内服务 | MOSS-Transcribe-Diarize | 院内 Qwen 服务 | 当前基线/医院生产部署 |
| `android-8gb-moss-q4` | 8GB RAM Android 平板 | MOSS Q4 | Qwen3 0.6B Q4 | 本地 MOSS 验证档 |
| `android-12gb-moss-q5` | 12GB RAM Android 平板 | MOSS Q5，失败时降至 Q4 | Qwen3 1.7B Q4 | 推荐本地 MOSS 档 |

## 平板 MOSS 约束

8GB/12GB 版本都不是“并发实时大模型版”。医生快捷键封存当前音频片段，MOSS 与病例 LLM 串行运行，避免峰值内存叠加。输入只包含新增片段、当前草稿和短事实记忆；不把完整长转写反复放入病例模型。

默认不加载 LoRA 和大上下文，但 MOSS 的匿名说话人分离、药品词典、参考范围、模板和草稿版本完整保留。

### 断句与说话人

量化 MOSS 本身提供转写、时间戳和匿名说话人分离。它使用触发器硬切片来约束每次推理的内存：

- **断句**：快捷键封存片段；片内由 MOSS 输出时间戳和匿名轮次。
- **说话人归属**：保留 MOSS 的 `[Sxx]` 匿名标签，不映射真实医患身份。
- **病例推理**：读取 MOSS 转写、当前草稿与短事实记忆，以增量 `DraftPatch` 更新草稿。

量化 MOSS 在 Android 的峰值内存、速度与热管理必须在指定设备上验证。若 Q5 无法稳定运行，Profile 只允许明确回退至 Q4；若 Q4 仍无法满足预算，应切换到 `hospital-network`，而不是静默替换为非 MOSS ASR。

## Profile 驱动的模型选择

运行时根据选定 `profile` 的资源预算和 Provider manifest 选择模型；不是根据运行中猜测任意切模型。

```text
profile → 检查 RAM、ABI、存储、运行时兼容性 → 选择声明的 MOSS quant → 加载 Provider
```

发生内存不足或不兼容时，只能按该 Profile 声明的 `fallback_model` 回退，或者显式提示切换 Profile。所有回退都应可见并记录，不能静默改变模型或上传音频。

系统启动前必须检查：设备可用内存、Provider 是否离线、模型 ABI 兼容性和剩余存储。任一条件不满足时，提示用户选择更轻 Profile 或切换到 `hospital-network`，不可在后台静默降级到可能联网的系统 ASR。
