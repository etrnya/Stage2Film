# 🧪 Stage2Film 模型相容性矩陣與 M0-P0 實測紀錄 (MODEL_COMPATIBILITY)

> **版本**：`v1.1.0`（`M0-B Capability Freeze`，承接 `M0-A Architecture Freeze` `v1.0.0` 與 `M0-P0 Technical Feasibility Spike` 2026-12-07 ~ 2026-12-17 實機驗證證據）  
> **狀態**：`FROZEN_CAPABILITY (M0-B)`（`local_blender_stage_v1` 與 `wan_vace_1_3b_causvid_colab_t4_v1` 已取得完整實機驗證證據升格 **`VERIFIED`**；`wan_vace_1_3b_local_v1` 實測受限於本機可用 RAM 標記 **`UNSUPPORTED`**；其餘未實測雲端大卡 Profile 嚴格維持 **`UNVERIFIED`**，絕不跨卡推定）  
> **對應修訂**：`R2-P0-01`, `R6-P0-01`, `R6-P0-02`, `R6-P0-03`, `R6-P1-07`  
> **完整實測報告**：見 [M0-P0_SPIKE_REPORT.md](./M0-P0_SPIKE_REPORT.md)

---

## 1. 五級狀態定義與三維獨立驗證

- **`CapabilityStatus`（嚴格區分設計、無證據、已驗證與對外支援）**：
  - `DESIGNED`：已完成設計，尚未執行必要驗證
  - `UNVERIFIED`：缺少足夠驗證證據，不能宣稱支援（**所有未實測之 Depth 項目與 GPU Profile 預設均為 `UNVERIFIED`**）
  - `VERIFIED`：已依指定測試程序取得符合要求的驗證證據（不自動代表對外承諾支援）
  - `SUPPORTED`：對外承諾支援，且必以有效 `VERIFIED` 證據為依據；若測試環境、模型版本、Workflow 或硬體變更，既有證據立即失效並退回 `UNVERIFIED`
  - `UNSUPPORTED`：已實測確認不符合要求，或明確不提供支援
- **三維獨立驗證（互不替代）**：
  1. **`TECHNICAL_VERIFIED`**：3/3 連續完成 `StageBundle` ➔ 推論 ➔ **VAE Decode** ➔ 可播放 `.mp4` + `FilmBundle` Hash 通過 ➔ 遠端 `Runtime = STOPPED`（任何技術失敗直接重置連續計數）。
  2. **`COST_OBSERVABILITY`**：`OBSERVABLE_JOB_DELTA`（單併發前後差值可測）vs `UNAVAILABLE`（`actual_cu = null`）。
  3. **`VISUAL_QUALITY`**：依 §3.2 5×5 評分錨點規準，連續 3 次 Run 均達「單項 ≥ 3 且總分 ≥ 18/25」（MVP 至少 1 位評分者，多人一致性列為後續品質強化）。

---

## 2. 當前能力狀態矩陣（`M0-B Capability Freeze` 基線）

| Profile ID | 目標硬體 | 目標模型與解析度 Profile | 狀態 | M0-P0 實測結論與備註 |
| :--- | :--- | :--- | :---: | :--- |
| `local_blender_stage_v1` | 本機 Win 11 (`i5-12500H` CPU / RTX 4060) | Blender `4.5.10 LTS` (`CYCLES` 1-sample) Clay + Depth EXR (`480P_16_9` / `720P_16_9`) | **`VERIFIED`** | 光軸 1m/2m/5m ＋ 離軸 2.0m 實測誤差 `0.0`，確認 `CAMERA_Z_DEPTH`；`Golden StageBundle v2` 81 幀 `libx264 -crf 0` 通過 `VIDEO_DECODE_VERIFIED`（`fg_max_abs_error = 0`、`bg_max = 0`、`fg_min = 16`） |
| `wan_vace_1_3b_causvid_colab_t4_v1` | `COLAB_T4_STANDARD` (Tesla T4 14,912.7 MiB VRAM / 12,975.5 MiB RAM) | `Wan2.1-VACE-1.3B-diffusers` (FP16) + 4-bit NF4 UMT5 + `CausVid 1.3B` LoRA (`scale=0.6`, 6 steps, CFG 1.0, `480P_16_9` 832×480, 81f 24fps) | **`VERIFIED`** | **3/3 連續獨立 Run PASS**（推論 `604–633s`，VRAM 峰值 `8,150–8,152 MiB`，RAM 峰值 `9,635–10,978 MiB`）；通過 `MODEL_INPUT_VERIFIED` 4/4、Depth A/B PASS、`ffprobe` 容器契約 3/3 PASS、人類 5×5 Rubric 評分 `23 / 24 / 23`、單支約 `0.27 CU`、零孤兒清理 `remote_stopped_verified = true` |
| `wan_vace_1_3b_local_v1` | 本機 RTX 4060 Laptop (8GB VRAM / 16GB RAM) | `Wan VACE 1.3B` (`480P_16_9`, 832×480) | **`UNSUPPORTED`** | 本機基線盤點實體 RAM 15.69 GB 僅餘 `3.29 GB` 可用且 C 槽餘 `~28 GB`，無法承載 UMT5 + 1.3B 推論（待未來升級至 32GB/48GB RAM 後重測再評） |
| `wan_vace_14b_colab_l4_v1` | `COLAB_L4` (24GB 級) | `Wan VACE 14B` 量化/Offload (`720P_16_9`) | **`UNVERIFIED`** | 尖峰時段實測 `FAILED_PRECONDITION` / `503` 無可用容量，尚未完成 3 筆獨立實測；絕不跨卡推定 |
| `wan_vace_14b_colab_a100_40g_v1` | `COLAB_A100_40GB` | `Wan VACE 14B` (`720P_16_9`) | **`UNVERIFIED`** | 尚未實測；須獨立完成 3 筆 Run Record 方可升格 |
| `wan_vace_14b_colab_a100_80g_v1` | `COLAB_A100_80GB` | `Wan VACE 14B` (`720P_16_9`) | **`UNVERIFIED`** | 尚未實測；須獨立完成 3 筆 Run Record 方可升格 |
| `hunyuan_video_13b_a100_80g_v1` | `COLAB_A100_80GB` | `HunyuanVideo 13B`（選配，官方需求 60GB/建議 80GB） | **`UNVERIFIED`** | 選配 POC，不阻斷 Wan VACE MVP |

> ⚠️ **16-bit Depth 誠實定位（`R5-P1-01`）**：16-bit (`gray16le` + `ffv1`) 僅列為 `StageBundle` 之可保存能力，**不列為 Wan VACE MVP 已支援控制輸入**，須待 `MODEL_INPUT_VERIFIED` 實測證明模型前處理不降位元後方得升格。  
> ⚠️ **`VERIFIED` ≠ `SUPPORTED`**：以上標示 `VERIFIED` 之 Profile 僅代表已通過 M0-P0 實機可行性與品質驗證，待 M1/M2 正式產品碼與自動化測試通過後，方可升格為對外承諾之 `SUPPORTED`。

---

## 3. M0-P0 必測技術與視覺規準（實測結果摘要）

### 3.1 Blender Z Pass 光軸＋離軸實測與雙層 Depth 零碰撞（`R6-P0-01`, `R6-P0-03`, `R6-P1-07`）
1. **光軸 1 m / 2 m / 5 m ＋ 離軸實機 EXR 測試組（PASS）**：鎖定 Blender **`4.5.10 LTS`** 與 **`CYCLES`（CPU 1-sample）**。實測光軸 1m / 2m / 5m 與大視場離軸 2.0 m（歐氏距離 `2.4245 m`）皆精確輸出 `2.0`（誤差 `0.0`，背景固定 `1e10`，每幀 `0.02s` 免 OpenGL 上下文），**正式確認 Z Pass 語義為 `CAMERA_Z_DEPTH`，免走 RFC 修改 `M0-A` 契約**。
2. **`VIDEO_DECODE_VERIFIED`（PASS）**：真實 3D 曲面高反差邊界下，`libx264 -crf 12` 因 DCT 振鈴產生最大誤差 `52`（背景溢色達 `58`）遭門禁攔截；改用 **`libx264 -crf 0`（FULL range 無損）** 封裝 `Golden StageBundle v2`（已以布林差集根治把手穿模，`min_handle_radius_m = 0.03945 > 0.037`），81 幀全像素達成 `fg_max_abs_error = 0`、`bg_max = 0`、`fg_min = 16`。
3. **`MODEL_INPUT_VERIFIED`（4/4 硬性條件 PASS）**：於 `WanVACEPipeline.video_processor.preprocess_video` 實測 `depth_control_crf0.mp4`（SHA-256 `2c4c44e7d857530b2fdd38a3f884143c9587b2e4c213be676e90a4d2677d449c`）：
   - `tensor_shape = [1, 3, 81, 480, 832]`
   - ① 背景/前景可分離：`bg_tensor_max = -1.0`、`fg_tensor_min = -0.87451`（分離間隙 **`0.12549`** > `0.05`）
   - ② 近遠相對順序正確：`near_tensor_mean = +0.709806 > far_tensor_mean = -0.556545`（防深度反轉通過）
   - ③ 單調性：`monotonic_pearson_r = 1.0`（> `0.999`）
   - ④ 完整留存輸入雜湊、解碼張量統計與遠端執行紀錄。
4. **Depth Control A/B 測試（PASS）**：於同一 `COLAB_T4_STANDARD` 熱機 Runtime 以相同 Prompt 與 `Seed = 42` 產出 Run A（正常 Depth，把手 `右 → 正前 → 左 → 正後 → 右` 逆時針）與 Run B（水平翻轉 Depth，把手精準反轉為 `左 → 正前 → 右 → 正後 → 左` 順時針），視覺逐幀對照確認 3D Depth Map 精準主導物件幾何與 360° 運鏡軌跡。

### 3.2 Golden Benchmark 5×5 視覺品質評分錨點規準 (Rubric — `R5-P0-05`, `R5-P1-09`)
- **固定輸入與 360° 運鏡**：單一咖啡杯（`Golden StageBundle v2`，`ORBIT_OPEN_360`：初始方位角 `0°` 於 `-Y` 朝 `+Y`、`+Z` 俯視逆時針、`XY` 水平面、`0°` 至 `360*(N-1)/N` 度）；跨 Run 比較採用完全相同 Prompt、解析度、影格數與模型/LoRA 權重，僅變換獨立 Seed（`42` / `1024` / `2026`）。
- **參考資料與評分方式**：並排對照 `preview/clay_preview.mp4` 與 4 列 × 5 關鍵幀對照圖（第 1、21、41、61、81 幀）並播放完整 24fps 成片。
- **紀錄義務**：每次 Run 獨立保存單項分數、總分、評分者代號（`etrnya`）與評分時間戳。

| 評分項目 | 1 分（嚴重失敗） | 2 分（不達標） | 3 分（MVP 最低合格） | 4 分（良好） | 5 分（極佳） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. 主要物件完整度** | 物件斷裂、嚴重殘缺或無法辨識 | 局部明顯缺損（如把手消失數幀） | 核心結構完整可辨識，僅細部偶有輕微模糊 | 結構完整清晰，僅極輕微邊緣微瑕 | 全程結構銳利完整，無任何殘缺 |
| **2. 幾何形變控制** | 劇烈液化、融化或比例嚴重扭曲 | 旋轉時杯身明顯歪斜或伸縮 | 整體比例合理，偶見輕微邊緣軟化或小幅形變 | 僅極輕微局部形變，幾乎不影響觀感 | 幾何剛性高度穩定，無肉眼可見扭曲 |
| **3. 運鏡軌跡遵循度** | 鏡頭方向錯誤、靜止或亂飄 | 僅部分段落跟隨，角度偏差顯著 | 環繞方向與主視角變化與白模一致，僅微幅速度/角度誤差 | 運鏡流暢且高度貼合白模軌跡 | 與白模運鏡及透視變化幾乎無差異 |
| **4. 時間閃爍控制** | 劇烈逐幀閃爍、跳色無法觀看 | 明顯紋理抖動或背景閃動干擾主體 | 主體材質與光影基本穩定，僅背景或細節有輕微閃爍 | 全程畫面平順，僅極細微高頻紋理微動 | 時間一致性極佳，無明顯閃爍 |
| **5. 物理存在穩定性** | 主體消失、分裂成多物或憑空雜物遮擋 | 出現明顯漂移或短暫多餘偽影 | 主體穩定存在於預期位置，無消失或大型增生雜物 | 位置鎖定準確，無明顯偽影 | 位置與存在感完全穩定，無任何偽影 |

---

## 4. `M0-B` 實測 Profile 總結與 3 筆獨立 Run Record

### 4.1 `local_blender_stage_v1`

```yaml
profile_summary:
  profile_id: "local_blender_stage_v1"
  status: "VERIFIED"
  blender_version: "4.5.10 LTS (6dc0b208d1b5)"
  render_engine: "CYCLES (CPU, 1-sample)"
  z_pass_semantic_verified: "CAMERA_Z_DEPTH"
  z_pass_off_axis_error_m: 0.0
  video_decode_verified: "VERIFIED"
  depth_encoder_locked: "libx264 -crf 0 (FULL range, yuvj420p/fullrange=on)"
  golden_bundle_v2_depth_sha256: "2c4c44e7d857530b2fdd38a3f884143c9587b2e4c213be676e90a4d2677d449c"
  fg_max_abs_error_u8: 0
  bg_max_u8: 0
  fg_min_u8: 16
```

### 4.2 `wan_vace_1_3b_causvid_colab_t4_v1`（3 筆連續獨立 Run Record）

```yaml
profile_summary:
  profile_id: "wan_vace_1_3b_causvid_colab_t4_v1"
  status: "VERIFIED"
  technical_verified: "VERIFIED"               # 3/3 連續完成推論 + VAE Decode + ffprobe 容器契約 + 遠端 STOPPED
  cost_observability: "OBSERVABLE_JOB_DELTA"   # 單併發前後 CU 差值實測可觀測（單支熱機約 0.27 CU）
  visual_quality_status: "VERIFIED"            # 3/3 runs >= 18/25 & min item >= 3 (23, 24, 23)
  video_decode_verified: "VERIFIED"
  model_input_verified: "VERIFIED"             # sep_gap=0.12549, near>far, pearson_r=1.0
  depth_ab_test: "VERIFIED"                    # Run A (CCW) vs Run B Flipped (CW) 視覺對照通過
  colab_session_name_recovery_test: "VERIFIED" # 官方 Colab API create_runtime/list_runtimes/delete_runtime 100% 核實
  runs:
    - run_index: 1
      executed_at: "2026-12-10T15:22:01Z"
      runtime_name: "runtimes/s2f-m0p0-t4std-v2ab-01"
      gpu_name: "Tesla T4"
      vram_total_mib: 14912.7
      model_artifact_hashes:
        base_model: "Wan-AI/Wan2.1-VACE-1.3B-diffusers@ec4d2cb062b548996b179d493fdd05340de702a1"
        vae_safetensors_sha256: "d6e524b3fffede1787a74e81b30976dce5400c4439ba64222168e607ed19e793"
        causvid_lora_sha256: "8e5331e780ffb16520bf1ff7ba90188ebd271a4698e5be8e618800e809cca704"
      workflow_artifact_sha256: "spike_wan_vace_v2_ab_poc.py (M0-P0 v2 A/B)"
      resolution_profile: "480P_16_9"
      fps: 24
      frame_count: 81
      seed: 42
      steps: 6
      guidance_scale: 1.0
      lora_scale: 0.6
      vram_load_peak_mib: 7899.5
      vram_infer_peak_mib: 8150.0
      system_ram_peak_mib: 9705.7
      vae_decode_status: "SUCCEEDED"
      ffprobe_container_check: "PASS (h264 High, yuv420p, 24/1 CFR, 81 frames, 1 stream)"
      output_video_sha256: "5629235dee7e91e858d13cfa8c153009e2bd66ca72142b2dfc37d14a8fcc06e5"
      runtime_stopped_evidence: "delete_runtime ok=True (attempt 1); remaining_runtimes=[]; active_assignments=0"
      cold_start_seconds: 513.73               # download 393.41s + pip/env 28.57s + load 91.75s
      generation_seconds: 604.41
      actual_cu: 0.275                         # 雙片同熱機總耗 0.55 CU (597.78 -> 597.23) 均攤
      visual_review:
        reviewer_id: "etrnya"
        reviewed_at: "2026-12-17T20:22:30+08:00"
        scores: { integrity: 5, deformation: 4, camera: 5, flicker: 4, stability: 5 }
        total_score: 23
        notes: "焦糖棕陶瓷杯結構完整、無杯內破洞、360度運鏡精準"

    - run_index: 2
      executed_at: "2026-12-17T11:49:26Z"
      runtime_name: "runtimes/s2f-m0b-t4std-runs23-01"
      gpu_name: "Tesla T4"
      vram_total_mib: 14912.7
      model_artifact_hashes:
        base_model: "Wan-AI/Wan2.1-VACE-1.3B-diffusers@ec4d2cb062b548996b179d493fdd05340de702a1"
        vae_safetensors_sha256: "d6e524b3fffede1787a74e81b30976dce5400c4439ba64222168e607ed19e793"
        causvid_lora_sha256: "8e5331e780ffb16520bf1ff7ba90188ebd271a4698e5be8e618800e809cca704"
      workflow_artifact_sha256: "d64b36b76f5d2bac2361f6a24f19e48a2258df629bb31292984455f6ca33548d"
      resolution_profile: "480P_16_9"
      fps: 24
      frame_count: 81
      seed: 1024
      steps: 6
      guidance_scale: 1.0
      lora_scale: 0.6
      vram_load_peak_mib: 7899.5
      vram_infer_peak_mib: 8150.0
      system_ram_peak_mib: 9634.5
      vae_decode_status: "SUCCEEDED"
      ffprobe_container_check: "PASS (h264 High, yuv420p, 24/1 CFR, 81 frames, 1 stream)"
      output_video_sha256: "50d015bc159065f6e3375ec345823a678ce561c5a3cd1ad79ae684f65312ad6a"
      runtime_stopped_evidence: "delete_runtime ok=True (attempt 1); remaining_runtimes=[]; active_assignments=0"
      cold_start_seconds: 306.37               # download 178.36s + pip/env 32.90s + load 95.11s
      generation_seconds: 632.01
      actual_cu: 0.27                          # 雙片同熱機總耗 0.54 CU (597.12 -> 596.58) 均攤
      visual_review:
        reviewer_id: "etrnya"
        reviewed_at: "2026-12-17T20:22:30+08:00"
        scores: { integrity: 5, deformation: 5, camera: 5, flicker: 4, stability: 5 }
        total_score: 24
        notes: "米白細點陶瓷杯；評審認定三支中最佳，光影最協調"

    - run_index: 3
      executed_at: "2026-12-17T12:05:30Z"
      runtime_name: "runtimes/s2f-m0b-t4std-runs23-01"
      gpu_name: "Tesla T4"
      vram_total_mib: 14912.7
      model_artifact_hashes:
        base_model: "Wan-AI/Wan2.1-VACE-1.3B-diffusers@ec4d2cb062b548996b179d493fdd05340de702a1"
        vae_safetensors_sha256: "d6e524b3fffede1787a74e81b30976dce5400c4439ba64222168e607ed19e793"
        causvid_lora_sha256: "8e5331e780ffb16520bf1ff7ba90188ebd271a4698e5be8e618800e809cca704"
      workflow_artifact_sha256: "d64b36b76f5d2bac2361f6a24f19e48a2258df629bb31292984455f6ca33548d"
      resolution_profile: "480P_16_9"
      fps: 24
      frame_count: 81
      seed: 2026
      steps: 6
      guidance_scale: 1.0
      lora_scale: 0.6
      vram_load_peak_mib: 7899.5
      vram_infer_peak_mib: 8151.5
      system_ram_peak_mib: 10978.1
      vae_decode_status: "SUCCEEDED"
      ffprobe_container_check: "PASS (h264 High, yuv420p, 24/1 CFR, 81 frames, 1 stream)"
      output_video_sha256: "57ecf80c1c038f49b4c39d584cacb38e53a351d31aaf1c8751ef5cc37d46e943"
      runtime_stopped_evidence: "delete_runtime ok=True (attempt 1); remaining_runtimes=[]; active_assignments=0"
      cold_start_seconds: 0.0                  # 同熱機續跑
      generation_seconds: 633.40
      actual_cu: 0.27                          # 雙片同熱機總耗 0.54 CU (597.12 -> 596.58) 均攤
      visual_review:
        reviewer_id: "etrnya"
        reviewed_at: "2026-12-17T20:22:30+08:00"
        scores: { integrity: 5, deformation: 4, camera: 5, flicker: 4, stability: 5 }
        total_score: 23
        notes: "深巧克力棕陶瓷杯結構與運鏡高度一致，零破洞零雜物"
```
