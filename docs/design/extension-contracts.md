# 扩展契约

## ClinicalInference

稳定的核心推理接口。输入为累计转写、新增转写、当前 `ClinicalDraft`、模板与临床配置；输出为 `DraftPatch`、药物候选和内部推理元数据。

```text
infer(context, draft, clinical_config) -> DraftPatch
```

运行时可使用无 LoRA 基座，或在不改变接口的情况下加载兼容的 LoRA Adapter。

## ModelProvider

模型能力以 Provider 包注册，适用于服务端与 Android 等终端。Provider 不改变 `ClinicalDraft` 或 `DraftPatch` 合同。

```text
AsrProvider.transcribe(audio, options) -> TranscriptSegment[]
ClinicalModelProvider.infer(context, draft, config) -> DraftPatch
TerminologyProvider.suggest(entity, context, limit=3) -> Candidate[]
TurnSegmentationProvider.segment(audio, asr_result) -> TranscriptSegment[]
SpeakerAttributionProvider.attribute(segments) -> SpeakerHint[]
```

Provider manifest 至少声明：名称、版本、许可证、模型来源、运行时、支持平台/ABI、所需内存、支持语言、是否需要网络、是否支持离线、输入输出限制和安全能力。Android 系统听写以 `AndroidSystemAsrProvider` 形式实现；医院可通过策略仅允许明确声明 `offline=true` 的 Provider。

`TurnSegmentationProvider` 与 `SpeakerAttributionProvider` 必须独立声明能力等级。断句可以来自 VAD、ASR 标点或端点检测；说话人归属可以是 `unavailable`、`best-effort-anonymous` 或 `reliable-anonymous`。核心临床推理不得要求存在说话人标签，也不得把不可靠标签写成医生/患者事实。

Provider 还必须声明片段边界策略：`continuous`、`vad-finalized` 或 `trigger-hard-cut`。`trigger-hard-cut` 用于内存受限的本地 MOSS：草稿更新触发器封存当前音频片段，后续处理不得回看、重叠或重新转写已封存音频。

## AdapterPackage

可部署 LoRA 包最小内容：

```text
adapter_model.safetensors
adapter_config.json
manifest.json
compatible_base_models.json
template_profile.json
evaluation_report.json
license_and_data_provenance.md
```

`manifest.json` 必须声明基础模型、量化兼容性、模板版本、适用科室、训练数据来源说明和评测版本。Adapter 可启用、禁用、切换和回退，不能修改 Baseline 核心代码。

## EmrAdapter

EMR Adapter 的许可能力严格限定为：

```text
get_edit_context() -> template_id, field_id, optional patient context
insert_text(field_id, primary_text)
get_alternatives(field_id) -> candidate texts
```

禁止接口：保存、提交、签名、归档、处方、诊断写入、数据库直连、完整病历读取与历史病历检索。

## TrainingDataContract

训练样本围绕增量更新，而不是仅有“整段对话到最终病历”。

```json
{
  "current_draft": {},
  "new_transcript": "...",
  "full_context": "...",
  "template_id": "outpatient-default-v1",
  "expected_patch": {"replace": {}, "append": {}, "suggestions": {}}
}
```

训练框架负责导入、脱敏前置检查、结构校验、数据集切分、QLoRA、字段级评测和 Adapter 打包；数据授权、院内脱敏和部署实施属于医院侧实施流程。
