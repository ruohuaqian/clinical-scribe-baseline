# Clinical Scribe Baseline

一个完全本地运行的医患语音转病例草稿基线项目。

它的目标是成为医生的病历记录替身：接收单路诊室录音或音频片段，基于完整问诊上下文生成可编辑的门诊病例草稿。它不自动保存、提交或签名病历；医生始终在既有 EMR 或文档流程中完成最终修改和确认。

Baseline 的首期假设是：部署一台本地或医院内网服务器，使用 MOSS-Transcribe-Diarize 作为唯一首选语音基础模型。平板、低内存设备与 Android 系统听写属于后续设备适配工作，不影响基线核心能力。

## 当前状态

项目处于设计与脚手架阶段，尚未实现可运行的语音或推理服务。本仓库先固定开源基线的边界、数据合同和扩展机制，后续开发不依赖某一家医院、EMR 或 LoRA 适配器。

## 基线能力

- 本地音频流与音频片段的统一输入；
- MOSS-Transcribe-Diarize 作为转写、时间戳和匿名说话人线索的首选基础模型；
- Qwen3 4B Instruct（低配可选 Qwen3 1.7B）生成病例草稿；
- 无状态快捷键触发的分段推理；
- `DraftPatch` 增量合并，保留完整草稿版本历史；
- 默认门诊模板：主诉、现病史、既往史、用药史、过敏史、个人史、家族史、体格检查、辅助检查、初步诊断、处理意见；
- 药物最多 3 个候选、常见单位补全、可配置参考范围与异常提示；
- 无 EMR 时导出 TXT、DOCX、PDF、JSON；
- 有 EMR 时只通过 Adapter 注入可编辑文本与候选项，禁止保存、签名、提交和直接写库。

## 模型组合

| 职责 | 默认 | 低配选项 |
| --- | --- | --- |
| 语音转写 | MOSS-Transcribe-Diarize 0.9B | 量化 MOSS Runtime（后续验证） |
| 临床上下文归并 | Qwen3 4B Instruct，Q4 量化 | Qwen3 1.7B Instruct，Q4 量化 |
| 定制能力 | 可选 QLoRA Adapter | 无 Adapter 时以基线提示词运行 |

模型权重、患者数据和医院资料均不纳入本仓库。

## 架构

```text
音频输入 → 本地转写 → 转写上下文
                       ↓
快捷键触发 → 临床推理 → DraftPatch → 草稿合并 → 病例模板
                                                    ├─ EMR Adapter：文本/候选
                                                    └─ 导出：TXT/DOCX/PDF/JSON

训练工具链：数据合同 → 校验 → QLoRA → 评测 → Adapter 包
```

详细设计见 [架构设计](docs/design/baseline-architecture.md)、[部署模式](docs/design/deployment.md)。扩展契约见 [extension-contracts.md](docs/design/extension-contracts.md)。

## 部署模式

Baseline 同时支持单机与院内部署：

- **单机模式**：MOSS、Qwen 和服务运行在一台本地工作站；适合离线试用、小诊所与开源开发。
- **院内服务模式（默认）**：医生电脑或平板仅运行终端客户端；MOSS、Qwen、草稿会话、LoRA 和审计运行在医院内网的边缘服务器或中心服务器。
- **设备实验模式（后续）**：Android 本地推理、系统听写和低内存平板 Profile 只作为 Provider 兼容性实验，不是 Baseline 交付范围。

所有模型能力通过 Provider 插件注册，不把某个模型永久写死在客户端；但 Baseline 的默认 Provider 是 MOSS。首期部署配置见 [configs/profiles/hospital-network.yaml](configs/profiles/hospital-network.yaml)。平板本地测试只推荐两档 MOSS Profile：8GB 使用 MOSS Q4，12GB 使用 MOSS Q5（失败时显式回退 Q4）。

医院生产环境默认采用院内服务模式：音频与病历草稿只在医院内网传输，EMR 仍由其服务端负责保存、签名、版本和审计。详见 [部署模式](docs/design/deployment.md)。

## 安全边界

- 完全本地优先，不上传患者音频、转写或病历内容；
- 产物永远是草稿，不提供自动诊断、自动医嘱、自动签名或自动归档；
- 录音和逐字转写默认短期加密保存，保留期可配置；
- 未提及字段输出 `（未提及）`；
- AI 可结合上下文按医生书写习惯归纳，但不显示机器推理过程。

## 许可证

本仓库采用 [MIT License](LICENSE)。使用第三方模型、词典、药典或院内数据时，请分别遵守其许可证、数据协议与适用法规。
