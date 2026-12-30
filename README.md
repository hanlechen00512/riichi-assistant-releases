# 科学麻将死路一条

**切牌助手 v1.1.18**　[版本说明与校验值](https://github.com/hanlechen00512/riichi-assistant-releases/releases/tag/v1.1.18)　·　[历史版本](https://github.com/hanlechen00512/riichi-assistant-releases/releases)

在本机读取可见牌桌，提供三麻、四麻的切牌、鸣牌、听牌和攻守参考。仅用于获准使用辅助工具的练习或复盘。出牌和鸣牌由你决定，识别与估计可能有误。

## 下载

| 系统 | 安装包 | 安装条件 |
| --- | --- | --- |
| Windows x64 | [下载 EXE](https://github.com/hanlechen00512/riichi-assistant-releases/releases/download/v1.1.18/Riichi-Assistant-v1.1.18-Windows-x64.exe) | 免安装，未签名。请先退出旧版。 |
| macOS 14 及以上 · Apple 芯片 | [下载 ZIP](https://github.com/hanlechen00512/riichi-assistant-releases/releases/download/v1.1.18/Riichi-Assistant-v1.1.18-macOS-arm64.zip) | 解压后使用。本地签名，未经 Apple 公证。 |
| iOS / iPadOS 27 及以上 | [下载 IPA](https://github.com/hanlechen00512/riichi-assistant-releases/releases/download/v1.1.18/RiichiLive-v1.1.18-iOS-arm64-unsigned.ipa) | 构建 9，未签名。需要自行签名，无法直接点击安装。 |

## v1.1.18 识牌更新

- **Windows 和 Mac**　抬起的手牌、发光的宝牌、横放的弃牌和流局亮牌会经过额外复核。局风、局数和余牌数字模糊时，程序会再次检查画面。
- **iPhone 和 iPad**　新增两套本机识别模型，分别复核牌面和局况字符。只剩一两张手牌时，程序也会核对四组面子。
- 如果强光或遮挡挡住了牌面，提示可能暂缓。请保持完整牌桌、手牌底边和操作按钮可见。

## 开始使用

**Windows**　打开助手和雀魂客户端。窗口没有自动连上时，点「选择窗口」。首页可调整高亮、计算模式和攻守。「更多」里有出牌记录、对手牌风和分析小窗。

**Mac**　点「选择窗口」，按系统提示授权屏幕录制。截取范围偏移时使用「框选牌桌」。打开「详情」可核对进张和现物依据。

**iPhone 和 iPad**　下载 IPA 后，用自己的有效 Apple 签名安装。参阅 [Apple 设备分发说明](https://developer.apple.com/documentation/xcode/distributing-your-app-to-registered-devices)。可先「试用模拟牌局」，再选择对局人数和计算模式。点「开启局内提示」，确认系统屏幕共享，等小窗出现后切回横屏牌桌。共享可能包含其他应用和通知，处理私人信息前请结束共享。请勿发送账号、验证码、签名证书或设备信息。

本版不需要浏览器扩展、代理或额外的根证书。请保持手牌、牌河、指示牌和操作按钮可见。移动端运行紧凑模型。客户端的本地异常截图可在设置中管理。

本仓库只提供软件与使用说明。GitHub 自动生成的 Source code 归档仅包含本页。下载前请核对[文件名和 SHA-256](https://github.com/hanlechen00512/riichi-assistant-releases/releases/tag/v1.1.18)。
