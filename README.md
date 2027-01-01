# 科学麻将死路一条

**切牌助手 v1.1.20**　[版本说明与校验值](https://github.com/hanlechen00512/riichi-assistant-releases/releases/tag/v1.1.20)　·　[历史版本](https://github.com/hanlechen00512/riichi-assistant-releases/releases)

在本机读取可见牌桌，提供三麻、四麻的切牌、鸣牌、听牌和攻守参考。仅用于获准使用辅助工具的练习或复盘。出牌和鸣牌由你决定，识别与估计可能有误。

## 下载

| 系统 | 安装包 | 安装条件 |
| --- | --- | --- |
| Windows x64 | [下载 EXE](https://github.com/hanlechen00512/riichi-assistant-releases/releases/download/v1.1.20/Riichi-Assistant-v1.1.20-Windows-x64.exe) | 免安装，未签名。请先退出旧版。 |
| macOS 14 及以上 · Apple 芯片 | [下载 ZIP](https://github.com/hanlechen00512/riichi-assistant-releases/releases/download/v1.1.20/Riichi-Assistant-v1.1.20-macOS-arm64.zip) | 解压后使用。本地签名，未经 Apple 公证。 |
| iOS / iPadOS 27 及以上 | [下载 IPA](https://github.com/hanlechen00512/riichi-assistant-releases/releases/download/v1.1.20/RiichiLive-v1.1.20-iOS-arm64-unsigned.ipa) | 构建 11，未签名。需要自行签名，无法直接点击安装。 |

## v1.1.20 更新

- **跨桌记忆**　再次遇到相同昵称时，助手会参考本机之前记录的切牌习惯。对手换了座位也能匹配。三麻和四麻分开积累，每个昵称最多参考最近 160 局。
- **昵称核对**　连续两次读到一致的完整昵称后才绑定。Windows 和 Mac 增加对宽屏、偏移和模糊文字的复核。读数冲突或同桌重名时，暂停该座位的历史加权。
- **攻守判断**　桌面端还参考已确认的副露、立直和面对立直的选择。iPhone 和 iPad 使用前六巡可核实的切牌分布。历史不足时先积累，现物仍以当前牌局为准。
- **提示稳定性**　桌面端复核牌河边缘和余牌数字。来牌、出牌方或画面尺寸发生变化时，撤下可能过时的提示。

## 管理跨桌记录

| 平台 | 在哪里查看和关闭 |
| --- | --- |
| Windows | 「更多 → 对手牌风 → 跨桌记录」。沿用旧配置时，请确认「本桌学习」「历史加权」「跨桌记忆」均已开启。 |
| Mac | 在「牌桌」菜单查看、关闭或清除记录，在「详情」查看本桌重遇信息。 |
| iPhone 和 iPad | 首页显示重遇信息。停止共享或退出试用后，在「使用说明 → 对手牌风」管理记录。 |

跨桌记忆默认开启。只在本机保存按昵称生成的索引和行为统计，设备之间不自动同步。关闭后保留已有记录，清除后无法恢复。昵称无法证明账号身份，改名、跨桌同名、遮挡和跳帧可能导致漏配或错配。单独开启的异常截图可能包含昵称。

## 开始使用

**Windows**　打开助手和雀魂客户端。窗口没有自动连上时，点「选择窗口」。首页可调整高亮、计算模式和攻守。「更多」里有出牌记录、对手牌风和分析小窗。

**Mac**　点「选择窗口」，按系统提示授权屏幕录制。截取范围偏移时使用「框选牌桌」。打开「详情」可核对进张和现物依据。

**iPhone 和 iPad**　下载 IPA 后，用自己的有效 Apple 签名安装。参阅 [Apple 设备分发说明](https://developer.apple.com/documentation/xcode/distributing-your-app-to-registered-devices)。可先「试用模拟牌局」，再选择对局人数和计算模式。点「开启局内提示」，确认系统屏幕共享，等小窗出现后切回横屏牌桌。共享可能包含其他应用和通知，处理私人信息前请结束共享。请勿发送账号、验证码、签名证书或设备信息。

本版不需要浏览器扩展、代理或额外的根证书。请保持手牌、牌河、指示牌和操作按钮可见。移动端运行紧凑模型。客户端的本地异常截图可在设置中管理。

本仓库只提供软件与使用说明。GitHub 自动生成的 Source code 归档仅包含本页。下载前请核对[文件名和 SHA-256](https://github.com/hanlechen00512/riichi-assistant-releases/releases/tag/v1.1.20)。
