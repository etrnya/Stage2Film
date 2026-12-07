# ⚖️ Stage2Film 第三方元件、工具與模型授權盤點 (THIRD_PARTY_NOTICES)

> **版本**：`v1.0.0`（`M0-A Architecture Freeze`，收斂自 `v1.0.6-draft` 六輪覆審基線）  
> **治理狀態**：`FROZEN_CONTRACT (M0-A)`（結構與上游公開條款核對已凍結；精確 commit、pip 依賴與權重 SHA-256 將於 `M0-P0` 鎖定並於 `M0-B` 升格 `VALIDATED`）  
> **法律免責聲明**：本文件為工程與合規治理盤點草稿，**不構成正式法律意見**；亦不可僅因上游倉庫標示特定開源授權，即推定所有衍生權重、第三方節點或執行環境已完成合規。  
> **核心授權邊界**：**`Stage2Film` 主套件原始碼採 `Apache-2.0`**（作者：`etrnya`）。**「可以呼叫某引擎或模型」不等於「可以打包或再散布該引擎或模型權重」**。

---

## 0. Blender Python API (`bpy`) 授權隔離規則（`R3-P0-08`）

依 [Blender 官方授權 FAQ](https://www.blender.org/support/faq/)：在 Blender 外部僅產生資料供 Blender 讀取的程式可自選授權，但**使用 Blender Python API (`bpy`) 之腳本若對外分享／發布，須遵守 GNU GPL 條款**。為維持清晰合規邊界，本專案明訂：
1. **`Stage2Film` 主套件（`src/stage2film/` 之 Domain / Application / Infrastructure / CLI / MCP / Web UI，採 `Apache-2.0`）嚴禁直接 `import bpy`**。
2. 所有使用 `bpy` 的場景建構腳本獨立置於專屬目錄 `blender_builder/`，並**明確標示為 `GNU GPL-3.0`**，僅透過獨立外部子程序呼叫，與主套件之間僅交換純 JSON (`ShotSpec`) 與輸出媒體檔案。
3. **審慎輸出權利政策（`R4-P1-08`）**：Blender Builder 與主套件採獨立程式及程序邊界，分別管理授權；輸出資產之權利與使用限制依其來源、內容及適用法律個別判定，不因 Builder 腳本授權而自動推定。

---

## 1. L1 — 官方模型權重盤點表（`R3-P0-10`, `R3-P0-11`）

> ⚠️ `Stage2Film` 不寄存、不打包、不再散布任何模型權重；下列每一項 `ModelArtifact`（含 Diffusion、Text Encoder、VAE、LoRA）須各自獨立核對授權，不得因主模型為 Apache-2.0 而一概套用。

| 模型 / 元件名稱 | 官方來源 URL | 固定修訂版 | 權重檔與 SHA-256 | 授權名稱與原文位置 | 商業使用限制 | 再散布 / 重打包限制 | Attribution / 標示要求 | 額外條款 / 注意事項 | Stage2Film 處置邊界 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Wan 2.1 / Wan-VACE 14B**（Diffusion 主模型） | `https://huggingface.co/Wan-AI/Wan2.1-VACE-14B` | `TBD_M0_P0_REV` | `TBD_M0_P0_SHA256` | **Apache-2.0**（官方 HF 倉庫 `LICENSE`） | 依 Apache-2.0 允許 | 依 Apache-2.0；本專案不代散布 | 保留上游版權與 NOTICE | 須單獨核對搭配之 Text Encoder / VAE 授權 | **不打包、不散布**；僅於 Profile 記錄 SHA-256 |
| **Wan 2.1 / Wan-VACE 1.3B**（Diffusion 輕量模型） | `https://huggingface.co/Wan-AI/Wan2.1-VACE-1.3B` | `TBD_M0_P0_REV` | `TBD_M0_P0_SHA256` | **Apache-2.0**（官方 HF 倉庫 `LICENSE`） | 依 Apache-2.0 允許 | 依 Apache-2.0；本專案不代散布 | 保留上游版權與 NOTICE | 同上 | **不打包、不散布** |
| **Wan 配套 Text Encoder / VAE** | `TBD_M0_P0_UPSTREAM` | `TBD_M0_P0_REV` | `TBD_M0_P0_SHA256` | `TBD_M0_P0_LICENSE`（**獨立核對，不直接推定為 Apache-2.0**） | 待 M0-P0 逐檔核對 | 待 M0-P0 逐檔核對 | 待 M0-P0 逐檔核對 | 每一輔助權重檔均須獨立建檔 | **不打包、不散布** |
| **HunyuanVideo (13B)**（選配） | `https://github.com/Tencent-Hunyuan/HunyuanVideo` | `TBD_M0_P0_REV` | `TBD_M0_P0_SHA256` | **Tencent Hunyuan Community License**（[LICENSE.txt](https://github.com/Tencent-Hunyuan/HunyuanVideo/blob/main/LICENSE.txt)，**非標準 OSI 開源授權**） | **MAU 門檻 > 1 億**須另洽商業授權；**地域排除 EU、英國、南韓** | 第三方散布須完整保留原授權與 Notice 並遵守衍生限制 | 「Powered by Tencent Hunyuan」為條款之**鼓勵性標示**（非一律強制），但散布仍須遵守授權與 Notice 義務 | 商用前須由法務／使用者詳閱官方全文 | **不打包、不散布、不預設下載**；僅列 A100 80GB 選配 |
| **Hunyuan3D 2.0**（P2 選配；2.1 等版本須另立專列） | `https://github.com/Tencent-Hunyuan/Hunyuan3D-2` | `TBD_P2` | `TBD_P2` | **Tencent Hunyuan 3D 2.0 Community License**（[LICENSE.txt](https://github.com/Tencent-Hunyuan/Hunyuan3D-2/blob/main/LICENSE.txt)，**非標準 OSI 開源授權**） | **MAU 門檻 > 100 萬**須另洽商業授權；**地域排除 EU、英國、南韓** | 受 Tencent 客製社群條款限制，禁止違規再散布 | 依上游條款標示並保留原授權文件 | **門檻與 HunyuanVideo 不同**；2.1 以上版本不得混用本列，須獨立核對 | **不打包、不散布、不預設下載**；P2 階段另行審查 |

---

## 2. L2 — 衍生與量化權重盤點表（`R3-P0-11`）

凡於 `M0-P0` / `M2` 採用非官方原始檔之 FP8 / GGUF / 轉換權重，必須於下表逐筆登記，不得僅填主模型授權：

| 衍生權重名稱 | 原始上游模型 | 轉換來源 URL | 轉換工具 / 方法 | 衍生授權與原始授權義務 | 檔名與 SHA-256 | Stage2Film 處置邊界 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `TBD_M0_P0_QUANTIZED_WAN14B` | Wan 2.1 VACE 14B | `TBD_M0_P0` | `TBD_M0_P0`（如 FP8 / GGUF） | 須同時滿足原模型授權與轉換發布者條款 | `TBD_M0_P0_SHA256` | **不打包、不散布**；僅驗證下載後 SHA-256 |
| `TBD_M0_P0_QUANTIZED_WAN1_3B` | Wan 2.1 VACE 1.3B | `TBD_M0_P0` | `TBD_M0_P0` | 同上 | `TBD_M0_P0_SHA256` | **不打包、不散布** |

---

## 3. L3 — 執行環境、引擎、Custom Nodes 與依賴盤點表（`R3-P0-11`）

| 元件名稱 | 官方來源 URL | 固定版本 / Commit | 授權名稱與原文位置 | 商業使用限制 | 再散布 / 重打包限制 | Attribution 要求 | 額外條款 / 注意事項 | Stage2Film 處置邊界 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Blender** | `https://www.blender.org` | `4.x` (`TBD_M0_P0`) | **GNU GPL v3.0**（[FAQ](https://www.blender.org/support/faq/)） | 允許商用 | 修改/打包本體須遵循 GPLv3 | 保留原版權 | `bpy` 腳本獨立置於 `blender_builder/` 標示 `GPL-3.0` | **僅獨立子程序呼叫**（不打包、不散布） |
| **ComfyUI** | `https://github.com/comfy-org/ComfyUI` | `TBD_M0_P0_COMMIT` | **GNU GPL v3.0**（[LICENSE](https://github.com/comfy-org/ComfyUI/blob/master/LICENSE)） | 允許商用 | 再散布本體須遵循 GPLv3 | 保留原版權與授權 | 須於 `WorkflowArtifact` 鎖定 commit | **僅透過 HTTP/WS API 呼叫**（不打包、不散布） |
| **FFmpeg** | `https://ffmpeg.org` | 系統版本 (`TBD_M0_P0`) | **LGPL v2.1+**（部分可選編碼器如 `libx264` 為 **GPL**，見 [legal.html](https://ffmpeg.org/legal.html)） | 允許商用 | 含 GPL 編碼器不可閉源靜態打包 | 依授權保留宣告 | `s2f doctor` 偵測本機執行檔 | **僅獨立 CLI 子程序呼叫**（不打包、不散布） |
| **google-colab-cli** | `https://github.com/googlecolab/google-colab-cli` | `TBD_M0_P0_VER` | **Apache-2.0**（[LICENSE](https://github.com/googlecolab/google-colab-cli/blob/main/LICENSE)） | 允許商用，須遵守 Google Colab 條款 | Apache-2.0 允許 | 保留 NOTICE / LICENSE | 僅用官方 OAuth，禁逆向 Cookie | **外部 CLI 呼叫**（不重打包） |
| **ComfyUI Custom Nodes** | `TBD_M0_P0_WHITELIST` | `TBD_M0_P0_COMMIT` + pinned pip deps | **逐項核驗** | 逐項核驗 | 逐項核驗 | 逐項核驗 | 鎖定 40 字元 Commit + 依賴套件版本 | **僅白名單參照**（不內嵌、不散布） |
| **Python / PyTorch / Transformers / Diffusers 等執行依賴** | 各官方 PyPI 套件 | `TBD_M0_P0_PINNED` | **BSD-3 / Apache-2.0 / MIT 等** | 依各套件條款 | 依各套件條款 | 依各套件條款 | **M5 發布前須產出 CycloneDX SBOM** 對應每次執行依賴 | 核心維持零重型依賴；雲端/渲染環境由 `WorkflowArtifact` 鎖定 |
