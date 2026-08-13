# 鎵╁睍濂戠害

## ClinicalInference

绋冲畾鐨勬牳蹇冩帹鐞嗘帴鍙ｃ€傝緭鍏ヤ负绱杞啓銆佹柊澧炶浆鍐欍€佸綋鍓?`ClinicalDraft`銆佹ā鏉夸笌涓村簥閰嶇疆锛涜緭鍑轰负 `DraftPatch`銆佽嵂鐗╁€欓€夊拰鍐呴儴鎺ㄧ悊鍏冩暟鎹€?
```text
infer(context, draft, clinical_config) -> DraftPatch
```

杩愯鏃跺彲浣跨敤鏃?LoRA 鍩哄骇锛屾垨鍦ㄤ笉鏀瑰彉鎺ュ彛鐨勬儏鍐典笅鍔犺浇鍏煎鐨?LoRA Adapter銆?
## AdapterPackage

鍙儴缃?LoRA 鍖呮渶灏忓唴瀹癸細

```text
adapter_model.safetensors
adapter_config.json
manifest.json
compatible_base_models.json
template_profile.json
evaluation_report.json
license_and_data_provenance.md
```

`manifest.json` 蹇呴』澹版槑鍩虹妯″瀷銆侀噺鍖栧吋瀹规€с€佹ā鏉跨増鏈€侀€傜敤绉戝銆佽缁冩暟鎹潵婧愯鏄庡拰璇勬祴鐗堟湰銆侫dapter 鍙惎鐢ㄣ€佺鐢ㄣ€佸垏鎹㈠拰鍥為€€锛屼笉鑳戒慨鏀?Baseline 鏍稿績浠ｇ爜銆?
## EmrAdapter

EMR Adapter 鐨勮鍙兘鍔涗弗鏍奸檺瀹氫负锛?
```text
get_edit_context() -> template_id, field_id, optional patient context
insert_text(field_id, primary_text)
get_alternatives(field_id) -> candidate texts
```

绂佹鎺ュ彛锛氫繚瀛樸€佹彁浜ゃ€佺鍚嶃€佸綊妗ｃ€佸鏂广€佽瘖鏂啓鍏ャ€佹暟鎹簱鐩磋繛銆佸畬鏁寸梾鍘嗚鍙栦笌鍘嗗彶鐥呭巻妫€绱€?
## TrainingDataContract

璁粌鏍锋湰鍥寸粫澧為噺鏇存柊锛岃€屼笉鏄粎鏈夆€滄暣娈靛璇濆埌鏈€缁堢梾鍘嗏€濄€?
```json
{
  "current_draft": {},
  "new_transcript": "...",
  "full_context": "...",
  "template_id": "outpatient-default-v1",
  "expected_patch": {"replace": {}, "append": {}, "suggestions": {}}
}
```

璁粌妗嗘灦璐熻矗瀵煎叆銆佽劚鏁忓墠缃鏌ャ€佺粨鏋勬牎楠屻€佹暟鎹泦鍒囧垎銆丵LoRA銆佸瓧娈电骇璇勬祴鍜?Adapter 鎵撳寘锛涙暟鎹巿鏉冦€侀櫌鍐呰劚鏁忓拰閮ㄧ讲瀹炴柦灞炰簬鍖婚櫌渚у疄鏂芥祦绋嬨€?