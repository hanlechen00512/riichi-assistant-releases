# 科学麻将死路一条

**切牌助手 v1.1.19**　[版本说明与校验值](https://github.com/hanlechen00512/riichi-assistant-releases/releases/tag/v1.1.19)　·　[历史版本](https://github.com/hanlechen00512/riichi-assistant-releases/releases)

在本机读取可见牌桌，提供三麻、四麻的切牌、鸣牌、听牌和攻守参考。仅用于获准使用辅助工具的练习或复盘。出牌和鸣牌由你决定，识别与估计可能有误。

## 下载

| 系统 | 安装包 | 安装条件 |
| --- | --- | --- |
| Windows x64 | [下载 EXE](https://github.com/hanlechen00512/riichi-assistant-releases/releases/download/v1.1.19/Riichi-Assistant-v1.1.19-Windows-x64.exe) | 免安装，未签名。请先退出旧版。 |
| macOS 14 及以上 · Apple 芯片 | [下载 ZIP](https://github.com/hanlechen00512/riichi-assistant-releases/releases/download/v1.1.19/Riichi-Assistant-v1.1.19-macOS-arm64.zip) | 解压后使用。本地签名，未经 Apple 公证。 |
| iOS / iPadOS 27 及以上 | [下载 IPA](https://github.com/hanlechen00512/riichi-assistant-releases/releases/download/v1.1.19/RiichiLive-v1.1.19-iOS-arm64-unsigned.ipa) | 构建 10，未签名。需要自行签名，无法直接点击安装。 |

## v1.1.19 更新

- **Windows 和 Mac**　修复抬牌后只读到前几张手牌的问题。复核立直横牌后的弃牌位置，避免把牌面内的白色区域误算成另一张牌。
- **高亮与余牌**　蓝色高亮挡住部分牌面时，按相邻弃牌的位置再次核对。余牌读数有冲突时，复核完整的两位数字。
- **鸣牌和振听**　核对可荣和的弃牌与后续动作，降低按钮短暂消失引起的误判。振听时仍保留自摸提示。
- **iPhone 和 iPad**　补充同巡振听与立直后漏和判断。单独核对暗杠两侧的牌背与中间的牌面，避免仅因暗杠就判定失去门清。

## 开始使用

**Windows**　打开助手和雀魂客户端。窗口没有自动连上时，点「选择窗口」。首页可调整高亮、计算模式和攻守。「更多」里有出牌记录、对手牌风和分析小窗。

**Mac**　点「选择窗口」，按系统提示授权屏幕录制。截取范围偏移时使用「框选牌桌」。打开「详情」可核对进张和现物依据。

**iPhone 和 iPad**　下载 IPA 后，用自己的有效 Apple 签名安装。参阅 [Apple 设备分发说明](https://developer.apple.com/documentation/xcode/distributing-your-app-to-registered-devices)。可先「试用模拟牌局」，再选择对局人数和计算模式。点「开启局内提示」，确认系统屏幕共享，等小窗出现后切回横屏牌桌。共享可能包含其他应用和通知，处理私人信息前请结束共享。请勿发送账号、验证码、签名证书或设备信息。

本版不需要浏览器扩展、代理或额外的根证书。请保持手牌、牌河、指示牌和操作按钮可见。移动端运行紧凑模型。客户端的本地异常截图可在设置中管理。

本仓库只提供软件与使用说明。GitHub 自动生成的 Source code 归档仅包含本页。下载前请核对[文件名和 SHA-256](https://github.com/hanlechen00512/riichi-assistant-releases/releases/tag/v1.1.19)。
