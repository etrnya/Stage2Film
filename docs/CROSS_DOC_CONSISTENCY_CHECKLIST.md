# ✅ Stage2Film 跨文件一致性檢查清單 (CROSS_DOC_CONSISTENCY_CHECKLIST)

> **版本**：`v1.1.0`（`M0-B Capability Freeze`，承接 `M0-A Architecture Freeze` `v1.0.0` 與 `M0-P0` 實機驗證）  
> **檢查範圍**：**6 個文件類別（共 12 份實體文件：7 份 Markdown + 5 份 JSON Schema）**：
> 1. `PRD.md`
> 2. `GLOSSARY.md`
> 3. `schemas/*.schema.json`（5 份：`shot_spec`、`stage_manifest`、`film_manifest`、`job`、`approval`）
> 4. `docs/MODEL_COMPATIBILITY.md` & `docs/M0-P0_SPIKE_REPORT.md`
> 5. `THIRD_PARTY_NOTICES.md`
> 6. `.agents/AGENTS.md`
>
> ⚠️ **驗證層級誠實聲明（Rule 7）**：本階段已完成 `M0-B Capability Freeze`（Tag `m0-b-capability-freeze-v1.0.0`），仍嚴格維持零產品程式碼。因此 `IMPLEMENTATION_TEST` 全部維持 `NOT_STARTED`；`RUNTIME_TEST` 僅對已取得真實 `M0-P0` 實機證據之項目標示 `PASS (M0-P0 Spike)`，未實測項維持 `NOT_STARTED`。

---

| 編號 | 核對項目 | 跨文件類別 | `DOCUMENT_REVIEW` | `SCHEMA_VALIDATION` | `IMPLEMENTATION_TEST` | `RUNTIME_TEST` | 備註 |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **C-01** | 契約文件與 `M0-B` 能力矩陣對齊，零產品碼污染倉庫，`M0-A` Schema 無異動 | 全 6 類別 | `PASS` | `PASS (Draft 2020-12)` | `NOT_STARTED` | `PASS (M0-P0 Spike)` | 僅 `local_blender_stage_v1` 與 `wan_vace_1_3b_causvid_colab_t4_v1` 升格 `VERIFIED` |
| **C-02** | NFC 拒絕檢查（`REJECT_NON_NFC_BEFORE_JCS`）與 RFC 8785 JCS 嚴格分離 | `PRD` ↔ `GLOSSARY` ↔ `approval.schema.json` | `PASS` | `PASS (Draft 2020-12)` | `NOT_STARTED` | `N/A` | 不將 NFC 歸於 RFC 8785 |
| **C-03** | Depth 雙層驗收規格（`uint8` `libx264<=4`、`MODEL_INPUT_VERIFIED` 4 條件防深度反轉）與 16-bit 僅列保存能力 | `PRD` ↔ `GLOSSARY` ↔ `MODEL_COMPATIBILITY` ↔ `stage_manifest.schema.json` | `PASS` | `PASS (Draft 2020-12)` | `NOT_STARTED` | `PASS (M0-P0 Spike)` | `libx264 -crf 0` 誤差 `0`；`MODEL_INPUT_VERIFIED` 4/4 PASS (`sep_gap=0.12549`, `r=1.0`)；16-bit 維持僅保存 |
| **C-04** | `job_hash_contract_version: 1`、`SHA-256` 與 4 鍵 `(role, model_id, revision, sha256)` 排序去重 | `PRD` ↔ `approval.schema.json` | `PASS` | `PASS (Draft 2020-12)` | `NOT_STARTED` | `N/A` | 完整 4 鍵排序消除歧義 |
| **C-05** | `ApprovalAuthority` 兩層契約（架構限制 vs 同 OS 使用者安全邊界）＋ Hash Chain 同權限威脅模型 | `PRD` ↔ `GLOSSARY` | `PASS` | `N/A` | `NOT_STARTED` | `N/A` | 僅保一般損毀與非持鑰者竄改偵測 |
| **C-06** | 四軌獨立狀態機原則（狀態獨立不互相推導 ＋ 允許跨軌終態門禁）與 `CapabilityStatus` 5 態定義 | `GLOSSARY` ↔ `PRD` ↔ `job.schema.json` ↔ `MODEL_COMPATIBILITY` | `PASS` | `PASS (Draft 2020-12)` | `NOT_STARTED` | `N/A` | 消除完全獨立與終態門禁之措辭矛盾 |
| **C-07** | Blender Z Pass 引擎指定 ＋ 光軸 1m/2m/5m ＋ 離軸實測門禁與語義分支處置 | `PRD` ↔ `stage_manifest.schema.json` ↔ `MODEL_COMPATIBILITY` | `PASS` | `PASS (Draft 2020-12)` | `NOT_STARTED` | `PASS (M0-P0 Spike)` | Blender `4.5.10 LTS` + `CYCLES` 離軸實測誤差 `0.0`，定案 `CAMERA_Z_DEPTH` 免走 RFC |
| **C-08** | GLB 8-bit PNG/JPEG 貼圖限制與 $B_{\text{texture}}=\sum W_i H_i C_i S_i$ ＋ Windows Job Object / Linux cgroup v2 `memory.max` | `PRD` ↔ `GLOSSARY` | `PASS` | `N/A` | `NOT_STARTED` | `NOT_STARTED` | 待 M1 實作與實測；拒 KTX2/WebP/16-bit/HDR |
| **C-09** | `PROVISION_FAILED_NO_RUNTIME` 必要 vs 充分條件 ＋ 完整判定軌跡（不足維持 `UNKNOWN`） | `PRD` ↔ `GLOSSARY` ↔ `film_manifest.schema.json` | `PASS` | `PASS (Draft 2020-12)` | `NOT_STARTED` | `NOT_STARTED` | 待 M2 實作與實測；屬 Runtime 軌，不自動代表 Job `FAILED` |
| **C-10** | GLB `BOTTOM_CENTER` World-space AABB 定義、`FINAL_VIDEO` 單一 CFR `.mp4`（禁 VFR/雜軌）與 Golden 5×5 Rubric | `PRD` ↔ `GLOSSARY` ↔ `MODEL_COMPATIBILITY` ↔ `shot_spec` & `film_manifest` Schema | `PASS` | `PASS (Draft 2020-12)` | `NOT_STARTED` | `PASS (M0-P0 Spike)` | 3/3 Run 通過 `ffprobe` CFR 單軌驗證與 5×5 Rubric (`23/24/23`, `etrnya`)；GLB AABB 待 M1 |
| **C-11** | MCP `2026-07-28` 依傳輸規範實作 ＋ `JobLifecycle` 唯一業務狀態來源 | `PRD` | `PASS` | `N/A` | `NOT_STARTED` | `NOT_STARTED` | M5 範圍；Tasks Extension 僅作協定層呈現 |
