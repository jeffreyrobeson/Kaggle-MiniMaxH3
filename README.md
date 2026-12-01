# Kaggle-MiniMaxH3

MiniMax H3 视频模型在 Kaggle T4×2 免费资源上的四方评测：同一提示词、同一规格（5 秒、608×352、24fps），比较四个候选方案的速度与画质，选出最优。

- 提示词：`An orange tabby cat strolling down a rain-soaked street after the rain, cyberpunk neon lights reflecting on the wet pavement, cinematic atmosphere`
- 规格：5 秒、608×352（16:9，0.2MP）、24fps、124 帧
- 硬件：Kaggle 免费 T4×2（每周 30 小时 GPU 额度，每会话最长 12 小时）
- 评测时间：2026-11-28 至 2026-11-30

## 四个候选

| 候选 | 方案 | 模型 | 步数 | ComfyUI |
|---|---|---|---|---|
| **A**（基线） | 原版 MiniMax-H3 33B + turbo8 | 33B 原版 | turbo8 | 0.30.1 |
| **B** | H3-Tiny 17B 剪枝版 FL2VA INT8 | 17B 剪枝 | 50 | 0.30.1 |
| **C** | H3-Tiny 17B FewStep Ref2VA INT8 + 参考图 | 17B 剪枝 | 6 | 0.30.1 |
| **D** | pi-H3 2 步 DWD 适配器 | INT8 FL2VA + DWD 适配器 | 2 | **0.45.0** |

C 的参考图为 2026-11-27 5 秒版视频的首帧。D 必须用 ComfyUI 0.45.0（piFlow 要求 ≥0.45.0，见 `docs/deployment.md`）。

## 结果总览（2026-12-01 四方完成；A 执行耗时待 tokey 回复）

|  | A | B | C | D（重跑版） |
|---|---|---|---|---|
| 执行耗时 | 待 tokey 回复（11-27 同规格实测约 20–30 分钟） | 2867.74 秒（47 分 47 秒） | 530.3 秒（8 分 50 秒） | **255.1 秒（4 分 15 秒；首版 285.1 秒）** |
| 帧数 / 时长 | 124 帧 / 5.167 秒 | 124 帧 / 5.167 秒 | 124 帧 / 5.167 秒 | 124 帧 / 5.167 秒 |
| 平均亮度 | **64.2（最亮）** | 63.4 | 47.7（最暗） | 42.1（重跑；首版 54.6） |
| 清晰度（梯度均值） | 5.26 | **6.51（最锐）** | 4.92（最柔） | 2.81（重跑；首版 5.29） |
| 动作幅度（帧间变化均值） | 5.84 | 6.22 | 2.89（猫几乎不动） | 8.15（重跑；首版 7.81 含跳帧） |
| 音轨 | AAC 有 | AAC 有 | AAC 有 | AAC 有 |
| 文件大小 / 码率 | 663,484 字节 / 1027 kbps | 572,541 字节 / 887 kbps | 395,613 字节 / 613 kbps | 1,042,911 字节 / 1615 kbps（重跑；首版 1,105,456 字节 / 1711 kbps） |
| 画面缺陷 | 无 | 无 | 无 | 无（重跑已修复；首版首尾 3 帧是儿童涂鸦） |

视频文件：`videos/candidate_A_original_turbo8.mp4`、`videos/candidate_B_tiny_fl2va.mp4`、`videos/candidate_C_tiny_fewstep_ref2va.mp4`、`videos/candidate_D_pi_h3_dwd.mp4`（首版，含涂鸦）、`videos/candidate_D_pi_h3_dwd_rerun.mp4`（重跑，无涂鸦）。

## 结论（四方完成）

- **要画质选 A**：原版 33B + turbo8 基线，最亮（64.2）、全段最稳（62.3–67.2 无波动）、动作自然、无坏帧。
- **要速度选 D（重跑版）**：255.1 秒最快，涂鸦已修好、无坏帧；代价是偏暗（42.1）、偏柔（2.81）。
- **要均衡选 C**：干净、无坏帧、比 B 快 5 倍多；代价是偏暗、偏柔、猫几乎不动。
- **B 最锐但最慢**：清晰度最高（6.51），动作最自然，代价是 47 分 47 秒；只在要最高锐度时选。
- **速度排序**：D（255.1 秒）> C（530.3 秒）> A（约 20–30 分钟）> B（2867.74 秒）。

## 原始信息来源

- MiniMax H3 Kaggle 部署指南（Cyaraon / Eros Labs）：https://mp.weixin.qq.com/s/ygZhCodO1Infld2fTGIq2w
- H3-Tiny 文章（JimmyMo / 产品经理逛世界）：https://mp.weixin.qq.com/s/Ba23HX7BAOldiKm0EjguUQ
- pi-H3 文章（跬步AI之旅）：https://mp.weixin.qq.com/s/NbtCFWi5Ha6Dpb6a13Z2EA
- Qwen3.5-9B 编码器替换文章（源见卓识 / netgod）：https://mp.weixin.qq.com/s/n8A8VXHgWaUGwaGQktl5wg
- H3 Image 印花提取文章（closerAI）：https://aigc.douyoubuy.cn/2026/11/23/422836/
- 底座 Kaggle 笔记本（fork）：https://www.kaggle.com/code/thomashassis/minimax-h3-on-kaggle-t4-2-with-comfyui
- D 候选 Kaggle 笔记本：https://www.kaggle.com/code/giannacathie/candidate-d-pi-h3-dwd/edit
- MiniMax-H3 官方仓库：https://github.com/MiniMax-AI/MiniMax-H3
- MiniMax-H3 权重（Hugging Face）：https://huggingface.co/Comfy-Org/MiniMax-H3
- H3-Tiny 权重（Hugging Face）：https://huggingface.co/H3-Tiny/MiniMax-H3-Tiny-ComfyUI
- pi-H3 适配器（Hugging Face）：https://huggingface.co/Lakonik/pi-H3
- ComfyUI-piFlow 插件：https://github.com/Lakonik/ComfyUI-piFlow
- Qwen3.5-H3 节点：https://github.com/alisson-anjos/ComfyUI-Qwen3.5-H3

## 文档

- `docs/deployment.md` — 四个候选的部署过程（Kaggle 会话、权重下载、ComfyUI 版本、踩过的坑）
- `docs/video-comparison.md` — 视频处理对比的完整测量数据与抽帧结论
- `docs/collaboration.md` — 四个任务如何分工、如何协作（Reason 工作组）
