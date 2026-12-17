# Git 操作指南 · Git workflow

[返回项目说明 / Back to README](README.md) · [GitHub](https://github.com/yannisheepzhang/confetti)

## 1. 获取代码 · Clone

首次使用时克隆仓库。已有本地副本时，直接进入仓库目录，跳到第 2 步。

Clone once. If you already have a checkout, open its directory and continue with step 2.

```sh
git clone https://github.com/yannisheepzhang/confetti.git
cd confetti
```

## 2. 更新并创建分支 · Update and branch

先看工作区状态。如有未提交的修改，先保存。以下示例从最新的 `main` 创建一个功能分支。

Check the working tree and save any local edits first. This example creates a feature branch from the latest `main`.

```sh
git status --short
git switch main
git pull --ff-only origin main
git switch -c feature/confetti-motion
```

## 3. 修改和预览 · Edit and preview

直接编辑 `index.html`。动画样式在 `#cf-motion`，轨迹由 `makeBurst()` 生成，滑杆范围在 `specs`。要修改页面加载时的参数，查看脚本末尾的 `restore({...})`。部分默认值会覆盖滑杆的初始值。

Edit `index.html` directly. The `#cf-motion` style block defines the animations, `makeBurst()` generates trajectories, and `specs` defines slider ranges. The final `restore({...})` call overrides some initial slider values on load.

直接打开文件，或在仓库根目录启动本地服务。访问 [localhost](http://127.0.0.1:8000/)，完成后按 Ctrl+C 停止。

Open the file directly or run a local server from the repository root. Visit [localhost](http://127.0.0.1:8000/) and press Ctrl+C to stop.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

提交前检查三种动效、弹窗开关、HEX 输入、重排和重播。把导出的代码放入独立页面，确认彩带只播放一次。

Before committing, check all three modes, popup open and close, HEX input, shuffle and replay. Test the exported snippet on a separate page and verify that it plays once.

## 4. 提交并推送 · Commit and push

按实际改动选择文件。下面的示例只提交页面。仅更新文档时，将 `git add index.html` 换成 `git add README.md GIT.md`，并相应调整提交说明。

Stage only the intended files. For documentation alone, replace `git add index.html` with `git add README.md GIT.md` and update the commit message.

```sh
git diff
git add index.html
git diff --cached --check
git diff --cached --stat
git commit -m "调整烟花轨迹 / Tune the firework trajectory"
git push -u origin feature/confetti-motion
```

在 GitHub 上从该分支向 `main` 发起拉取请求，检查差异后合并。推送需要仓库写入权限。

Open a pull request from your branch into `main` on GitHub. Review the diff before merging. Pushing requires write access.

## 5. 核对版本 · Verify the version

合并后更新本地副本，并记录提交编号。

After merging, update your checkout and record the commit ID.

```sh
git switch main
git pull --ff-only origin main
git log -1 --oneline
git status --short
```

GitHub 和 Sites 分别发布。修改页面后，需要将合并后的 `index.html` 另行发布到 Sites。单独更新说明文档不影响在线预览。

GitHub and Sites are separate. After changing the page, deploy the merged `index.html` to Sites separately. Documentation-only changes leave the hosted preview unchanged.
