# 📊 Stage2Film M0-P0 Technical Feasibility Spike 結案報告

> **專案名稱**：`Stage2Film`  
> **報告版本**：`v1.0.0`（對應 **`M0-B Capability Freeze`**，Tag `m0-b-capability-freeze-v1.0.0`）  
> **執行期間**：`2026-12-07` 至 `2026-12-17`  
> **作者 / 評審者**：`etrnya`  
> **倉庫潔淨度聲明**：本 Spike 全程於獨立 scratch 沙盒執行，**零產品程式碼、零大型二進位檔污染 `Stage2Film` Git 倉庫**；所有 `M0-A` 凍結之 JSON Schema 與核心契約均無須變更（免走 RFC/ADR）。

---

## 1. 執行摘要 (Executive Summary)

`M0-P0 Technical Feasibility Spike` 旨在於投入任何 `M1` 產品程式碼前，以真實硬體與真實雲端 GPU 逐一驗證 `M0-A` 契約中的高風險假設。歷經本機硬體盤點、Blender Z Pass 離軸語義實測、真實 3D 曲面 Depth 無損編碼測試、3D 幾何穿模修治、官方 Colab API 雲端通道打通、4-bit NF4 UMT5 記憶體防 OOM、`CausVid 1.3B` 蒸餾 LoRA 加速、Depth Control A/B 對照，以及連續 3 筆獨立成片驗證，**全數 MVP 核心門禁均已實機 PASS**。

### 核心結論一覽
1. **本機無頭 3D 白模與 Depth 管線（`local_blender_stage_v1` ➔ `VERIFIED`）**：
   - 鎖定 **Blender `4.5.10 LTS` (`CYCLES` CPU 1-sample)**，光軸 + 大視場離軸實測誤差 `0.0`，確認 Z Pass 語義為 **`CAMERA_Z_DEPTH`**（與 `M0-A` 契約完全一致，免改 Schema）。
   - 實測發現真實 3D 弧形邊界下 `libx264 -crf 12` 會引發嚴重 DCT 振鈴（誤差達 `52`），正式鎖定 **`libx264 -crf 0`（FULL range 無損）** 達成 81 幀全像素 0 誤差。
2. **雲端低成本 AI 條件影片後端（`wan_vace_1_3b_causvid_colab_t4_v1` ➔ `VERIFIED`）**：
   - 於 `COLAB_T4_STANDARD`（Tesla T4 14.9 GB VRAM / 12.7 GB RAM）以 **4-bit NF4 `UMT5-XXL` 串流編碼釋放 ＋ `Wan2.1-VACE-1.3B` (FP16) ＋ `CausVid 1.3B` LoRA (`scale=0.6`, 6 steps, CFG 1.0)** 達成 **3/3 連續零 OOM 完賽**。
   - 推論時間由 20-step 原版 `33.1 分鐘` 壓縮至 **`10.0–10.6 分鐘`**（提速 **3.3 倍**），單支熱機成本僅 **`~0.27 CU ≈ NT$0.86`**，3/3 通過 `ffprobe` 容器契約、Depth A/B 對照與人類 5×5 Rubric 視覺評分（`23 / 24 / 23` 分，遠超 `18/25` 門禁）。
3. **零孤兒雲端清理與成本可觀測性（`OBSERVABLE_JOB_DELTA` PASS）**：
   - 全程使用官方 Colab API (`create_runtime` / `list_runtimes` / `delete_runtime`) ＋ Detached Worker 30 秒 Heartbeat，所有實測皆於 `finally` 一次刪除成功，雙重核實 `remaining_runtimes = []` 與 `active_assignments = 0`，**全程零孤兒計費**（Colab 餘額 `599.98` ➔ `596.58 CU`，整輪 M0-P0 全探索累計僅耗 `3.40 CU`）。
4. **誠實標記不支援與未測項目（遵守 Rule 1 & Rule 7）**：
   - 本機 RTX 4060 8GB 因系統 RAM 15.69 GB 僅餘 `3.29 GB` 可用，將 `wan_vace_1_3b_local_v1` 誠實標記為 **`UNSUPPORTED`**（待升級至 32GB/48GB RAM 後重測）。
   - `COLAB_L4`（尖峰無卡回 `FAILED_PRECONDITION`）與 `COLAB_A100` 均嚴格維持 **`UNVERIFIED`**，絕不跨卡推定。

---

## 2. 分項技術驗證證據

### 2.1 本機硬體基線與資源邊界（2026-12-07）
- **CPU / GPU**：12th Gen Intel Core `i5-12500H` + NVIDIA GeForce RTX 4060 Laptop GPU（8,084 MiB 可用 VRAM，Driver `621.14` / CUDA `13.5`）。
- **記憶體與磁碟瓶頸**：實體 RAM `15.69 GB`（開機實測可用僅 `3.29 GB`）；C 槽餘 `~28–30 GB`、D 槽餘 `163.14 GB`。
- **工程定案**：本機負責無頭 Blender 白模/EXR/Depth 封裝與 CLI/編排，大型權重嚴禁灌入 C 槽；AI 影片推論於 MVP 階段走雲端 `COLAB_T4_STANDARD`。

### 2.2 Blender Z Pass 數學語義驗證（`R6-P0-01` PASS）
- **實測環境**：官方 `Blender 4.5.10 LTS` (`6dc0b208d1b5`)。
- **測試設計**：透視相機渲染光軸 `1.0 m / 2.0 m / 5.0 m` 三目標 ＋ 大視場離軸目標（軸向 Z `2.0 m` vs 歐氏距離 `2.4245 m`），輸出 Float32 `OPEN_EXR`。
- **實測結果**：
  - `CYCLES`（CPU 1-sample）：離軸目標精確輸出 **`2.0`**（誤差 `0.0`），背景值固定 `1e10`（永不與 `clip_end` 混淆），單幀僅 `0.02s` 且不依賴無頭 GPU OpenGL 上下文。
  - `BLENDER_EEVEE_NEXT`：雖亦輸出 `2.0`，但首幀編譯耗時 `21.33s` 且背景值 `99.9977` 貼近 `clip_end`。
- **定案**：MVP 鎖定 `CYCLES`（CPU 1-sample），深度語義維持 `CAMERA_Z_DEPTH`。

### 2.3 Depth 零碰撞封裝與 3D 幾何防穿模（`VIDEO_DECODE_VERIFIED` PASS）
- **關鍵發現 1（編碼器振鈴）**：對真實 3D 弧形杯身進行 `libx264 -crf 12` 壓縮時，高反差前/背景交界引發 DCT 振鈴，最大誤差暴增至 `52`（背景溢色 `58`），遠超 `PRD.md` §3.2 上限 `<= 4` 而被門禁攔截；改用 **`libx264 -crf 0`（FULL range 無損）** 後，81 幀全像素 `fg_max_abs_error = 0`、`bg_max = 0`、`fg_min = 16`，且檔案僅 `558 KB`（較 `ffv1` 縮小 3.5 倍）。
- **關鍵發現 2（3D 白模穿模根治）**：初版咖啡杯 Torus 把手未執行布林裁切而伸入杯內（`x = +0.006 < 0.037`），AI 成片第 60 幀（270°）忠實將該瑕疵渲染為杯內破洞。改以 `BOOLEAN DIFFERENCE (EXACT)` 裁切並於 Builder 內建幾何斷言（`min_handle_radius_m = 0.03945 > 0.037`）產出 **`Golden StageBundle v2`**（`depth_control_crf0.mp4` SHA-256 `2c4c44e7d857530b2fdd38a3f884143c9587b2e4c213be676e90a4d2677d449c`），第 60 幀破洞 **100% 消失**。

### 2.4 雲端通道與三大實戰關卡攻克（2026-12-08 ~ 2026-12-10）
1. **官方 Colab API 取代舊版 CLI**：舊版 `colab new` 在無卡時卡 180 秒吃 `503`；改走官方 Colab API（`X-Goog-User-Project` + `create_runtime`）後，無卡 35–41 秒即明確回 `FAILED_PRECONDITION`，有卡 T4 僅 **4 秒秒開**。
2. **繞過 5 分鐘執行硬牆**：Colab `execute_code` 單次逾 ~300 秒會斷線送出 `KeyboardInterrupt`；改採遠端 `subprocess.Popen(..., start_new_session=True)` Detached Worker ＋ 每 30 秒輪詢 `worker_status.json`，穩定跑完 26–30 分鐘雙片批次零斷線。
3. **攻克 T4 Standard 12.67 GB RAM OOM**：FP16 `UMT5-XXL`（~10.7 GB）經 CPU 載入必觸發 OOM Killer；改採 `bitsandbytes` 4-bit NF4 ＋ `device_map={"": "cuda:0"}` 算完 `prompt_embeds` 立即 `del` 釋放，再載入 Transformer + FP32 Tiled VAE + `enable_model_cpu_offload()`，將 RAM 峰值穩控於 `9.6–11.0 GB`、VRAM 峰值穩控於 `8,150 MiB`。

### 2.5 `MODEL_INPUT_VERIFIED`、Depth A/B 與 3 筆獨立 Run 實證（2026-12-10 & 2026-12-17）
- **`MODEL_INPUT_VERIFIED`（4/4 PASS）**：`tensor_shape = [1, 3, 81, 480, 832]`、`bg_max = -1.0`、`fg_min = -0.87451`（分離間隙 `0.12549`）、`near_mean = +0.709806 > far_mean = -0.556545`、`Pearson r = 1.0`。
- **Depth Control A/B（PASS）**：同熱機同 Prompt / Seed=42 跑正常 Depth（把手逆時針）vs 水平翻轉 Depth（把手順時針），主結構與運鏡方向 100% 反轉跟隨。
- **3 筆連續獨立 Run 與人類 5×5 視覺評分（3/3 PASS，評審 `etrnya`）**：

| Run | Seed | 推論時間 | VRAM / RAM 峰值 | `ffprobe` 容器契約 | 遠端/本機 SHA-256 | 5×5 視覺總分 | 評審意見 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Run 1** | `42` | `604.41s` | `8,150 / 9,706 MiB` | PASS (H.264 High, `yuv420p`, 24fps CFR, 81f, 1 stream) | 一致 (`87,689 B`) | **23 / 25** | 焦糖棕陶瓷杯，結構完整無破洞 |
| **Run 2** | `1024` | `632.01s` | `8,150 / 9,635 MiB` | PASS (同左) | 一致 (`83,038 B`) | **24 / 25** | 米白細點陶瓷杯，**三支中最佳，光影最協調** |
| **Run 3** | `2026` | `633.40s` | `8,152 / 10,978 MiB` | PASS (同左) | 一致 (`73,624 B`) | **23 / 25** | 深巧克力棕陶瓷杯，幾何與運鏡高度一致 |

---

## 3. 移交至 `M1` 產品碼開發之硬性工程約束

1. **Blender Builder（`blender_builder/`，`GPL-3.0` 隔離）**：
   - 預設引擎鎖定 `CYCLES`（CPU 1-sample），強制 `--disable-autoexec`。
   - 所有程式化幾何原語（`PRIMITIVE`）必須內建防穿模幾何斷言；輸出 Depth 控制影片強制使用 **`libx264 -crf 0` FULL range** 或 `ffv1`，並內建解碼零誤差驗證。
2. **雲端 Worker（M2 接軌準備）**：
   - 正式採用官方 Colab API + Jupyter Contents REST API（所有路徑強制帶 `content/` 前綴）+ Detached Worker Heartbeat + `try/finally` 無條件 `delete_runtime` 與雙重 `list_runtimes` / `usage` 核實。
   - 支援同熱機多鏡頭批次重用以攤提 3–6 分鐘冷啟動下載成本，並嚴守避免高頻開關機觸發動態冷卻。
3. **`M1` 範圍嚴守 Rule 6**：
   - 優先完成最小可用本機閉環：`ShotSpec` (NFC + Draft 2020-12 Schema 驗證) ➔ `Application Core` + `s2f` CLI ➔ 無頭 Blender 產出不可變版本化 `StageBundle` (`*.tmp/` 原子提交 + `LATEST.json`) ➔ `VIDEO_DECODE_VERIFIED` 自動驗收；禁止於 M1 偷跑 Web UI、MCP 或 P2 功能。
