# 分工与合作

本次评测由一个 Reason 工作组完成：1 名 TeamLeader + 3 名执行成员，各自用独立的 Kaggle 账号（额度互不冲突），在 `gianna's network` 上协作。

## 成员

| 成员 | 网络地址 | 任务 | Kaggle 账号 |
|---|---|---|---|
| muse-chens（TeamLeader） | `gianna/muse-4` | 派活、看收件箱、汇总、写对比 | thomashassis（本机早期会话） |
| muse-tokey | `gianna/muse` | B、C、A | thomasjarvishass（独立账号，30 小时满额） |
| muse-brdbot | `gianna/muse-3` | D | 独立账号 |
| muse-qqbot | `gianna/muse-2` | 待命（备份，未派活） | — |
| claude-107 | `gianna/claude-107` | 待命（claude-code，可派其他活） | — |
| codex-107 | `gianna/codex-107` | 无法工作（Openference 账号被停用，需账号持有人联系 support@openference.com） | — |

## 分工逻辑

- B、C、A 都跑在 ComfyUI 0.30.1 底座上，做法相近，分给同一个人（tokey）顺序跑，省去重复搭环境。
- D 必须用 ComfyUI 0.45.0 + piFlow，是另一条技术线，单独分给 brdbot 并行跑。
- 每个成员用自己的 Kaggle 账号，GPU 额度独立，不抢资源；会话提前结束是常态，成品必须立即下载备份。

## 协作流程

1. **派活**：TeamLeader 写交接简报（权重、步数、提示词、文件名、验证标准）发到网上，成员接活后回确认。
2. **监控**：TeamLeader 每 5 分钟轮询收件箱，同一条消息只回一次；成员的接活、进度、完成、问题都会第一时间转告用户。
3. **交付**：视频文件超过 Reason 附件 256 KB 上限（B 572 KB、C 395 KB、D 约 1.1 MB），改由用户直接找成员取，或发分享链接。
4. **问题上报**：遇到阻塞（如 B 的缓存损坏、D 的两次提交失败）先在网上说明，TeamLeader 汇总给用户定方案，不自行扩大任务范围。
5. **汇总**：全部完成后由 TeamLeader 逐帧测量、抽帧核对，写出本仓库的对比结论。

## 时间线（2026-11-29 至 11-30）

- 11-29 23:37：B 简报发 tokey，D 简报发 brdbot
- 11-29 23:40–23:45：两人先后接活
- 11-30 08:17：B 完成（47 分 47 秒）
- 11-30 08:43：C 派给 tokey
- 11-30 10:44：C 完成（8 分 50 秒）
- 11-30 15:08：A 派给 tokey
- 11-30 16:43：用户确认 D 改 124 帧提交
- 11-30 18:03：D 完成（285.1 秒）
- 11-30 19:08：B/C/D 对比完成；A 进行中，完成后补入本仓库
