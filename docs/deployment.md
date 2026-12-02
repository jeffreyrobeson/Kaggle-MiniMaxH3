# 部署过程

四个候选都在 Kaggle 免费 T4×2 上跑，共用同一套底座：ComfyUI + MiniMax H3 权重，权重每次重建会话都要重新下载（约 39.55 GB，约 4 分钟）。

## 底座

- Kaggle 笔记本：`thomashassis/minimax-h3-on-kaggle-t4-2-with-comfyui`（fork 自 fancxzi 的公开笔记本）
- GPU：2× Tesla T4；每周额度 30 小时，每周六 08:00（北京时间）重置；每会话最长 12 小时
- ComfyUI：A/B/C 用 0.30.1；D 用 **0.45.0**（见下）
- 权重来源：`Comfy-Org/MiniMax-H3`（公开，无需 HF token）；H3-Tiny 来自 `H3-Tiny/MiniMax-H3-Tiny-ComfyUI`；pi-H3 适配器来自 `Lakonik/pi-H3`
- 关键教训：**必须用 fp16 视频 VAE**。int8 视频 VAE 解出来是全黑帧（2026-11-26/27 实测）。D 的 DWD 路线例外：它直接预测像素、跳过视频 VAE 解码，所以不受 int8 VAE 黑帧影响。

## A — 原版 33B + turbo8（基线）

- 部署：fork 笔记本直接跑，cell ① 把 ngrok 换成 cloudflared（ngrok 要 token），ComfyUI 0.30.1。
- 权重：原版 FL2VA 剪枝 INT8（约 21 GB）、int8 文本编码器（约 27 GB）、fp16 视频 VAE（约 5.2 GB）、fp32 音频 VAE（约 0.6 GB）、turbo LoRA（约 2 GB）。
- 参考成绩（2026-11-27 同提示词 5 秒版）：124 帧、5.167 秒，生成约 20–30 分钟。**本次评测的 A 已完成：执行 706.4 秒，124 帧 / 5.167 秒，亮度 64.2（最亮最稳），清晰度 5.26，动作 5.84，首/中/末帧干净，见 `docs/video-comparison.md`。**

## B — H3-Tiny 17B FL2VA INT8，50 步

- 部署：同一底座（ComfyUI 0.30.1），换 DiT 为 H3-Tiny 17B 剪枝版 INT8（18.1 GB），stock 节点即可；不要加 turbo LoRA（官方明确 turbo LoRA 未在剪枝版上测试过）。
- 踩过的坑（2026-11-28/29，本机四次会话）：
  - 提交 JSON 字段缺失 11 项（9 个节点）导致 HTTP 400，后补齐；
  - HF 下载缓存损坏（Errno 117）导致 UNETLoader 从节点列表消失，重启 ComfyUI 修不好，只能重开会话；
  - 会话会无故提前结束（共 7 次），成品必须立即下载备份。
- 最终由 muse-tokey 在自己的 Kaggle 账号上跑通：提交 07:30，完成 08:17:50。

## C — H3-Tiny 17B FewStep Ref2VA INT8，6 步 + 参考图

- 部署：同 B 的底座，换 FewStep 版 DiT（18.1 GB），6 步；**必须装 H3-Tiny 专用节点**（把仓库的 `comfyui/` 文件夹链接进 `custom_nodes/`，用 H3-Tiny Few-Step Loader + Few-Step Sigmas 节点进 `SamplerCustomAdvanced`，euler）。
- 参考图：2026-11-27 5 秒版视频的首帧（`cat_ref_frame0.png`），生成前先下载到会话。
- 由 muse-tokey 跑通：提交 10:25:07，完成 10:33:58。注意 tokey 的 Kaggle 会话在 10:41 自行停止，视频已保存在其本机。

## D — pi-H3 2 步 DWD 适配器

- 部署：**必须新建会话，ComfyUI 精确锁定 0.45.0**。piFlow 要求 ComfyUI ≥ 0.45.0，0.30.1 的笔记本上 piFlow 直接 IMPORT FAILED；另有报告称 0.46 下 piFlow 只出噪点，故锁定 0.45.0，不升最新。
- 权重（5 个文件，共约 39.4 GB）：INT8 FL2VA（21.0 GB）、NVFP4 编码器（15.7 GB）、int8 视频 VAE（2.81 GB，仅作输入编码）、fp32 音频 VAE（605 MB）、DWD 适配器（2.19 GB，放 `models/loras/`）。单 GPU 0，`--lowvram --force-fp16`，匿名下载无需 token。
- 踩过的坑：Cell 3 两次提交失败——第一次是提示词帧数 120 帧与评测标准 124 帧不一致（经用户确认改成 124 帧提交）；第二次是 HTTP 400 校验错误（节点 17 占位 LoRA、节点 45 适配器未下载、节点 8/23/24 widgets_values 错位），按已批准方案逐项修好后提交成功。
- 由 muse-brdbot 跑通：提交 17:58:19，完成 18:03:04。注意：适配器不在 Cell 1 的权重列表里，会话重启后须重新下载。
- 缺陷已修复并重跑验证：首版首尾 3 帧的儿童涂鸦，是因为两个 LoadImage 节点加载了 ComfyUI 自带的 example.png；修复为：① 用上一版视频的 frame 1 作输入图替换涂鸦图，② 转换代码跳过 Bypass 节点，③ scheduler 越界值修正。重跑版 255.1 秒，首尾帧已干净。但 Kaggle 曾报 `Failed to save draft`，三个修复单元格一度没保存进草稿，后已重做并确认 `Draft saved`。
- **图生视频测试（2026-12-02）**：新开 Kaggle 会话（ComfyUI 0.45.0），用修好后的工作流，输入图为 D 重跑视频的 frame 1 作首帧；提交 04:09:42，完成 04:14:43，执行 300.1 秒，124 帧 / 5.167 秒，608×352，首/中/尾帧自查均为橘猫、无涂鸦。途中两次 400 提交失败已查明：00:27 为 `missing_node_type`（子图 UUID 不是有效节点类型）；新会话首次为 `prompt_outputs_failed_validation`（ComfyMathExpression 的 values 不被接受），用字面值绕过并删除悬空引用后，22 个节点提交成功；4 步适配器已确认在磁盘上，不是 400 的原因。
- 未确认：255.1 秒重跑版到底用 frame 1 还是纯文本输入，笔记本记录中查不到，已记为无法查证；本次图生测试明确用 frame 1 作首帧。
