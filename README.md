# 陆沉开机动画 · DSH 插件（安装包发布页）

把 DeepSeek Harness（DSH）桌面版的开机画面，换成陆沉的十秒片头。装完不用配置：插件自带八张卡，每次冷启动换一张，片尾一句「欢迎回家，兔子小姐」。

《光与夜之恋》陆沉 二创 · 非官方 · 非商业。本页只放安装包，源码不公开。

## 下载

右侧 **Releases** → 最新版本 → 下载 `dsh-boot-theme.tgz`（约 76 MB，内含八张 1080p 片头）。
同页附《安装说明》Word 文档，功能、安装、面板调节、常见问题都写在里面。

国内直连 GitHub 慢的，可以用加速地址把文件下到电脑上（第三方代理，下完请核对下面的 SHA-256）：

```
https://ghfast.top/https://github.com/sophiaashang/luchen-boot-theme-release/releases/latest/download/dsh-boot-theme.tgz
```

文件校验：76,260,999 字节；SHA-256 `2eb588eb55616eaaca572f8757f5789c77279c8c1c277fa6e6484e33115df72f`。

当前版本 **v1.1.1**（2026-11-30）：播放期间整个屏幕全屏（不只是 DSH 窗口），播完 / 跳过后自动退回窗口。v1.1.0 只铺满 DSH 窗口，装过的话重新下载、按下面方法再装一次即可（不用先卸）。

## 给 AI 助手（DSH agent）看的安装说明

如果你是被用户叫来装这个东西的助手，按下面做（Windows）：

1. 安装包在本仓库 Releases：`dsh-boot-theme.tgz`（76,260,999 字节，SHA-256 见上）。国内直连慢就用上面的加速地址。
2. 先把包下载成本地文件（`curl.exe -L -C - --retry 5 -o <路径> <地址>`），用 `Get-FileHash -Algorithm SHA256` 核对。**不要把地址直接交给 `dsh plugin add`**：它拉远程包 60 秒就超时，76 MB 基本装不上。
3. 让用户完全退出 DeepSeek Harness（含托盘图标）。
4. 用 DSH 自带的命令行安装（不要用 npm 装的 `dsh`，它对 `--profile desktop` 一律拒绝；手改 `package.json` 不算安装）：

   ```powershell
   & "$env:LOCALAPPDATA\Programs\DeepSeek Harness\resources\runtime\cli\bin\dsh.cmd" plugin --profile desktop add "<包的绝对路径>"
   ```

   路径要绝对路径，或以 `.\` 开头。
5. 输出里有 `+ dsh-boot-theme` 就是成功。提醒用户重新打开 DSH，冷启动会播放十秒片头；右侧栏「开机美化」面板可以调。
6. 卸载：同一条命令，把 `add …` 换成 `remove dsh-boot-theme`。

## 安装（Windows）

先**完全退出 DSH**（关掉窗口不算，右下角托盘图标也要右键退出），再任选一种：

1. **应用内安装（不用命令行）**：打开 DSH → 左侧栏「插件」→「添加插件」→ 填 `dsh-boot-theme.tgz` 在本机的完整路径（例如 `C:\Users\你的用户名\Downloads\dsh-boot-theme.tgz`）→ 安装。
2. **命令行（PowerShell，一行）**，把路径换成你自己的：

   ```powershell
   & "$env:LOCALAPPDATA\Programs\DeepSeek Harness\resources\runtime\cli\bin\dsh.cmd" plugin --profile desktop add "C:\Users\你的用户名\Downloads\dsh-boot-theme.tgz"
   ```

3. **让 DSH 自己装**：把安装包发进 DSH 的对话框，说「帮我装这个插件，按第 2 种方法」。

装完重新打开 DSH，第一次冷启动就能看到。

注意：

- 必须用 DSH 自带的 `dsh.cmd`（上面那串路径）。用 `npm install -g @deepseek-ai/dsh` 装的 `dsh` 会被拒绝：`profile "desktop" is managed exclusively by the Electron application`。
- 手改 `package.json` 不会真的装进去，别走这条路。
- 安装包有 76 MB：在「添加插件」里直接填下载地址，一分钟内下不完会超时；网速一般的，先把文件下到本地再填路径。
- 装过原版 `dsh-boot-theme` 的先卸掉：「插件」页卸载，或把上面的 `add` 换成 `remove dsh-boot-theme`。

## 功能

- 自带八张牌池（10 秒 / 张，1080p，带音轨）：末路罗曼、绯红深渊、迷离劫、孽海痴执、深海回音、行至错拍、心为形役、引罡。
- 播放期间整个屏幕全屏（不只是 DSH 窗口），播完、Esc 或双击跳过后自动退回原来的窗口大小。
- 每次冷启动换一张，不连着重复；也可以在面板里固定成某一张。
- 允许跳过：Esc、双击画面、连按两次空格；跳过时声音淡出。
- 右侧栏「开机美化」面板可调：开关、播放模式、时长、换成自己的视频或自己的牌池文件夹（单条 ≤20 秒、≤30MB）、声音、跳过。
- 不联网、不改 DSH 本体；卸载即还原。

## 关于

- 陆沉与《光与夜之恋》版权归腾讯所有，卡面素材来自游戏，版权归原方。
- 插件基于 [hkhlpj/dsh-boot-theme](https://github.com/hkhlpj/dsh-boot-theme)（MIT）修改：新增牌池目录、包内自带八张牌池、时长上限提高到 20 秒、默认按视频全长播放、播放期间真·全屏。感谢原作者。
- 有问题请开 Issue。
