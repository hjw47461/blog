---
title: "Mac 上 Homebrew 报错 unknown or unsupported macOS version 怎么办？顺手把 ffmpeg 升到最新版"
date: 2026-12-22
draft: false
tags: ["Mac", "Homebrew", "ffmpeg"]
categories: ["Mac 软件"]
description: "Homebrew 太久没更新，会不认识新版 macOS 而直接报错。一句 brew update 就能修好，之后再用 brew upgrade 把 ffmpeg 从旧版升到最新版。全程真实记录，命令可直接复制。"
---

我本来只是想查一下 Mac 上装没装 ffmpeg，结果顺手发现了一个更大的问题：Homebrew 太旧了，旧到不认识我现在的 macOS。

这篇把全过程记下来。如果你也遇到同样的报错，照着做就行，命令都可以直接复制。

## 第一步：查 ffmpeg 装没装

打开终端，输入：

```bash
ffmpeg -version
```

显示版本号就是装了。我的是 6.1.1，2023 年的版本，能用，但不是最新的。

如果显示 `command not found`，就是没装。先装 Homebrew（见下文），然后一句：

```bash
brew install ffmpeg
```

## 第二步：查 Homebrew 装没装、是什么版本

```bash
brew --version
```

我的是 4.2.14。问题就出在这里：这是 2024 年初的版本，运行 `brew cleanup` 时直接报错：

```
unknown or unsupported macOS version: "27.3"
```

意思很简单：Homebrew 太久没更新，不认识新版 macOS，所以一跑就崩。已经装好的软件（比如 ffmpeg）不受影响，但以后想用 brew 装新东西或升级，大概率都会报这个错。

顺带说一句顺序问题：是先装 Homebrew，再用它装 ffmpeg。Homebrew 是包管理器，ffmpeg 是通过它装的软件。查一下 ffmpeg 的路径就能看出来，我的在 `/opt/homebrew/Cellar/ffmpeg/` 下面，那就是 Homebrew 的安装目录。

## 第三步：一句命令修好 Homebrew

```bash
brew update
```

好久没更新的话这一步要跑几分钟，等命令提示符重新出现就行。跑完确认一下新版本：

```bash
brew --version
```

我的从 4.2.14 升到了 7.0.22，报错消失，以后装东西、升级都正常了。

如果 `brew update` 也报同样的错，说明它旧到连自更新都跑不了，那就重跑一遍官方安装脚本覆盖更新（已装的软件不受影响）：

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

## 第四步：把 ffmpeg 升到最新版

Homebrew 修好之后，升级 ffmpeg 也是一句：

```bash
brew upgrade ffmpeg
```

我的从 6.1.1 升到了 9.1（终端里显示 `ffmpeg 6.1.1_4 -> 9.1_1`），旧版本会自动删掉，依赖也一并更新。升完确认一下：

```bash
ffmpeg -version
```

第一行显示 `ffmpeg version 9.1` 就是最新版了。

说实话，日常转码、剪辑，6.1.1 完全够用，不升也不影响使用。升级主要是图个省心：Homebrew 和常用工具保持新版，以后少踩这种"太旧不认识系统"的坑。

## 总结：四句命令

```bash
ffmpeg -version     # 查 ffmpeg 版本
brew --version      # 查 Homebrew 版本
brew update         # 更新 Homebrew 本身
brew upgrade ffmpeg # 升级 ffmpeg
```

记住一个原则：Homebrew 是地基，先保证它是最新的，再用它装和升级其他工具。地基太旧，上面的东西迟早出问题。

---

*本文命令均在作者自己的 Mac 上实测。视频版见 YouTube 频道「阿轩AI出海」。*
