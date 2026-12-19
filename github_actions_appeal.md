# GitHub Actions 解封申诉材料

## 提交入口

https://support.github.com/contact

表单选择路径建议：
- Contact GitHub Support → General / Actions → "I need help with GitHub Actions on my account"

申诉时请附：
- GitHub 用户名：zboku222
- 涉及的仓库：https://github.com/zboku222/docker_image_pusher
- 完整错误提示："GitHub Actions is currently disabled for this repository. Please reach out to GitHub Support for assistance."

---

## 英文申诉信（推荐，直接复制）

**Subject:** Request to restore GitHub Actions for repository zboku222/docker_image_pusher

Dear GitHub Support Team,

I am writing to request the restoration of GitHub Actions for my repository `zboku222/docker_image_pusher` (https://github.com/zboku222/docker_image_pusher).

**Background:**
This repository is a fork of an open-source project (tech-shrimp/docker_image_pusher). Its only purpose is to help me and other users in mainland China mirror publicly available open-source container images — such as `ghcr.io/immich-app/immich-server` — into a private container registry, because direct access to GitHub Container Registry from mainland China is unreliable. The workflow simply runs `docker pull` on public images and `docker push` to my own private registry. The images involved are small, open-source, and used only for personal, non-commercial, self-hosted deployments.

**Issue:**
Recently, when I pushed a commit to update the image list, I found the following message: "GitHub Actions is currently disabled for this repository. Please reach out to GitHub Support for assistance." I have not received any prior warning or explanation, and I am unaware of any policy violation.

**My commitment:**
- I confirm I was not aware of any misuse and did not intend to violate any GitHub policy.
- I will strictly limit workflow runs to mirroring public open-source images for personal use and avoid frequent or repeated automated runs.
- I will not use Actions for cryptocurrency mining, spam, or any activity that consumes excessive resources.
- I have reviewed GitHub's Terms of Service and Acceptable Use Policies and will comply fully going forward.

Could you please help me understand what triggered the restriction and restore Actions for this repository? If there is a specific action I need to take, please let me know and I will address it immediately.

Thank you for your time and assistance.

Best regards,
linzhi (GitHub: zboku222)

---

## 中文申诉信（备用）

**主题：** 申请恢复仓库 zboku222/docker_image_pusher 的 GitHub Actions 权限

尊敬的 GitHub 支持团队：

我写信申请恢复我仓库 `zboku222/docker_image_pusher`（https://github.com/zboku222/docker_image_pusher）的 GitHub Actions 权限。

**背景：**
该仓库是开源项目 tech-shrimp/docker_image_pusher 的 fork，唯一用途是帮助我和中国大陆的其他用户把公开的开源容器镜像（例如 `ghcr.io/immich-app/immich-server`）转存到私有镜像仓库，因为在中国大陆无法稳定访问 GitHub Container Registry。工作流仅对公开镜像执行 `docker pull`，再 `docker push` 到我自己的私有仓库。涉及的镜像均为开源、体积有限，仅用于个人非商业的自托管部署。

**问题：**
近期我在推送提交以更新镜像清单时，发现如下提示："GitHub Actions is currently disabled for this repository. Please reach out to GitHub Support for assistance." 在此之前我没有收到任何警告或说明，也不清楚存在任何违反政策的行为。

**我的承诺：**
- 我确认并不知晓任何滥用行为，也无意向违反 GitHub 的任何政策。
- 我将严格把工作流限制在个人使用的公开开源镜像转存范围内，避免频繁或重复的自动化运行。
- 我不会将 Actions 用于加密货币挖矿、垃圾信息或其他消耗过量资源的活动。
- 我已阅读 GitHub 的服务条款和可接受使用政策，今后将完全遵守。

能否请你们帮助我了解是什么触发了限制，并恢复该仓库的 Actions 权限？如果有我需要采取的具体措施，请告知，我会立即处理。

感谢你们的时间和帮助。

此致
敬礼
linzhi（GitHub：zboku222）

---

## 提高通过率的建议

1. **语气诚恳、不指责**：不要说"你们误封了"，用"I am unaware of any violation"这类表述。
2. **说明用途正当**：强调是开源镜像、个人使用、非商业、非挖矿。
3. **主动承诺整改**：明确列出今后会怎么规范使用。
4. **只提交一次**：反复提交同一申诉可能降低处理优先级，等待回复（通常几个工作日至一周）。
5. **附上证据**：如需要，可提供仓库链接、工作流文件内容（`.github/workflows/docker.yaml`）。
