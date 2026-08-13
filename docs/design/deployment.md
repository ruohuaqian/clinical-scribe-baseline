# 部署模式：终端、病例转录服务与 EMR

## 目标

Baseline 不是只运行在医生电脑上的单体程序。首期应支持同一套核心契约在单机工作站、医院内网边缘和医院中心服务三种模式运行。医生电脑或 Android 平板是终端；EMR 仍是医院内网的客户机—服务端系统，负责正式病历的保存、签名、版本与审计。

首期部署的语音主线固定为 MOSS-Transcribe-Diarize。移动端本地 ASR、移动端 MOSS 量化和低内存 Profile 是后续硬件适配与性能验证，不参与基线验收。

```text
医生电脑 / Android 平板（终端）
  ├─ 录音控制、无状态草稿更新快捷键、草稿与候选展示
  ├─ 可选：当前 EMR 编辑框的文本注入
  └─ HTTPS / mTLS（院内网络）
             ↓
Clinical Scribe Service（localhost、科室边缘或院内中心）
  ├─ 会话、转写游标、DraftPatch 与版本合并
  ├─ MOSS、Qwen、可选 LoRA Adapter
  ├─ 药典、模板、参考范围与审计
  └─ 受控 EMR Adapter
             ↓
EMR 集成平台 / EMR 服务端 / HIS、LIS、PACS
```

## 模式一：单机

所有组件在一台 Windows、Linux 或 macOS 医生电脑上运行，终端通过 `localhost` 调用服务。音频不离开设备。适合开发、离线试用、小诊所和网络受限场景。

该模式可以使用较小的 Qwen3 1.7B Q4，也可使用 4B Q4。MOSS 与 LLM 可排队或按需加载。EMR 无接口时，仅允许受控粘贴当前可编辑字段；不自动保存或签名。

## 模式二：院内边缘服务

每个科室或少量诊室共享一台院内部署的 GPU/CPU 边缘服务器。医生电脑和平板只采集音频、触发草稿更新、显示结果。音频、转写和草稿在医院内网内传输和保存。

适合需要较好响应速度、但不希望每台诊室电脑配置 GPU 的科室。模型、药典、模板、参考范围和 LoRA Adapter 可由科室统一管理。

## 模式三：院内中心服务

医院机房或私有云提供统一 Clinical Scribe Service，多诊室和多个科室以经认证的院内客户端接入。该模式适合并发、统一审计、统一模型版本和医院级 EMR 集成。

服务端应按医院账号、终端、就诊会话和科室做最小权限隔离；模型服务不得通过公网暴露。需要跨院区访问时，使用院方 VPN、零信任接入或受管移动设备通道，而不是把患者音频上传至公共云。

## Android 查房模式（终端优先）

Android 平板在首期作为完全可用的终端，常见实现由轻到重为：

1. **PWA / 浏览器客户端（推荐先做）**：安装为主屏应用，录音、快捷键替代按钮、草稿和候选在浏览器中完成；通过院内 HTTPS API 调用服务。
2. **原生 Android 客户端**：适合需要后台录音、蓝牙麦克风、脚踏/外设按键、设备证书、MDM 管理或更严格离线缓存控制的医院。
3. **平板本地推理**：后续实验模式。高端 Android 平板可运行量化 MOSS 或小 LLM，但完整 MOSS + 临床 LLM 的稳定性、散热、续航和升级管理通常不适合医院首选部署。

### Android 系统语音转写（后续 Provider）

Android 的 `SpeechRecognizer` / 设备厂商语音服务可以作为 `AndroidSystemAsrProvider` 复用。设备已经安装离线中文语言包时，它可能在本地执行；部分设备或语言配置则可能要求网络，并且行为会随厂商、Android 版本、语言包与系统服务变化。

因此系统听写适合做“零下载、快速试用”的 Provider，不能作为医院生产部署唯一的 ASR 依赖。终端必须显示 Provider 的离线可用性、语言能力和运行状态；医院可以禁用任何可能出网的系统语音服务。生产离线 Profile 应可切换到受控的离线 ASR Provider。

查房时默认仍需要连接医院内网：医院受管 Wi-Fi 是首选；没有 Wi-Fi 时使用院方 VPN 或零信任接入。原因不是模型一定在服务器，而是病人上下文、EMR、审计和数据治理通常都在院内系统中。

平板可做有限的离线兜底：本地加密暂存短音频和待发送的草稿更新，网络恢复后上传到院内服务；离线期间不写入 EMR，也不应假装已同步。该能力必须可由医院策略关闭。

### 平板本地 MOSS 的硬切片策略（后续实验）

平板端使用 MOSS 时，草稿更新快捷键同时是当前音频片段的**硬边界**：按下后立即封存“上次触发边界到当前时刻”的音频，MOSS 只处理该封存片段并输出带时间戳、匿名说话人标签的转写。下一片段从按键后的新音频开始，不带前一片段音频重叠，也不重新转写、修改或回看既往音频。

```text
录音开始 → 片段 A 累积 → 按快捷键 → 封存并转写 A → DraftPatch A
                                  ↓
                            片段 B 开始累积 → 按快捷键 → 封存并转写 B → DraftPatch B
```

这是一种明确的资源控制策略：MOSS 的峰值内存随音频长度增长，硬切片确保每次只加载有限长度的音频。片段之间可能在一句话中切断；产品将该限制视为医生主动选择的思考边界，而非后台隐式重叠和回溯。草稿层仍可读取当前草稿与事实记忆来追加新内容，但不得因新片段而重新处理旧音频。

## 终端与服务端契约

终端统一调用：

```text
create_session(optional_context)
append_audio(session_id, audio_chunk)
trigger_draft_update(session_id)
get_draft(session_id)
get_suggestions(session_id, field_id)
close_session(session_id)
```

`optional_context` 可包含年龄、性别、科室、当前模板和参考范围配置；它来自 EMR/挂号等前置系统，但不是 Baseline 的主数据职责。

服务端返回完整草稿、增量版本和候选；终端或 EMR Adapter 只负责显示和插入当前可编辑字段。服务端不得调用 EMR 的保存、提交、签名或归档操作。

## 模型 Provider 插拔

终端和服务端都通过能力接口选择 Provider，而不是把 MOSS、Qwen 或特定移动运行时硬编码进产品。Provider 可由配置、设备能力和医院策略选择：

```text
AsrProvider
  transcribe(audio, options) -> TranscriptSegment[]

ClinicalModelProvider
  infer(context, draft, config) -> DraftPatch

TerminologyProvider
  suggest(entity, context, limit=3) -> Candidate[]

AdapterProvider
  load(package) / unload() / capabilities()
```

典型 Android Profile：

```yaml
profile: android-local
asr:
  provider: android-system-asr # 或 controlled-offline-asr
  require_offline: true
clinical_model:
  provider: llama-cpp-android
  model: qwen3-1.7b-q4
  adapter: disabled
terminology:
  provider: sqlite-local
```

同一终端可切换为 `hospital-network` Profile：ASR 和临床推理改为医院内网服务，UI、快捷键、草稿和 EMR 文本注入不变。Provider 包必须声明模型许可证、运行位置、是否可能联网、内存预算、支持语言、设备 ABI 与版本兼容性。

## 安全要求

- 所有诊疗数据默认只在设备或医院内网传输和保存；
- 终端到服务端使用 HTTPS，生产环境使用医院身份认证与设备/客户端认证；
- 平板启用屏幕锁、全盘加密、应用沙箱与 MDM（如院方具备）；
- 会话使用短期访问令牌，关闭会话后终端清理本地缓存；
- 原始音频和逐字转写按保留策略自动删除；
- EMR 仍是唯一正式病历源，Baseline 产物始终是草稿。
