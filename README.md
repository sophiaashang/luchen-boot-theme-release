# 陆沉开机动画 · DSH 插件（安装包发布页）

把 DeepSeek Harness（DSH）桌面版的开机画面，换成陆沉的十秒片头。装完不用配置：插件自带八张卡，每次冷启动换一张，片尾一句「欢迎回家，兔子小姐」。

《光与夜之恋》陆沉 二创 · 非官方 · 非商业。本页只放安装包，源码不公开。

## 下载

右侧 **Releases** → 最新版本 → 下载 `dsh-boot-theme.tgz`（约 76 MB，内含八张 1080p 片头）。
同页附《安装说明》Word 文档，功能、安装、面板调节、常见问题都写在里面。

## 安装（Windows）

1. **完全退出 DSH**：关掉窗口不算，右下角托盘图标也要右键退出。
2. 打开 PowerShell，粘贴这一行，回车，等它跑完：

   ```
   dsh plugin --profile desktop add https://github.com/sophiaashang/luchen-boot-theme-release/releases/latest/download/dsh-boot-theme.tgz
   ```

   提示「dsh 不是内部或外部命令」= 还没装 DSH 命令行，先执行 `npm install -g @deepseek-ai/dsh`，再回来。
3. 重新打开 DSH，第一次冷启动就能看到。

不想用命令行的，看《安装说明》里的「方法二 · 手动放置」。装过原版 `dsh-boot-theme` 的，先卸掉再装这个（两个改的是同一个位置）：`dsh plugin --profile desktop remove dsh-boot-theme`。

## 功能

- 自带八张牌池（10 秒 / 张，1080p，带音轨）：末路罗曼、绯红深渊、迷离劫、孽海痴执、深海回音、行至错拍、心为形役、引罡。
- 每次冷启动换一张，不连着重复；也可以在面板里固定成某一张。
- 允许跳过：Esc、双击画面、连按两次空格；跳过时声音淡出。
- 右侧栏「开机美化」面板可调：开关、播放模式、时长、换成自己的视频或自己的牌池文件夹（单条 ≤20 秒、≤30MB）、声音、跳过。
- 不联网、不改 DSH 本体；卸载即还原。

## 关于

- 陆沉与《光与夜之恋》版权归腾讯所有，卡面素材来自游戏，版权归原方。
- 插件基于 [hkhlpj/dsh-boot-theme](https://github.com/hkhlpj/dsh-boot-theme)（MIT）修改：新增牌池目录、包内自带八张牌池、时长上限提高到 20 秒、默认按视频全长播放。感谢原作者。
- 有问题请开 Issue。
