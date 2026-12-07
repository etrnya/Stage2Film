# 📖 Stage2Film 領域術語字典 (GLOSSARY)

> **版本**：`v1.0.0`（`M0-A Architecture Freeze`，收斂自 `v1.0.6-draft` 六輪覆審基線）  
> **狀態**：`FROZEN (M0-A)`（Tag `m0-a-architecture-freeze-v1.0.0`；凍結後異動須走 RFC/ADR 並發布新 Tag）  
> **作者**：`etrnya`  
> **核心程式碼授權**：`Apache-2.0`（獨立 `blender_builder/` `GPL-3.0` 邊界與三層第三方盤點見 [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)）

---

## 1. 核心領域契約與資料模型 (Domain Contracts)

| 中文術語 | 英文標準術語 | 程式碼識別碼 / 變數名 | 定義與邊界說明 |
| :--- | :--- | :--- | :--- |
| **分鏡規格書** | Shot Specification | `ShotSpec` (`shot_spec.yaml` / `.json`) | 宣告式 3D 場景、渲染與 AI 生成設定之 SSOT（`SceneSpec` + `RenderSpec` + `GenerationSpec`），入口須先通過 Unicode NFC 檢查（拒絕非 NFC）再行驗證。 |
| **場景規格** | Scene Specification | `SceneSpec` (`scene`) | 定義 3D 物件、固定座標系（`Z_UP` / `METERS`）、攝影機（`location + look_at`）與 360° 環繞幾何（`BOTTOM_CENTER` 定義為套用所有允許 GLB Transform 後之有效可渲染幾何 World-space AABB 底面中心，排除隱藏/輔助/空物件；`0°` 於 `-Y` 朝 `+Y`、`+Z` 俯視逆時針、`XY` 水平面）。 |
| **渲染規格** | Render Specification | `RenderSpec` (`render`) | 定義 `resolution_profile`、寬高、整數 `fps`、影格公式（`frame_start = 1`, `frame_end`, `frame_count = frame_end - frame_start + 1`, 產品時間契約 `duration_seconds = frame_count / fps`，與容器 PTS/DTS 呈現時長區分）及 `required_passes` / `optional_passes`。 |
| **採樣參數契約** | Sampling Parameters | `SamplingParams` (`sampling_params`) | 結構化推論參數（`steps`, `sampler_name`, `scheduler`, `cfg`, `denoise`）；不支援參數嚴禁靜默忽略，`FilmManifest` 記錄實際送入值。 |
| **3D 資產參照** | 3D Asset Reference | `AssetRef` (`asset_ref`) | **MVP 僅支援 `PRIMITIVE` 與自包含 `LOCAL_GLB`**（`self_contained_only: true`，嚴禁外部 URI；MVP 貼圖限 8-bit PNG/JPEG，拒 KTX2/WebP/16-bit/HDR；基礎像素緩衝公式 $B_{\text{texture}} = \sum_{i=1}^{n} W_i \times H_i \times C_i \times S_i$，其中 $C_i \in \{1,3,4\}$、$S_i = 1$ Byte，不含 Mipmap、重複引用與 GPU 上傳開銷）。 |
| **深度編碼契約** | Depth Encoding Contract | `DepthEncoding` (`depth_encoding`) | MVP 鎖定單一語義：`CAMERA_Z_DEPTH`（Blender Camera `-Z` 軸轉正值向前 $z = -z_{\text{cam}} > 0$）+ `CAMERA_SPACE` + `METERS` + `V_SINGLE_CHANNEL_Z`。背景保留碼 `0`，前景安全帶 `[fg_code_min, fg_code_max]`（8-bit 預設 `[16, 255]`；16-bit 僅列 `StageBundle` 保存能力，非 Wan VACE MVP 支援輸入）。 |
| **雙層深度驗收** | Two-Layer Depth Verification | `VIDEO_DECODE_VERIFIED` / `MODEL_INPUT_VERIFIED` | `VIDEO_DECODE_VERIFIED` 驗證 `uint8` 解碼誤差（`ffv1=0`、`libx264<=4`）與前景/背景分離；`MODEL_INPUT_VERIFIED` 同時驗證張量前景/背景可分離、近遠前景順序正確（防反轉）、深度單調性與可追溯證據。無實測證據時一律維持 `UNVERIFIED`。 |
| **白模舞台包 / 清單雜湊** | Stage Bundle / Hash | `StageBundle` / `StageManifestHash` | 不可變版本化目錄；`stage_manifest.json` 內之 `files` 嚴格排除自身，外部以 `StageManifestHash` 驗證。 |
| **成片輸出包 / 清單雜湊** | Film Bundle / Hash | `FilmBundle` / `FilmManifestHash` | 不可變版本化目錄；MVP 強制恰含 1 筆 `.mp4` (`video/mp4`, 無音軌) `FINAL_VIDEO`；`manifest.json` 與 `checksums.sha256` 排除自身。 |
| **遠端停機證據** | Cleanup Evidence | `CleanupEvidence` (`cleanup_evidence`) | 記錄遠端停止證據（`cleanup_verified_at`, `cleanup_evidence_source`, `cleanup_evidence_id`, `cleanup_verification_result`, `last_observed_runtime_state`）；僅 `STOPPED` 須具 `VERIFIED` 證據，`NOT_CREATED` / `PROVISION_FAILED_NO_RUNTIME` 不強求 `STOPPED` 證據。 |
| **核准授權核心** | Approval Authority | `ApprovalAuthority` (`approval_authority`) | **架構限制**：MCP 正式 API 不提供簽發操作，正常流程僅由本機互動式 `ApprovalAuthority` 入口簽發並寫入 `Hash-Chained Tamper-Evident Audit Log`（僅保證一般資料損毀與非持有金鑰者之竄改偵測）。**安全限制**：MVP 屬同一 OS 使用者信任邊界，不宣稱能抵禦同權限惡意程序繞過或重建整條鏈。 |
| **雲端核准憑證** | Cloud Approval Token | `ApprovalToken` (`approval_token`) | 一次性短效憑證，具明確 `job_hash_contract_version` (`1`) 與 `job_hash_algorithm` (`SHA-256`)；先經 NFC 拒絕檢查，再以 **RFC 8785 (JCS)** 序列化除 `hmac_sha256` 外全部欄位簽章。 |
| **黃金視覺評分基準** | Golden Visual Rubric | `VISUAL_QUALITY` (`Rubric 1–5`) | 獨立於 `TECHNICAL_VERIFIED` 之 5 項 × 1–5 分明確評分錨點規準，須連續 3 次 Run 均達單項 ≥ 3 且總分 ≥ 18/25（MVP 至少 1 位評分者，多人一致性列為後續強化）。 |
| **配置請求識別碼 / 恢復** | Provision Request ID / Recovery | `ProvisionRequestId` / `RuntimeRecovery` | 送出 `colab new -s <prov_id>` 前持久化並搭前置 Session Snapshot；建立失敗須經至少 2 次間隔 10 秒重試查詢分頁完整確認無新增 Session 方判定 `PROVISION_FAILED_NO_RUNTIME`，否則標 `UNKNOWN`。 |

---

## 2. 四軌獨立狀態機與列舉值 (Four-Track Decoupled State Machines)

> ⚠️ **四軌獨立狀態機原則（`R6-P0-01`）**：`JobStatus`、`ApprovalStatus`、`CloudRuntimeState`、`ArtifactState` 各自維持獨立的狀態資料、事件來源與轉移規則，不得以某一軌的狀態直接推定或覆寫另一軌的狀態。允許 Application Service 依明確定義的跨軌條件執行終態門禁（例如雲端 Job 只有在 `ArtifactState = VERIFIED` 且 `CloudRuntimeState = STOPPED` 並具備有效 `CleanupEvidence` 時，才能轉移至 `SUCCEEDED`）；跨軌條件只作為轉移授權條件，不構成狀態互相推導或自動同步。

- **`CapabilityStatus`（`R6-P1-02`）**：
  - `DESIGNED`：已完成設計，尚未執行必要驗證
  - `UNVERIFIED`：缺少足夠驗證證據，不能宣稱支援
  - `VERIFIED`：已依指定測試程序取得符合要求的驗證證據（**不一定代表對外承諾支援**）
  - `SUPPORTED`：對外承諾支援，且**必須以有效的 `VERIFIED` 證據為依據**；當測試環境、模型版本、Workflow 或硬體條件變更時，原有證據失效並退回 `UNVERIFIED`
  - `UNSUPPORTED`：已確認不符合要求，或明確不提供支援
- **`DecisionStatus`**：`DECIDED` | `DRAFTED` | `VALIDATED` | `FROZEN`
- **Track 1 — `JobStatus`**：`PENDING` | `STAGING` | `STAGED` | `AWAITING_APPROVAL` | `RENDERING_LOCAL` | `RENDERING_CLOUD` | `CANCELLING` | `RECOVERY_REQUIRED` | `SUCCEEDED` | `CANCELLED` | `FAILED`
- **Track 2 — `ApprovalStatus`**：`NOT_REQUIRED` | `PENDING` | `APPROVED` | `EXPIRED` | `REJECTED`
- **Track 3 — `CloudRuntimeState`**：`NOT_CREATED` | `PROVISION_FAILED_NO_RUNTIME` | `ALLOCATING` | `RUNNING` | `CLEANUP_PENDING` | `UNKNOWN` | `STOPPED` | `STOP_FAILED`
- **Track 4 — `ArtifactState`**：`NONE` | `STAGING_TMP` | `VERIFIED` | `CORRUPTED`

### 2.1 `CloudRuntimeState` 核心轉移規則
- `NOT_CREATED` ➔ `ALLOCATING`（單一併發通過、持久化 `ProvisionRequestId` + 前置 Snapshot）
- `ALLOCATING` ➔ `PROVISION_FAILED_NO_RUNTIME`（須同時滿足「≥2 次間隔 10 秒完整分頁查詢無新增 Session」之必要條件 **且** 具 Provider 終態拒絕契約、終止證據或超過實測最大建立延遲窗口等充分條件，並持久化完整判定軌跡；屬 Runtime 軌，不自動代表 Job `FAILED`）| `RUNNING`（取得 `runtime_id` 且遠端能力通過）| `CLEANUP_PENDING`（**已取得 `runtime_id`**，但能力不符或取消）| `UNKNOWN`（未達充分條件或結果不明，禁止推定為無 Runtime）
- `RUNNING` ➔ `CLEANUP_PENDING`（完成/錯誤/逾時/取消）| `UNKNOWN`（失聯）
- `CLEANUP_PENDING` ➔ `STOPPED`（遠端查詢證實並寫入 `CleanupEvidence = VERIFIED`）| `STOP_FAILED`（3 次重試失敗，停駐告警）
- `UNKNOWN` ➔ `CLEANUP_PENDING` | `STOPPED`（`s2f runtime recover` 查明後轉移）

### 2.2 雲端 `JobStatus` 終態門禁
- `SUCCEEDED`：`ArtifactState = VERIFIED` 且 `CloudRuntimeState = STOPPED`（`CleanupEvidence = VERIFIED`）。
- `CANCELLED` / `FAILED`（雲端）：`CloudRuntimeState` 必為 `NOT_CREATED`、`PROVISION_FAILED_NO_RUNTIME` 或 `STOPPED`（`VERIFIED`）；否則停駐 `CANCELLING` 或 `RECOVERY_REQUIRED`。

---

## 3. 標準錯誤碼 (`ErrorCode`)

`BLENDER_NOT_FOUND` | `SHOT_SPEC_INVALID` | `UNICODE_NON_NFC_REJECTED` | `ASSET_PATH_FORBIDDEN` | `ASSET_EXTERNAL_URI_FORBIDDEN` | `ASSET_HASH_MISMATCH` | `ASSET_RESOURCE_LIMIT_EXCEEDED` | `DEPTH_EMPTY_FOREGROUND` | `DEPTH_DEGENERATE_RANGE` | `STAGE_BUNDLE_CORRUPTED` | `FILM_BUNDLE_INCOMPLETE` | `RUNTIME_CAPABILITY_MISMATCH` | `LOCAL_VRAM_INSUFFICIENT` | `APPROVAL_TOKEN_REQUIRED` | `APPROVAL_TOKEN_INVALID` | `APPROVAL_TOKEN_EXPIRED` | `APPROVAL_AUDIT_CHAIN_CORRUPTED` | `CLOUD_CONCURRENCY_LIMIT_REACHED` | `COLAB_AUTH_EXPIRED` | `COLAB_PROVISION_FAILED` | `COLAB_RUNTIME_TIMEOUT` | `WORKFLOW_PROFILE_UNVERIFIED` | `UNTRUSTED_CUSTOM_NODE` | `COMFY_WORKFLOW_FAILED`
