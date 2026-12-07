# 🧪 Stage2Film 模型相容性矩陣與 M0-P0 實測計畫 (MODEL_COMPATIBILITY)

> **版本**：`v1.0.0`（`M0-A Architecture Freeze`，收斂自 `v1.0.6-draft` 六輪覆審基線）  
> **狀態**：`FROZEN_CONTRACT (M0-A)`（目前所有 AI Profile 仍嚴格維持 `DESIGNED` / `UNVERIFIED`，嚴禁於 M0-P0 實測完成前升格）  
> **對應修訂**：`R2-P0-01`, `R6-P0-01`, `R6-P0-02`, `R6-P0-03`, `R6-P1-07`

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

## 2. 當前能力狀態矩陣（Pre-M0 基線）

| Profile ID | 目標硬體 | 目標模型與解析度 Profile | 狀態 | M0-P0 驗證要求 |
| :--- | :--- | :--- | :---: | :--- |
| `local_blender_stage_v1` | 本機 RTX 4060 / CPU (Win 11) | Blender 4.x Clay + Depth EXR (`720P_16_9` / `1080P_16_9`) | `DESIGNED` | 1m/2m/5m 實機 EXR 距離驗證 + 5 類影格 `VIDEO_DECODE_VERIFIED` |
| `wan_vace_1_3b_local_v1` | 本機 RTX 4060 Laptop (8GB) | `Wan VACE 1.3B` (`480P_16_9`, 832×480) | `DESIGNED` | 獨立 3 次 Run Record；失敗標 `UNSUPPORTED` |
| `wan_vace_14b_colab_l4_v1` | `COLAB_L4` (24GB 級) | `Wan VACE 14B` 量化/Offload (`720P_16_9`) | `DESIGNED` | 獨立 3 次 Run Record + `MODEL_INPUT_VERIFIED` + Depth A/B |
| `wan_vace_14b_colab_a100_40g_v1` | `COLAB_A100_40GB` | `Wan VACE 14B` (`720P_16_9`) | `DESIGNED` | **獨立 3 次 Run Record**（不可跨卡推定） |
| `wan_vace_14b_colab_a100_80g_v1` | `COLAB_A100_80GB` | `Wan VACE 14B` (`720P_16_9`) | `DESIGNED` | **獨立 3 次 Run Record** |
| `hunyuan_video_13b_a100_80g_v1` | `COLAB_A100_80GB` | `HunyuanVideo 13B`（選配，官方需求 60GB/建議 80GB） | `DESIGNED` | 選配 POC，不阻斷 Wan VACE MVP |

> ⚠️ **16-bit Depth 誠實定位（`R5-P1-01`）**：16-bit (`gray16le` + `ffv1`) 僅列為 `StageBundle` 之可保存能力，**不列為 Wan VACE MVP 已支援控制輸入**，須待 `MODEL_INPUT_VERIFIED` 實測證明模型前處理不降位元後方得升格。

---

## 3. M0-P0 必測技術與視覺規準

### 3.1 Blender Z Pass 光軸＋離軸實測與雙層 Depth 零碰撞（`R6-P0-01`, `R6-P0-03`, `R6-P1-07`）
1. **光軸 1 m / 2 m / 5 m ＋ 離軸實機 EXR 測試組**：指定單一 Blender 4.2/4.5 LTS 版號與 Render Engine（`BLENDER_EEVEE_NEXT` 或 `CYCLES`），以 MVP 實際透視相機渲染「光軸上 1.0 m / 2.0 m / 5.0 m ＋ 至少 1 組大視場離軸已知座標測試點」，記錄 EXR 原始值、軸向 Z 預期值、歐氏視線距離預期值與誤差，確認 Z Pass 實際數學語義後才於 `M0-B` 定案。
2. **`VIDEO_DECODE_VERIFIED`**：以 5 類測試影格驗證 `uint8` 解碼誤差（`C_expected` 為編碼前預期整數碼值；`ffv1` 上限 `0`、`libx264` 上限 **`<= 4`**），背景解碼值嚴格 `< 8`、前景嚴格 `>= 16 - max_decode_abs_error`。
3. **`MODEL_INPUT_VERIFIED`（4 項硬性條件）**：固定模型版本、`WorkflowArtifact`、輸入解析度、縮放、張量正規化與取樣位置，同時驗證：① 前處理張量之背景/前景可分離（明訂門檻）；② **最近與最遠前景相對順序正確（防深度反轉）**；③ 深度單調性符合預期；④ 留存測試影像、解碼影像與實際模型輸入張量之可追溯證據。
4. **Depth Control A/B 測試**：組別 A（正常 Depth）vs 組別 B（移除或水平翻轉 Depth），同 Prompt/Seed 確認組別 A 物件位置、輪廓與環繞方向顯著遵循 3D 白模。

### 3.2 Golden Benchmark 5×5 視覺品質評分錨點規準 (Rubric — `R5-P0-05`, `R5-P1-09`)
- **固定輸入與 360° 運鏡**：單一咖啡杯（`ORBIT_OPEN_360`：初始方位角 `0°` 於 `-Y` 朝 `+Y`、`+Z` 俯視逆時針、`XY` 水平面、`0°` 至 `360*(N-1)/N` 度）；跨模型比較必用完全相同 Prompt、Seed、解析度與影格數。
- **參考資料與評分方式**：並排對照 `preview/clay_preview.mp4` 與 `preview/depth_preview.mp4`，採「**整段原始 FPS 播放 ＋ 5 個關鍵幀（第 1、25%、50%、75%、最後幀）逐幀檢視**」。
- **紀錄義務**：每次 Run 獨立保存單項分數、總分、評分者代號與評分時間戳。

| 評分項目 | 1 分（嚴重失敗） | 2 分（不達標） | 3 分（MVP 最低合格） | 4 分（良好） | 5 分（極佳） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. 主要物件完整度** | 物件斷裂、嚴重殘缺或無法辨識 | 局部明顯缺損（如把手消失數幀） | 核心結構完整可辨識，僅細部偶有輕微模糊 | 結構完整清晰，僅極輕微邊緣微瑕 | 全程結構銳利完整，無任何殘缺 |
| **2. 幾何形變控制** | 劇烈液化、融化或比例嚴重扭曲 | 旋轉時杯身明顯歪斜或伸縮 | 整體比例合理，偶見輕微邊緣軟化或小幅形變 | 僅極輕微局部形變，幾乎不影響觀感 | 幾何剛性高度穩定，無肉眼可見扭曲 |
| **3. 運鏡軌跡遵循度** | 鏡頭方向錯誤、靜止或亂飄 | 僅部分段落跟隨，角度偏差顯著 | 環繞方向與主視角變化與白模一致，僅微幅速度/角度誤差 | 運鏡流暢且高度貼合白模軌跡 | 與白模運鏡及透視變化幾乎無差異 |
| **4. 時間閃爍控制** | 劇烈逐幀閃爍、跳色無法觀看 | 明顯紋理抖動或背景閃動干擾主體 | 主體材質與光影基本穩定，僅背景或細節有輕微閃爍 | 全程畫面平順，僅極細微高頻紋理微動 | 時間一致性極佳，無明顯閃爍 |
| **5. 物理存在穩定性** | 主體消失、分裂成多物或憑空雜物遮擋 | 出現明顯漂移或短暫多餘偽影 | 主體穩定存在於預期位置，無消失或大型增生雜物 | 位置鎖定準確，無明顯偽影 | 位置與存在感完全穩定，無任何偽影 |

---

## 4. Profile 總結與 3 筆獨立 Run Record 模板

```yaml
profile_summary:
  profile_id: "<profile_id>"
  technical_verified: "UNVERIFIED"       # UNVERIFIED | VERIFIED | UNSUPPORTED
  cost_observability: "UNVERIFIED"       # UNVERIFIED | OBSERVABLE_JOB_DELTA | UNAVAILABLE
  visual_quality_status: "UNVERIFIED"    # UNVERIFIED | VERIFIED | UNSUPPORTED (3/3 runs >= 18/25 & min item >= 3)
  video_decode_verified: "UNVERIFIED"    # UNVERIFIED | VERIFIED | UNSUPPORTED
  model_input_verified: "UNVERIFIED"     # UNVERIFIED | VERIFIED | UNSUPPORTED
  depth_ab_test: "UNVERIFIED"            # UNVERIFIED | VERIFIED | UNSUPPORTED
  colab_session_name_recovery_test: "UNVERIFIED"
  runs:
    - run_index: 1
      gpu_name: ""
      vram_total_mib: 0
      model_artifact_hashes: {}
      workflow_artifact_sha256: ""
      resolution_profile: ""
      fps: 24
      frame_count: 81
      vram_load_peak_mib: 0
      vram_infer_peak_mib: 0
      system_ram_peak_mib: 0
      vae_decode_status: "PENDING"
      output_film_manifest_hash: ""
      runtime_stopped_evidence: ""
      cold_start_seconds: 0
      generation_seconds: 0
      actual_cu: null
      visual_review:
        reviewer_id: ""
        reviewed_at: ""
        scores: { integrity: 0, deformation: 0, camera: 0, flicker: 0, stability: 0 }
        total_score: 0
    # run_index: 2 & 3 同上結構獨立填寫
```
