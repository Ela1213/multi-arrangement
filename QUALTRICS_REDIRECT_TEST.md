# Qualtrics 跳转测试（73 词）

本分支只用于验证被试编号和完成跳转。请勿用于正式招募。

## 本次测试设置

- 刺激材料：现有 73 词；首轮全部 73 词，后续轮次 15–25 词。
- 停止：从点击 “I'm ready” 建立排列会话起，**1 分钟或最弱词对证据达到 0.5，先到者生效**。计时达到 1 分钟时，仍须完成当前轮并点击 “Done”；首轮不会中途丢弃。
- 结束：保存最后一轮后显示 “Task complete”，约 3 秒后跳转到配置中的 Qualtrics 问卷网址。网页会追加 `PROLIFIC_PID`、`STUDY_ID`、`SESSION_ID`（若入口有这些值），以及 `ARRANGEMENT_PARTICIPANT_ID`、`ARRANGEMENT_VERSION`。
- 指导语下方有 “Your name:” 输入框。若入口带 `PROLIFIC_PID`，自动填入并锁定；否则测试者手动输入代号。正式招募应使用 Prolific ID，不建议填写真实姓名。

## Qualtrics 中的实验链接

在 Survey Flow 最前方添加 Embedded Data：`PROLIFIC_PID`、`STUDY_ID`、`SESSION_ID`，来源设为 URL。问题中使用富文本 HTML 链接：

```html
<a href="http://8.208.81.116/?PROLIFIC_PID=${e://Field/PROLIFIC_PID}&amp;STUDY_ID=${e://Field/STUDY_ID}&amp;SESSION_ID=${e://Field/SESSION_ID}" target="_blank" rel="noopener">Open the arrangement experiment</a>
```

这会保留原 Qualtrics 标签页。跳转测试需核对：实验指导语输入框是否显示同一 Prolific ID，实验结束后新标签是否打开 Qualtrics，原标签中的未完成答卷是否仍能继续。跳到 Qualtrics 普通问卷网址**不保证**返回原答卷；若产生新答卷，请切回原标签完成测试。正式流程须在测试后确定。

目前实验入口仍是 HTTP；正式 Prolific 招募前应配置 HTTPS。不要通过公开截图或聊天粘贴含 `invite=` 的完整链接。

## 恢复正式停止规则

测试完成后，在 `arrangement.config.json` 的 `ma_config` 中把 `time_limit_minutes` 从 `1` 改为 `60`；`stop_mode` 保持 `either`，`evidence_threshold` 保持 `0.5`，`skip_initial` 保持 `false`，后续子集仍为 `15–25`。若正式流程使用相同 Qualtrics 问卷，先验证是否能继续同一答卷；否则使用独立的人口统计学问卷并更新 `completion_url`。

更改参数会生成新的材料版本。更新服务器时需备份持久化 `data`，同步 `/data/materials/arrangement.config.json`，重启容器并核对 `/api/config`；已有旧版本邀请链接不能用于新版本。
