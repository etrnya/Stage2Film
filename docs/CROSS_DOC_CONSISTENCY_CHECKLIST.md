# ✅ Stage2Film 跨文件一致性檢查清單 (CROSS_DOC_CONSISTENCY_CHECKLIST)

> **版本**：`v1.0.0`（`M0-A Architecture Freeze`，收斂自 `v1.0.6-draft` 六輪覆審基線）  
> **檢查範圍**：**6 個文件類別（共 11 份實體文件：6 份 Markdown + 5 份 JSON Schema）**：
> 1. `PRD.md`
> 2. `GLOSSARY.md`
> 3. `schemas/*.schema.json`（5 份：`shot_spec`、`stage_manifest`、`film_manifest`、`job`、`approval`）
> 4. `docs/MODEL_COMPATIBILITY.md`
> 5. `THIRD_PARTY_NOTICES.md`
> 6. `.agents/AGENTS.md`
>
> ⚠️ **驗證層級誠實聲明**：本階段已完成 `M0-A Architecture Freeze`（Tag `m0-a-architecture-freeze-v1.0.0`），仍嚴格維持零產品程式碼與零 GPU 實測。因此下列 `DOCUMENT_REVIEW = PASS` 與 `SCHEMA_VALIDATION = PASS (Draft 2020-12)` **僅代表文件契約與 JSON Schema 結構合法性已通過檢查**，**不代表** 程式實作或 GPU 實機已通過驗證。

---

| 編號 | 核對項目 | 跨文件類別 | `DOCUMENT_REVIEW` | `SCHEMA_VALIDATION` | `IMPLEMENTATION_TEST` | `RUNTIME_TEST` | 備註 |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **C-01** | 6 個文件類別（11 份實體檔）版本統一 `v1.0.0` (`M0-A Architecture Freeze`)，零產品碼/零實測 | 全 6 類別 | `PASS` | `PASS (Draft 2020-12)` | `NOT_STARTED` | `NOT_STARTED` | 未進入 M1、未升格未測模型 |
| **C-02** | NFC 拒絕檢查（`REJECT_NON_NFC_BEFORE_JCS`）與 RFC 8785 JCS 嚴格分離 | `PRD` ↔ `GLOSSARY` ↔ `approval.schema.json` | `PASS` | `PASS (Draft 2020-12)` | `NOT_STARTED` | `N/A` | 不將 NFC 歸於 RFC 8785 |
| **C-03** | Depth 雙層驗收規格（`uint8` `libx264<=4`、`MODEL_INPUT_VERIFIED` 4 條件防深度反轉）與 16-bit 僅列保存能力 | `PRD` ↔ `GLOSSARY` ↔ `MODEL_COMPATIBILITY` ↔ `stage_manifest.schema.json` | `PASS` | `PASS (Draft 2020-12)` | `NOT_STARTED` | `NOT_STARTED` | 規格已定義；實測前一律維持 `UNVERIFIED` |
| **C-04** | `job_hash_contract_version: 1`、`SHA-256` 與 4 鍵 `(role, model_id, revision, sha256)` 排序去重 | `PRD` ↔ `approval.schema.json` | `PASS` | `PASS (Draft 2020-12)` | `NOT_STARTED` | `N/A` | 完整 4 鍵排序消除歧義 |
| **C-05** | `ApprovalAuthority` 兩層契約（架構限制 vs 同 OS 使用者安全邊界）＋ Hash Chain 同權限威脅模型 | `PRD` ↔ `GLOSSARY` | `PASS` | `N/A` | `NOT_STARTED` | `N/A` | 僅保一般損毀與非持鑰者竄改偵測 |
| **C-06** | 四軌獨立狀態機原則（狀態獨立不互相推導 ＋ 允許跨軌終態門禁）與 `CapabilityStatus` 5 態定義 | `GLOSSARY` ↔ `PRD` ↔ `job.schema.json` ↔ `MODEL_COMPATIBILITY` | `PASS` | `PASS (Draft 2020-12)` | `NOT_STARTED` | `N/A` | 消除完全獨立與終態門禁之措辭矛盾 |
| **C-07** | Blender Z Pass 引擎指定 ＋ 光軸 1m/2m/5m ＋ 離軸實測門禁與語義分支處置 | `PRD` ↔ `stage_manifest.schema.json` ↔ `MODEL_COMPATIBILITY` | `PASS` | `PASS (Draft 2020-12)` | `NOT_STARTED` | `NOT_STARTED` | 已定義實測規格，尚未執行 Blender 實測 |
| **C-08** | GLB 8-bit PNG/JPEG 貼圖限制與 $B_{\text{texture}}=\sum W_i H_i C_i S_i$ ＋ Windows Job Object / Linux cgroup v2 `memory.max` | `PRD` ↔ `GLOSSARY` | `PASS` | `N/A` | `NOT_STARTED` | `NOT_STARTED` | 拒 KTX2/WebP/16-bit/HDR；`RLIMIT_AS` 僅輔助 |
| **C-09** | `PROVISION_FAILED_NO_RUNTIME` 必要 vs 充分條件 ＋ 完整判定軌跡（不足維持 `UNKNOWN`） | `PRD` ↔ `GLOSSARY` ↔ `film_manifest.schema.json` | `PASS` | `PASS (Draft 2020-12)` | `NOT_STARTED` | `NOT_STARTED` | 屬 Runtime 軌，不自動代表 Job `FAILED` |
| **C-10** | GLB `BOTTOM_CENTER` World-space AABB 定義、`FINAL_VIDEO` 單一 CFR `.mp4`（禁 VFR/雜軌）與 Golden 5×5 Rubric | `PRD` ↔ `GLOSSARY` ↔ `MODEL_COMPATIBILITY` ↔ `shot_spec` & `film_manifest` Schema | `PASS` | `PASS (Draft 2020-12)` | `NOT_STARTED` | `NOT_STARTED` | 單人評分為 MVP 下限 |
| **C-11** | MCP `2026-07-28` 依傳輸規範實作 ＋ `JobLifecycle` 唯一業務狀態來源 | `PRD` | `PASS` | `N/A` | `NOT_STARTED` | `NOT_STARTED` | Tasks Extension 僅作協定層呈現 |
