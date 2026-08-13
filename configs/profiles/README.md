# 设备 Profile

Profile 是 Provider 与资源预算的组合配置。它不改变核心 `ClinicalDraft`、`DraftPatch`、模板或 EMR Adapter 契约。

| Profile | 目标设备 | 语音 | 病历推理 | 适用范围 |
| --- | --- | --- | --- | --- |
| `android-6gb-baseline` | 6GB RAM Android 平板 | 优先系统离线 ASR，失败时受控离线 ASR | Qwen3 0.6B Q4 | 单会话基础本地版 |
| `android-8gb-local` | 8GB RAM Android 平板 | 受控离线 ASR | Qwen3 1.7B Q4 | 推荐本地查房版 |
| `android-16gb-experimental` | 16GB RAM Android 平板 | 可选离线说话人分离 | Qwen3 1.7B Q4，可选兼容 LoRA | 实验与性能评估，不是医院默认版 |
| `hospital-network` | 医生电脑或平板 | 院内 ASR 服务 | 院内 Qwen 服务 | 医院生产部署 |

## 6GB 基础版约束

6GB 版本不是“实时大模型版”。它采用持续轻量转写、医生快捷键触发的分段推理，并且让 ASR 与 LLM 串行运行，避免峰值内存叠加。输入只包含新增片段、当前草稿和短事实记忆；不把完整长转写反复放入 0.6B 模型。

默认不加载 LoRA、说话人分离和大上下文。药品词典、参考范围、模板和草稿版本仍保留，因此它可以独立完成病例草稿、药物候选和数值提示。

系统启动前必须检查：设备可用内存、Provider 是否离线、模型 ABI 兼容性和剩余存储。任一条件不满足时，提示用户选择更轻 Profile 或切换到 `hospital-network`，不可在后台静默降级到可能联网的系统 ASR。
