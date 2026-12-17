# 警卫行为检测与视频巡检笔记

这是一套可在内部测试 PC 上执行的验证方法。先看单路能否稳定取得清晰、新鲜的画面，再决定是否值得增加并发或训练模型。文中的频率、并发档位都是试验起点，尚无现场实测结论。

| 想解决的问题 | 从哪里开始 |
| --- | --- |
| 低清画面能否用于持续空岗、疑似睡岗提醒？ | [第一部分 · 检测与评估](01-detection.md) |
| RTSP 单图巡检偶发花屏、残帧或连接失败，怎样定位？ | [第二部分 · 单图巡检排查](02-rtsp.md) |
| 怎样记下每轮只改了什么、效果怎么样？ | [空白测试记录表](03-records.md)，仅在内部另存后填写 |

如果单路已经常出现旧图或残帧，先读第二部分。画面有效性未确认时，模型漏报与取图失败很难区分。

## 首次获取

仅在允许访问 GitHub 且已获该私有仓库读取权限的环境操作。使用获准的身份验证方式，不在地址、命令或文档中写入令牌或密码。遇到访问限制请停止，按内部流程处理。

在 GitHub 仓库页选择 **Code → HTTPS**，复制不含凭据的克隆地址。在希望存放资料的父目录选择下面一组命令，出现提示后粘贴地址并回车。已有 `GuardVisionNotes` 克隆时，请直接看“以后更新”。

### Linux shell

```sh
printf '请粘贴仓库的 HTTPS 克隆地址并回车 ' &&
  IFS= read -r repo_url &&
  git clone --single-branch --branch main "$repo_url" GuardVisionNotes &&
  cd GuardVisionNotes &&
  git log -1 --oneline
```

### Windows PowerShell

```powershell
$repoUrl = Read-Host "请粘贴仓库的 HTTPS 克隆地址"
git clone --single-branch --branch main $repoUrl GuardVisionNotes
Set-Location -LiteralPath .\GuardVisionNotes
git log -1 --oneline
```

## 以后更新

Linux shell 和 Windows PowerShell 通用。在已有的 `GuardVisionNotes` 目录内用 `git status --short` 检查本地改动。无输出时执行以下命令。

```sh
git pull --ff-only
git log -1 --oneline
```

[`--ff-only`](https://git-scm.com/docs/git-pull) 只允许分支直接前进。若有本地改动或分支分叉，请停下核对，保留原文件，避免强制覆盖。可用首行提交号核对资料版本。

## 内部使用边界

- 此处仅分发通用笔记。公司端只读拉取，不在这里提交、推送或同步内部内容。
- 把空表复制到仓库以外、符合内部规定的位置再填写。截图、地址、凭据、日志、样本、测试结果均留在内部。`.gitignore` 无法保护已跟踪文件中的新增内容。
- 需要讨论时，只口述获准分享的概括现象。通用建议更新后再拉取，无需回传文件。
