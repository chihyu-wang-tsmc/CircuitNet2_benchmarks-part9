# CircuitNet2_benchmarks-part9（CircuitNet 2.0 子集，第 9／11 個）

這個 repo 放：時序特徵 Vortex-small 的第 4 段（`part30`–`part39`）；時序特徵共 6 段，在 part6～part11。

CircuitNet 2.0 子集分成 11 個 repo，每個約 0.5 GB，給有大小限制的鏡像工具下載。要用某個檔案，放它的 repo 都要下載，對照表在下面。總索引在 [eda-benchmarks](https://github.com/chihyu-wang-tsmc/eda-benchmarks)。

## 來源

Hugging Face [CircuitNet/CircuitNet](https://huggingface.co/datasets/CircuitNet/CircuitNet)，revision `df74f33e302f927bf0548dc0d7936ca43b634f2a`（2026-02-24）。程式碼和說明在 [circuitnet/CircuitNet](https://github.com/circuitnet/CircuitNet) 和[官網](https://circuitnet.github.io/)。2026-12-07 下載，從原始 69 個檔案（568,106,918,247 bytes）收錄 10 個，共 5,541,189,365 bytes。每個檔案都和 Hugging Face 記錄的雜湊值核對過，內容沒有修改。

授權：BSD-3-Clause（資料集卡片和 GitHub repo 標示）。`LICENSE` 是 circuitnet/CircuitNet 授權檔的原文。

CircuitNet 2.0 是 ICLR 2024 論文 [CircuitNet 2.0: An Advanced Dataset for Promoting Machine Learning Innovations in Realistic Chip Design Environment](https://openreview.net/forum?id=nMFSUjxMIl) 的資料集，官方名稱是 CircuitNet-N14。資料用商用 EDA 工具和 14nm FinFET 製程產生，涵蓋 8 個設計：RISC-V 的 RISCY、RISCY-FPU、zero-riscy、openc910，GPU 的 Vortex-small／Vortex-large，AI 加速器的 nvdla-small／nvdla-large。官網列出的支援任務是壅塞、IR drop、net delay 預測，DRC 預測還不支援。

## 收錄範圍

四類特徵各只收最小的設計 Vortex-small。它有 96 組流程參數，每組一個佈局樣本，檔名就是參數組合，例如 `Vortex-small_freq_200_mp_1_fpu_50_fpa_1.0_p_1_fi_ap.npz`。另外收錄所有設計共用的原始資料和 graph 資訊。路徑都在 `CircuitNet-N14/` 底下：

| 檔案 | 內容 | 大小（bytes） | 放在 |
|---|---|---|---|
| `raw_data/N14.lef` | 14nm 製程 LEF | 3,466,406 | part1 |
| `raw_data/rtls.tar.gz` | 8 個設計的 RTL | 8,487,705 | part1 |
| `raw_data/netlist.tar.gz` | 8 個設計的合成 netlist，共 19 個（`<設計>_2.v`、`_5.v`，RISC-V 三個另有 `_20.v`） | 148,311,967 | part1 |
| `graph_features/graph_information.tar.gz` | 這 19 個 netlist 的 graph 屬性（net、node、pin 三種 `.npy`） | 364,749,722 | part1 |
| `routability_features/Vortex-small.tar.gz` | 特徵：macro_region、cell_density、5 種 RUDY。標籤：early global routing 和 global routing 的壅塞圖（overflow／utilization，水平／垂直），以及 DRC 違規圖（全部、依規則分類） | 426,959,386 | part2 |
| `graph_features/Vortex-small.tar.gz` | Vortex-small 兩個 netlist 的 graph 屬性，以及 96 個樣本的 instance 擺放位置（gcell 和 micron 兩種座標） | 503,342,055 | part3 |
| `IR_drop_features/Vortex-small.tar.gz` | 特徵：power_i、power_s、power_sca、power_all、power_t。標籤：IR drop 圖 | 1,001,717,964 | part4、part5 |
| `timing_features/Vortex-small.tar.gz` | pin 位置，以及 place、cts、route 三個階段的 node 和 net edge | 3,084,153,830 | part6～part11 |
| `timing_features/README.md` | 原始的解壓說明 | 271 | part6 |

官網說 14nm 版還不支援 DRC 預測，但 Vortex-small 的 routability 壓縮檔裡確實有 DRC 違規圖。

超過 49 MiB 的檔案切成 49 MiB 的分割檔（`檔名.part00`、`.part01`……）。每個 repo 另外都有：

- `HF_README.md`：原始資料集卡片。
- `LICENSE`：BSD-3-Clause 原文。
- `MANIFEST.tsv`：Hugging Face 上全部 69 個檔案的路徑、大小、SHA-256、核對方式和存放位置。`lfs-verified`、`git-oid-verified` 表示下載時核對過；`not-downloaded` 表示沒收錄，SHA-256 是 Hugging Face 的 LFS 紀錄。`stored_as` 的 `part4:00-09` 表示 part4 放 `part00`–`part09`。
- `SHA256SUMS`：合併後各檔案的 SHA-256。

## 沒有收錄

其他 7 個設計的四類特徵（約 329.3 GB）和全部 DEF（約 233.3 GB），共約 562.6 GB。需要時照 `MANIFEST.tsv` 的路徑從 Hugging Face 下載，再用裡面的 SHA-256 核對。Hugging Face 的 `.gitattributes`（只是 LFS 設定）也沒收。

## 各 repo 內容

| Repo | 內容 | 大小 |
|---|---|---|
| [part1](https://github.com/chihyu-wang-tsmc/CircuitNet2_benchmarks-part1) | raw_data（LEF、RTL、netlist）、graph_information | 約 525 MB |
| [part2](https://github.com/chihyu-wang-tsmc/CircuitNet2_benchmarks-part2) | 壅塞特徵 Vortex-small | 約 427 MB |
| [part3](https://github.com/chihyu-wang-tsmc/CircuitNet2_benchmarks-part3) | graph 特徵 Vortex-small | 約 503 MB |
| [part4](https://github.com/chihyu-wang-tsmc/CircuitNet2_benchmarks-part4) | IR drop 特徵 Vortex-small，`part00`–`part09` | 約 514 MB |
| [part5](https://github.com/chihyu-wang-tsmc/CircuitNet2_benchmarks-part5) | IR drop 特徵 Vortex-small，`part10`–`part19` | 約 488 MB |
| [part6](https://github.com/chihyu-wang-tsmc/CircuitNet2_benchmarks-part6) | 時序特徵 Vortex-small，`part00`–`part09`，加原始解壓說明 | 約 514 MB |
| [part7](https://github.com/chihyu-wang-tsmc/CircuitNet2_benchmarks-part7) | 時序特徵 Vortex-small，`part10`–`part19` | 約 514 MB |
| [part8](https://github.com/chihyu-wang-tsmc/CircuitNet2_benchmarks-part8) | 時序特徵 Vortex-small，`part20`–`part29` | 約 514 MB |
| [part9](https://github.com/chihyu-wang-tsmc/CircuitNet2_benchmarks-part9) | 時序特徵 Vortex-small，`part30`–`part39` | 約 514 MB |
| [part10](https://github.com/chihyu-wang-tsmc/CircuitNet2_benchmarks-part10) | 時序特徵 Vortex-small，`part40`–`part49` | 約 514 MB |
| [part11](https://github.com/chihyu-wang-tsmc/CircuitNet2_benchmarks-part11) | 時序特徵 Vortex-small，`part50`–`part60` | 約 515 MB |

## 還原

全部 11 個都下載時，疊到同一個資料夾再合併分割檔：

```bash
for i in $(seq 1 11); do git clone --depth 1 https://github.com/chihyu-wang-tsmc/CircuitNet2_benchmarks-part$i.git; done
mkdir -p CircuitNet2
for i in $(seq 1 11); do cp -r CircuitNet2_benchmarks-part$i/CircuitNet-N14 CircuitNet2/; done
cp CircuitNet2_benchmarks-part1/{HF_README.md,LICENSE,MANIFEST.tsv,SHA256SUMS} CircuitNet2/
cd CircuitNet2
for p in $(find CircuitNet-N14 -name '*.part00'); do f=${p%.part00}; cat "$f".part?? > "$f" && rm "$f".part??; done
sha256sum -c SHA256SUMS
```

只要其中一類時，只下載放它的 repo。例如只要 IR drop：

```bash
git clone --depth 1 https://github.com/chihyu-wang-tsmc/CircuitNet2_benchmarks-part4.git
git clone --depth 1 https://github.com/chihyu-wang-tsmc/CircuitNet2_benchmarks-part5.git
cat CircuitNet2_benchmarks-part4/CircuitNet-N14/IR_drop_features/Vortex-small.tar.gz.part* \
    CircuitNet2_benchmarks-part5/CircuitNet-N14/IR_drop_features/Vortex-small.tar.gz.part* > Vortex-small.tar.gz
sha256sum Vortex-small.tar.gz   # 對照 SHA256SUMS 裡 IR_drop_features 那一行
tar -xzf Vortex-small.tar.gz
```

四類特徵解開後是 `Vortex-small/` 底下的 `.npz`／`.npy` 檔，讀法見 CircuitNet 官網的 tutorial。
