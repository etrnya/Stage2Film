# 🛡️ Stage2Film 專案專規與工程防坑指南 (Project-Level AGENTS.md)

> **專案名稱**：`Stage2Film`  
> **版本基線**：`PRD v1.0.0`（`M0-A Architecture Freeze` `m0-a-architecture-freeze-v1.0.0` ＋ **`M0-B Capability Freeze` `m0-b-capability-freeze-v1.0.0`**；已完成 `M0-P0` 本機 Blender 與 `COLAB_T4_STANDARD` `Wan2.1-VACE-1.3B + CausVid` 3/3 實機驗證，正式解鎖 `M1` 產品碼開發）  
> **作者代號**：`etrnya`（嚴禁填入真實本名）  
> **授權**：`Apache 2.0`（外部引擎與模型授權邊界見 [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)）

---

## 一、六大正式工程規則 (Core Engineering Rules)

所有參與 `Stage2Film` 設計、實作與審查的 AI 助理與協作者，必須無條件遵守以下 6 條硬規則：

### Rule 1：Evidence Before Capability Claims（實測先於能力宣稱）
任何模型、GPU 或效能支援宣稱，都必須有對應實測紀錄，嚴格區分三種狀態：
- **`DESIGNED`**：已完成架構設計，尚未實機驗證（**絕不可寫成正式支援**）。
- **`VERIFIED`**：已完成 M0-P0 或獨立 POC 實機驗證並記錄於 `docs/MODEL_COMPATIBILITY.md`。
- **`SUPPORTED`**：已通過正式里程碑驗收門禁並納入支援矩陣。

### Rule 2：Contract Before Implementation（契約先於實作）
任何核心模組開始寫程式碼前，對應之 JSON Schema（`schemas/`）、術語定義（`GLOSSARY.md`）、錯誤碼、相容性政策與 Golden Fixtures 必須先行完成。

### Rule 3：Fail-Closed（失效即關閉）
遇以下任何狀況一律明確拒絕執行並回傳標準 `ErrorCode`，**嚴禁自動降級為未授權模式或忽略錯誤硬跑**：
- `ShotSpec` 不合法或含未知欄位（`SHOT_SPEC_INVALID`）
- 實測硬體不符合目標 `ModelProfile`（`RUNTIME_CAPABILITY_MISMATCH`）
- `StageBundle` / `FilmBundle` 缺檔或雜湊不符（`STAGE_BUNDLE_CORRUPTED` / `FILM_BUNDLE_INCOMPLETE`）
- 雲端任務未具人類簽發且有效之 `ApprovalToken`（`APPROVAL_TOKEN_REQUIRED` / `INVALID` / `EXPIRED`）
- `WorkflowProfile` 未鎖定雜湊或含未信任 Custom Node（`WORKFLOW_PROFILE_UNVERIFIED` / `UNTRUSTED_CUSTOM_NODE`）
- 外部資產路徑越權、Symlink/Junction 逃逸或雜湊不符（`ASSET_PATH_FORBIDDEN` / `ASSET_HASH_MISMATCH`）

### Rule 4：No Silent Resource Leakage（零靜默資源外洩）
所有雲端 Runtime 皆須具備：`runtime_id`、`job_id`、持久化狀態（`state/active_runtimes.json`）、清理佇列紀錄、遠端狀態核實證據（`colab status` / `sessions`）與 `s2f runtime recover` 恢復路徑；連續 3 次清理失敗必須停駐 `STOP_FAILED` 告警，絕不偽標 `STOPPED`。

### Rule 5：Minimal Dependency（核心最小相依）
`Stage2Film` Core 維持 Python 3.10+ 零重型依賴，不硬依賴 `LocalGPU-OS`、`model-hub-agent`、`CodeCut-Studio`、特定 LLM API 或特定 ComfyUI Custom Node；以上皆透過 Domain Port 以選配 Adapter 掛接。

### Rule 6：No Premature Features（禁止過早開發）
在 M0 凍結與 M0-P0 技術可行性驗證完成前，禁止提前開發產品程式碼；M1 階段禁止提前開發 Web UI、MCP、`Hunyuan3D`、多角色動畫或複雜建築巡檢。先走通最小可用閉環：`ShotSpec` ➔ 無頭 Blender (`StageBundle`) ➔ 人工確認 ➔ 人類核准 `ApprovalToken` ➔ `Wan VACE` (`FilmBundle`)。

### Rule 7：Document Status ≠ Verification Status（文件完成度不等於系統驗證成熟度）
嚴禁將 `DOCUMENT_REVIEW = PASS` 或 JSON Schema 語法合法等同於程式行為通過測試或 GPU/Runtime 已實機驗證。所有文件檢查清單必須明確分離 `DOCUMENT_REVIEW`、`SCHEMA_VALIDATION`、`IMPLEMENTATION_TEST` 與 `RUNTIME_TEST` 四層；在缺少真實執行證據前，對應項目一律維持 `UNVERIFIED` / `NOT_STARTED`。

---

## 二、安全與實戰防坑硬不變量 (Security Invariants)

1. **禁止 LLM 任意 `bpy` 執行**：自然語言只能透過 `s2f plan` 產出宣告式 `ShotSpec` 草稿，經安全 YAML 解析與 Schema 驗證後由受審計之內部 Builder 執行；Blender 一律加 `--disable-autoexec`。
2. **禁止 MCP Agent 自行核准雲端花費**：`ApprovalToken` Schema 嚴格限定 `issued_by_channel` 僅可為 `LOCAL_CLI` 或 `LOCAL_WEB_UI`。
3. **零 `shell=True`**：所有子程序（Blender、FFmpeg、`google-colab-cli`）一律使用陣列參數呼叫，由 AST 測試自動把關。
4. **不可變版本化輸出**：所有 Bundle 寫入全新 `*.tmp/` 驗完雜湊後原子改名，再以單一 `LATEST.json` 指標提交，絕不在斷電瞬間遺失前一次有效輸出。
5. **Blender `bpy` GPL-3.0 邊界隔離**：`src/stage2film/` 主套件（`Apache-2.0`）**嚴禁直接 `import bpy`**；使用 `bpy` 之腳本獨立置於 `blender_builder/` 並標示 `GPL-3.0`。
6. **`M0-A` 凍結變更治理**：`M0-A` 凍結後，若 `M0-P0` 證據迫使修改已凍結之 Schema 或核心契約，必須走正式 RFC/ADR 審查並發布新 Tag，嚴禁原地修改舊 Tag。
