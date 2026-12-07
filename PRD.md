# 🎬 Stage2Film 產品需求規格書 (PRD)

> **版本**：`v1.0.0`（`M0-A Architecture Freeze`，收斂自 `v1.0.6-draft` 六輪覆審基線）  
> **狀態**：`FROZEN (M0-A)`（Tag `m0-a-architecture-freeze-v1.0.0`；嚴格維持零產品程式碼與零 GPU 實測，待 `M0-P0 Technical Feasibility Spike` 實機驗證後進入 `M0-B Capability Freeze`；凍結後修改契約必走 RFC/ADR 並發布新 Tag）  
> **專案路徑**：`C:\Users\etrny\.gemini\antigravity\scratch\Stage2Film`  
> **GitHub 倉庫**：`https://github.com/etrnya/Stage2Film`  
> **作者**：`etrnya`  
> **核心程式碼授權**：**`Apache-2.0`**（D01 `DECIDED`；獨立 `blender_builder/` `GPL-3.0` 邊界與三層授權盤點見 [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)）  
> **術語對齊**：本文件對齊 [GLOSSARY.md](./GLOSSARY.md) (`v1.0.0`)、5 份 `schemas/*.schema.json` 與 [docs/MODEL_COMPATIBILITY.md](./docs/MODEL_COMPATIBILITY.md)。

---

## 1. 產品願景、時間契約、360° 運鏡與品質基線

### 1.1 一句話定位與承諾分層
**Stage2Film 是一套開源、無頭（Headless）、宣告式驅動的「3D 白模 ➔ AI 條件控制影片」混合算力管線**：本機無頭 Blender 產出確定性、可重現的 3D 白模與深度控制資料（`StageBundle`），人工確認構圖與運鏡後，交由經驗證的本機或雲端 AI 影片後端（首發 `Wan VACE`）生成可追溯成片（`FilmBundle`）。
- **確定性控制**：Blender 白模幾何、座標、運鏡軌跡與原始 Depth EXR。
- **模型條件約束**：AI 成片的構圖佈局與運鏡趨勢（不保證逐像素一致，須以可重現 Golden Benchmark 驗收）。

### 1.2 影格、容器時長、360° 幾何與 Golden Benchmark（`R6-P1-01`）
- **產品時間契約 vs. 容器呈現時長**：`frame_start = 1`、`frame_end = frame_start + frame_count - 1`、`frame_count = frame_end - frame_start + 1`、`duration_seconds = frame_count / fps`（整數 `fps` $\in \{16, 24, 25, 30\}$，`frame_count` $\in [16, 240]$）；MP4 容器由 `ffprobe` 驗證實際解碼影格數精確等於 `frame_count` 且為固定影格率（CFR）。
- **固定解析度 Profile**：`480P_16_9` (`832×480`)、`SQUARE_640` (`640×640`)、`720P_16_9` (`1280×720`)、`1080P_16_9` (`1920×1080`)。
- **360° 環繞運鏡與 `BOTTOM_CENTER` 精確定義（`R6-P1-01`）**：
  - **`BOTTOM_CENTER` 統一定義**（適用 `PRIMITIVE` 與 `LOCAL_GLB`）：套用所有允許之 GLB Node Transform（含非單位縮放、旋轉、位移）後，整個有效可渲染場景幾何之 **World-space Axis-Aligned Bounding Box (AABB) 底面中心**；明確**排除隱藏物件、不可渲染輔助物件與空物件（Empty）**。
  - 攝影機 `look_at` 固定指向 `BOTTOM_CENTER` 加上 `target_z_offset_m`（合法範圍 `[-100.0, +100.0]` m，正值向上、負值向下）；水平面為 `XY` 平面，維持固定水平半徑與高度；初始方位角 `0°` 位於 `-Y` 軸朝向 `+Y`、由 `+Z` 俯視逆時針旋轉（`CCW_FROM_PLUS_Z`）。
  - **`ORBIT_OPEN_360`（MVP 預設）**：`frame_start = 1` 於 $0^\circ$，`frame_end = N` 於 $360^\circ \times (N-1)/N$；**`ORBIT_CLOSED_REPEAT`**：`frame_end = N` 於精確 $360^\circ$。
- **Golden Benchmark 雙軌獨立驗收**：`TECHNICAL_VERIFIED` 與 `VISUAL_QUALITY` 獨立判定、互不替代；任何技術失敗重置連續 3 次計數。`VISUAL_QUALITY` 依 [docs/MODEL_COMPATIBILITY.md](./docs/MODEL_COMPATIBILITY.md) §3.2 之 5×5 評分錨點規準，須連續 3 次 Run 皆達「單項 ≥ 3 且總分 ≥ 18/25」（MVP 至少 1 位評分者，多人一致性列為後續強化）。

---

## 2. MVP 範圍收斂與統一 Application Core

- **MVP 首發閉環**：產品展示與靜態場景單鏡頭運鏡（`PRIMITIVE` 或自包含 `LOCAL_GLB` ➔ `StageBundle` ➔ 人工確認 ➔ 人類核准 `ApprovalToken` ➔ `Wan VACE` ➔ `FilmBundle` + 遠端 `STOPPED` 證據）。多角色動畫、建築巡檢、`Hunyuan3D`、`.obj`/`.fbx` 列為 P2。
- **唯一 Application Core**：`CLI`、`MCP`、`Director`、`Web UI` 全數呼叫同一 Application Service，開發順序：`Application API + CLI (M1)` ➔ `雲端閉環 (M2)` ➔ `本機草稿與 Director (M3)` ➔ `Web UI (M4)` ➔ `MCP Server (M5)`。
- **入口 Unicode NFC 檢查**：所有使用者輸入於 Schema 驗證前先執行嚴格 NFC 驗證（拒絕非 NFC 並回 `UNICODE_NON_NFC_REJECTED`，不改寫使用者輸入）。

---

## 3. Depth 數學語義驗證與端到端零碰撞契約 (`R6-P0-01`, `R6-P0-03`, `R6-P1-07`)

### 3.1 Blender Z Pass 數學語義與光軸＋離軸實測門禁（`R6-P0-01`）
- **指定引擎與輸出方式**：MVP 指定使用 Blender 4.2/4.5 LTS（於 M0-P0 鎖定單一版號與單一 Render Engine：`BLENDER_EEVEE_NEXT` 或 `CYCLES`），啟用 View Layer `use_pass_z = True`，透過 Compositor File Output 輸出單通道 Float32 `OPEN_EXR`。
- **不憑名稱推定語義**：Blender 官方手冊描述 Z Pass 為「到可見表面的距離」，於畫面邊緣可能與 Camera Space 軸向投影深度不同。Stage2Film 暫以 `CAMERA_Z_DEPTH`（$z = -z_{\text{cam}} > 0$，`CAMERA_SPACE`，`METERS`）為設計目標，但**強制於 M0-P0 以 MVP 實際透視相機渲染實測組驗證**：
  - 測試場景包含：**光軸上 1 m / 2 m / 5 m 三物件 ＋ 至少 1 組大視場離軸已知座標測試點**，並記錄實測 EXR 原始值、軸向 Z 預期值、歐氏距離預期值與誤差。
  - **實測分支處置**：若實測證實 Z Pass 為軸向 Z 深度，則維持 `CAMERA_Z_DEPTH`；若實測為歐氏視線距離，則於 `M0-B` 走正式 RFC/ADR 二選一（依相機內參轉為軸向 Z，或將深度語義正式更名為 `EUCLIDEAN_RAY_DISTANCE`），絕不名實不符。

### 3.2 零碰撞公式、具體誤差上限與雙層獨立驗收（`R6-P0-03`, `R6-P1-07`）
1. **背景保留碼與前景安全帶**：分離前景遮罩（`foreground_mask_applied = true`）；前景無效值（`NaN`/`Inf`/`<= 0`）、空前景（`DEPTH_EMPTY_FOREGROUND`）、零深度範圍（$d_{\max} - d_{\min} < 10^{-8}$，`DEPTH_DEGENERATE_RANGE`）三者各自獨立 `FAIL_CLOSED`。背景固定保留碼 `background_code = 0`，有效前景映射至安全帶 $[C_{\min}, C_{\max}]$（8-bit 預設 `[16, 255]`）：
   $$d = \frac{1}{z},\quad t = \operatorname{clip}\!\left(\frac{d - d_{\min}}{d_{\max} - d_{\min}},\, 0,\, 1\right),\quad C_{\text{fg}} = \operatorname{round}\!\bigl(C_{\min} + t \cdot (C_{\max} - C_{\min})\bigr),\quad C_{\text{bg}} = 0$$
2. **16-bit 誠實定位**：16-bit (`gray16le` + `ffv1`) 僅列 `StageBundle` 可保存能力，不列為 Wan VACE MVP 已支援輸入。
3. **具體解碼誤差上限（鎖死於 PRD 與 Schema）**：
   - 比較口徑：`max_decode_abs_error` 為 **8-bit 整數灰階碼值（`uint8`）** 誤差，比較前轉為同一 `uint8` 範圍、不允許未定義浮點容差；**`C_expected` 嚴格為編碼前之預期整數碼值**（禁止由解碼影像反推）。
   - 具體上限：在 `C_min = 16` 下，**`ffv1` 強制 `max_decode_abs_error = 0`**；**`libx264` 強制 `max_decode_abs_error <= 4`**（嚴格小於防重疊極限 `8`，確保背景 `< 8` 與前景 `>= 12` 保留 4 階安全間距，禁止實作者自訂寬鬆值）。
4. **雙層獨立驗收**：
   - **`VIDEO_DECODE_VERIFIED`**：以背景/最近前景/最遠前景/無效深度/單一平面 5 類測試影格驗證：前景最大絕對誤差 $\le \text{max\_decode\_abs\_error}$、背景解碼值嚴格 $< 8$、前景解碼值嚴格 $\ge 16 - \text{max\_decode\_abs\_error}$。
   - **`MODEL_INPUT_VERIFIED`**（必須同時通過 4 項硬性條件）：① 前處理後張量之背景/前景可分離（明訂張量判定門檻）；② **最近與最遠前景相對順序正確（防深度反轉）**；③ 深度單調性符合預期；④ 固定模型版本、`WorkflowArtifact`、輸入解析度、縮放方法、張量正規化方式與取樣位置，並留存測試影像、解碼影像與實際模型輸入張量之可追溯證據。

---

## 4. 資料契約封閉、GLB 貼圖與影片容器嚴格限制 (`R6-P1-05`, `R6-P1-06`)

1. **`FilmBundle` `FINAL_VIDEO` 嚴格容器與軌道契約（`R6-P1-06`）**：
   - MVP 強制恰含 1 筆 `.mp4`（`video/mp4`），僅允許**單一視訊軌**（**嚴禁音軌、字幕軌、Data Track、Attachment Track**）。
   - 視訊編碼限定 **`H.264 (High/Main Profile)`** 或 **`HEVC (Main Profile)`**，像素格式限定 **`yuv420p` (`BT.709`)**。
   - **嚴禁可變影格率（VFR）**：必須為固定影格率（CFR），由 `ffprobe` 逐幀檢查時間間隔與實際解碼影格數精確等於 `frame_count`（不可僅看 `avg_frame_rate`），並搭配檔案魔數交叉驗證 MIME。
   - `sampling_params` 結構化必填 `steps`、`sampler_name`、`scheduler`、`cfg`、`denoise`，不支援參數立即 `SHOT_SPEC_INVALID` 拒絕。
2. **MVP GLB 貼圖格式限定與平台資源限制（`R6-P1-05`）**：
   - 僅接受自包含 GLB（`self_contained_only: true`），**MVP 貼圖格式嚴格限定 8-bit PNG 與 JPEG**（**MVP 拒絕 KTX2 / Basis Universal、WebP、16-bit 與 HDR 貼圖**）。
   - 貼圖基礎緩衝總量上限 `≤ 256 MiB`：公式 $B_{\text{texture}} = \sum_{i=1}^{n} W_i \times H_i \times C_i \times S_i$，其中 $C_i$ 為解碼後像素通道數（灰階=1、RGB=3、RGBA=4），$S_i = 1$ Byte/channel（8-bit），僅計去重後獨立貼圖（不含 Mipmap、重複材質引用與 GPU 上傳開銷）。
   - 其餘硬上限：單檔 ≤ `100 MiB`、頂點 ≤ `500,000`、面數 ≤ `500,000`、材質 ≤ `32`、單張貼圖 ≤ `4096×4096`、節點深度 ≤ `32`、Mesh ≤ `64`、物件 ≤ `32`、單鏡頭逾時 ≤ `300s`（Process Tree 終止）。
   - OS 記憶體限制：Windows 以 **Job Object** 限制 8 GiB；Linux 首選 **cgroup v2 `memory.max`**（8 GiB），`RLIMIT_AS` 僅為單程序虛擬位址空間輔助限制（未啟用 cgroup v2 時誠實標示不具實體 RAM 硬上限）。
3. **Blender `bpy` 審慎邊界**：`src/stage2film/`（`Apache-2.0`）嚴禁 `import bpy`；`blender_builder/` 獨立標示 `GNU GPL-3.0`。輸出資產權利依其來源、內容及適用法律個別判定，不因腳本授權自動推定。

---

## 5. `ApprovalAuthority`、簽章、雲端判定充分條件與 MCP 規格

### 5.1 NFC + RFC 8785 JCS 與無歧義 `job_hash`（`R6-P1-02`）
- **兩步驟分離**：Step 1 入口拒絕非 NFC Unicode（`REJECT_NON_NFC_BEFORE_JCS`）；Step 2 以 RFC 8785 JCS 序列化除 `hmac_sha256` 外全部欄位計算 HMAC-SHA256。
- **完整 4 鍵排序 `job_hash` 契約（`contract_version: 1`, `SHA-256`）**：
  - 固定欄位：`contract_version` (`int=1`)、`stage_manifest_hash` (小寫 64 hex)、`model_artifacts` (物件陣列 `[{role, model_id, revision, sha256}]`，**強制按完整 4 鍵 `(role, model_id, revision, sha256)` 字典序排序並禁止完全重複條目**，無選配項以 `[]` 表示)、`workflow_artifact_sha256` (小寫 64 hex)、`generation_spec`、`render_resolution_and_timing`、`sampling_params`、`gpu_profile`、`max_authorized_cu`（所有數值為有限實數，禁 NaN/Inf）。
- **跨欄位檢查**：嚴格 RFC 3339 `date-time`、`max_authorized_cu >= estimated_cu`、`expires_at > issued_at`。

### 5.2 `ApprovalAuthority` 兩層契約與 Hash Chain 威脅模型（`R6-P1-03`, `R6-P1-04`）
- **`ApprovalAuthority` 兩層表述**：
  - **架構限制**：MCP 正式 API 不提供 `ApprovalToken` 簽發操作；正常流程僅由本機互動式 `ApprovalAuthority`（CLI/Web UI）入口簽發並寫入稽核紀錄。
  - **安全限制**：MVP 運作於同一 OS 使用者信任邊界，**不宣稱能抵禦同一 OS 使用者控制下之惡意程序刻意繞過**；若未來需跨程序抗繞過，須引入獨立 OS 身分、ACL 或獨立服務邊界。
- **Hash Chain 威脅模型（`Tamper-Evident`）**：`audit/approval_audit.jsonl`（Append-Only + `fsync` + Genesis Hash + `prev_entry_sha256` + `entry_hmac_sha256`），於啟動、簽發、消費三時機校驗。因 `entry_hmac_sha256` 金鑰亦存於同 OS 使用者憑證庫且 MVP 無外部 Checkpoint，**保證範圍明確限定為「一般資料損毀與非持有金鑰者之局部修改、刪除、截斷、重排偵測」**，不宣稱能抵抗同權限攻擊者重建整條鏈。

### 5.3 雲端建立失敗充分條件與完整判定軌跡（`R6-P0-02`）
- **區分必要條件與充分條件**：`colab new` 失敗後「至少 2 次間隔 10 秒完整分頁查詢 `colab sessions` 無新增 Session」僅為**必要條件**，**不足以單獨證明遠端無 Runtime**。
- **判定 `PROVISION_FAILED_NO_RUNTIME` 之充分條件**（須滿足必要條件 **且** 下列三項之一）：
  1. Provider 回傳明確的「配置請求已拒絕/終止且不會建立 Runtime」終態錯誤契約；
  2. 取得明確的 Provisioning 終止證據；
  3. 超過經 M0-P0 實測驗證之「最大建立延遲＋查詢等待窗口」後仍完整分頁確認無新增 Session。
  - **無法滿足上述任一充分條件時，一律維持 `UNKNOWN`（不得推定為無 Runtime）**。
- **強制判定軌跡紀錄**：`ProvisionRequestId` 必須持久化保存 `requested_at`、`cli_exit_code`/`error`、`pre_snapshot_id`、`post_snapshot_ids`、`query_timestamps`、`pagination_complete` 與 `query_results` 以利事後稽核重建。

### 5.4 MCP `2026-07-28` 協定政策
以官方穩定版 **`2026-07-28`**（無協定層 Session、無舊版握手、提供 `server/discover` 與 Tasks Extension）為 M5 首選基線，依傳輸規格傳遞版本與能力資訊（如 HTTP `MCP-Protocol-Version` Header、請求 `_meta`），不支援版本明確拒絕。**Stage2Film 自身 `JobLifecycle` 為唯一業務狀態來源**，MCP Tasks 僅作協定層呈現。

---

## 6. 凍結流程與第六輪覆審追溯表 (`R6-*`)

- **凍結流程**：`M0-A (Architecture Freeze)` ➔ `M0-P0 (Spike)` ➔ `M0-B (Capability Freeze)` ➔ `M1`（凍結後任何 Schema/核心契約異動必走 RFC/ADR 並發布新 Tag）。
- **第六輪唯一追溯表**：
  - `R6-P0-01`（Blender Z Pass 引擎/方式指定 + 光軸與離軸實測門禁 + 語義分支處置）➔ PRD §3.1、`MODEL_COMPATIBILITY.md` §3.1
  - `R6-P0-02`（`PROVISION_FAILED_NO_RUNTIME` 必要 vs 充分條件 + 完整判定軌跡）➔ PRD §5.3、`GLOSSARY.md` §2.1
  - `R6-P0-03` & `R6-P1-07`（`uint8` `C_expected` 誤差口徑、`libx264 <= 4` 硬上限、`MODEL_INPUT_VERIFIED` 4 條件防反轉）➔ PRD §3.2、`stage_manifest.schema.json`、`MODEL_COMPATIBILITY.md` §3.1
  - `R6-P1-01`（GLB `BOTTOM_CENTER` World-space AABB 精確定義）➔ PRD §1.2、`GLOSSARY.md` §1
  - `R6-P1-02`（`model_artifacts` 4 鍵 `(role, model_id, revision, sha256)` 排序與去重）➔ PRD §5.1、`approval.schema.json`
  - `R6-P1-03` & `R6-P1-04`（`ApprovalAuthority` 兩層契約 + Hash Chain 同權限威脅模型）➔ PRD §5.2、`GLOSSARY.md` §1
  - `R6-P1-05`（MVP 限定 8-bit PNG/JPEG 貼圖 + $C_i$/$S_i$ 精確定義）➔ PRD §4、`GLOSSARY.md` §1
  - `R6-P1-06`（`FINAL_VIDEO` 單一視訊軌、嚴禁 VFR 與雜軌、H.264/HEVC + `yuv420p`）➔ PRD §4、`film_manifest.schema.json`
