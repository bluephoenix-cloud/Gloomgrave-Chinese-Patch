# Gloomgrave 简体中文补丁 V1.00

适用于 [Steam Windows 版 Gloomgrave](https://store.steampowered.com/app/1907000/) · App 1907000 · Build **24481089**  
非官方汉化 · bluephoenix-cloud

**[下载安装包 ZIP](https://github.com/bluephoenix-cloud/Gloomgrave-Chinese-Patch/releases/download/V1.00/Gloomgrave-zhCN-V1.00-Windows.zip)**　[SHA-256 校验文件](https://github.com/bluephoenix-cloud/Gloomgrave-Chinese-Patch/releases/download/V1.00/Gloomgrave-zhCN-V1.00-Windows.zip.sha256)　[发布页](https://github.com/bluephoenix-cloud/Gloomgrave-Chinese-Patch/releases/tag/V1.00)

## 正式版内容

- 汉化菜单、设置、按键提示、物品描述、装备属性、技能、状态、战斗日志和结算界面。
- 支持带正负号的属性、伤害数值、复合装备名称和多枚戒指的显示。保留标题标志、部分按键标记和虚构符文。原文仅有占位说明的技能显示为「暂无详细说明」。
- 图形安装器自动识别 Steam 游戏目录，支持手动选取、状态检查、备份和恢复。

## 安装

1. 完全退出游戏，下载并解压上方 ZIP，运行 **Gloomgrave-zhCN-V1.00.exe**。安装器未签名。
2. 核对自动识别的目录。也可以点击「浏览…」或粘贴含有 Gloomgrave.exe 和 Gloomgrave.pck 的文件夹路径。
3. 点击「检查状态」。显示原版或可安装时，点击「安装补丁」并确认路径。
4. 确认状态为「简体中文 V1.00（可恢复）」后，从 Steam 启动游戏。

需要 .NET Framework 4.x、已安装的中文字体和可写的本机游戏目录。安装器只替换 Gloomgrave.pck，不自动启动游戏，不读写存档或 Steam 云设置。

## 恢复原版

退出游戏，运行安装器，核对路径后点击「恢复原版」。再次检查状态，应显示「原版（未安装）」。请保留与资源包同目录的自动备份文件。

遇到版本不匹配或备份损坏时请勿强制覆盖。缺少备份时可通过 Steam 验证游戏文件完整性，其他模组也可能被还原。

## 验证范围

已从正式 ZIP 在独立副本验证安装、重复安装、状态检查和原版恢复。使用 Godot 隔离场景核对 351 个固定词条、99 条动态规则、5,513 个组合及对照样例和 250 个数值样例。样例包含模拟输入。未完成整款游戏的地牢、商店、存读档、成就及通关验证，仍可能有漏译或排版问题。

如遇显示问题，请在 [Issues](https://github.com/bluephoenix-cloud/Gloomgrave-Chinese-Patch/issues) 附上游戏版本、界面截图和触发步骤。

ZIP 的 SHA-256 为 `7549fdeb8c290080033074c83c8b6d7ef2ebe6df85c3784d60653b7746a4e2d3`。

## 界面预览

以下截图来自隔离的 Godot 测试场景，展示主菜单、设置和战报组件。战报使用测试文本。

![主菜单](images/menu.png)

![设置](images/settings.png)

![战报组件](images/log.png)

## 版权与免责声明

1. 本补丁仅供学习与交流使用，不得用于任何商业用途，请在已购买正版游戏的前提下使用。
2. 游戏文本及资源的版权归开发者/发行商所有。中文译文由 bluephoenix-cloud 署名，采用 CC BY-NC-ND 4.0（署名－非商业性使用－禁止演绎 4.0 国际），允许按协议非商业原样转载。协议见 https://creativecommons.org/licenses/by-nc-nd/4.0/ 。此授权仅适用于中文译文。补丁调用本机已安装的微软雅黑（Microsoft YaHei）、Noto Sans CJK SC 或黑体（SimHei）及系统回退字体。微软字体遵循适用的 Microsoft Windows 字体许可条款，Noto Sans CJK SC 遵循 SIL Open Font License 1.1。本包不分发字体或游戏本体。如有侵权，请联系移除。
3. 本汉化包为非官方汉化程序，对于使用汉化包而造成的任何损失，本人不负任何责任。
4. 您肯定已经详细阅读并已理解本协议，并同意严格遵守免责声明的各条款和条件。如不同意，请勿使用。
