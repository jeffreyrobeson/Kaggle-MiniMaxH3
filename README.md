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

## 结果总览（截至 2026-11-30，A 待补充）

|  | A | B | C | D |
|---|---|---|---|---|
| 执行耗时 | 待补充 | 2867.74 秒（47 分 47 秒） | 530.3 秒（8 分 50 秒） | **285.1 秒（4 分 45 秒）** |
| 帧数 / 时长 | 待补充 | 124 帧 / 5.167 秒 | 124 帧 / 5.167 秒 | 124 帧 / 5.167 秒 |
| 平均亮度 | 待补充 | 63.4（最亮） | 47.7（最暗） | 54.6 |
| 清晰度（梯度均值） | 待补充 | 6.51（最锐） | 4.92（最柔） | 5.29 |
| 动作幅度（帧间变化均值） | 待补充 | 6.22 | 2.89（猫几乎不动） | 7.81（含跳帧，见下） |
| 音轨 | 待补充 | AAC 有 | AAC 有 | AAC 有 |
| 文件大小 / 码率 | 待补充 | 572,541 字节 / 887 kbps | 395,613 字节 / 613 kbps | 1,105,456 字节 / 1711 kbps |
| 画面缺陷 | 待补充 | 无 | 无 | ⚠️ **首尾 3 帧异常**：第 0 帧和第 122、123 帧是一幅儿童涂鸦（黄发女孩粉裙），不是猫；中间 121 帧正常 |

视频文件：`videos/candidate_B_tiny_fl2va.mp4`、`videos/candidate_C_tiny_fewstep_ref2va.mp4`、`videos/candidate_D_pi_h3_dwd.mp4`（A 的视频待补充）。

## 结论（A 未出前）

- **速度**：D > C > B。D 约为 B 的 1/10，C 约为 B 的 1/5。
- **画质最干净**：B（最亮、最锐、动作最自然、无坏帧）。
- **均衡**：C（干净、无坏帧、比 B 快 5 倍多，但偏暗、偏柔、猫几乎不动）。
- **D 最快，但暂不合格**：中间帧画质好、猫脸清晰，但首尾 3 帧是涂鸦，须先修边界帧问题（或剪掉首尾帧）才能采用。

## 文档

- `docs/deployment.md` — 四个候选的部署过程（Kaggle 会话、权重下载、ComfyUI 版本、踩过的坑）
- `docs/video-comparison.md` — 视频处理对比的完整测量数据与抽帧结论
- `docs/collaboration.md` — 四个任务如何分工、如何协作（Reason 工作组）
