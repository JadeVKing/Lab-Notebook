# Lab Notebook

Windows 离线实验日历与实验记录软件。按日期安排实验，记录过程、结论和注意事项。

**[下载 Windows 免安装版 v1.5.0](https://github.com/JadeVKing/Lab-Notebook/releases/download/v1.5.0/Lab-Notebook-v1.5.0-Windows-x64.zip)** · [所有版本](https://github.com/JadeVKing/Lab-Notebook/releases) · [使用说明](使用说明.txt)

## 开始使用

1. 下载上方 ZIP，解压到本机文件夹。
2. 双击 `Lab Notebook.exe`，无需安装 Python，无需登录或联网。
3. 选择日期并新增实验，填写后点击「保存实验」或按 Ctrl+Enter。

适用 Windows 10/11 64 位。首次启动需要等待几秒钟。

## 主要功能

- 日历与全部实验视图，同一天可记录多条实验，支持搜索和状态筛选。
- 实验内容、实验结论与注意事项分别填写，保存后可继续补充。
- 富文本编辑、可增删行列的表格、自定义孔板规格与板数、孔位标签及颜色。
- 从 Excel 粘贴表格或孔板标签，支持撤销与重做。
- 复制单条或整天实验，选择目标日期后粘贴，可连续安排多个重复实验日。
- 一键切换计划中、进行中、已完成；明日实验预告与日期红点。
- 默认每天 08:30 提醒当天未完成实验，可修改时间，当天稍晚启动会补提醒。
- 导出 Markdown 实验记录册、CSV 和 JSON 备份。
- 软件内检查新版本、自动下载并校验，一键更新并重启。

早间提醒在软件运行时执行，关闭软件后不执行后台提醒。

## 记录与备份

记录保存在当前 Windows 用户的 `%LOCALAPPDATA%\LabCalendar` 中。
在软件左侧点击「打开数据文件夹」可查看实际位置。

更换程序文件不会清空已有记录。升级前请保存并关闭旧版，再打开新版。
换电脑时请在原电脑导出 JSON 备份，在新电脑导入；仅复制 EXE 不携带实验记录。

## 发布文件

下载 ZIP 包含软件、使用说明和第三方许可证，不包含实验记录或应用源码。
发布页同时提供 SHA256SUMS.txt，用于核对下载文件。

本仓库用于公开下载和使用说明，应用源码暂不公开。
第三方组件许可见 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) 与 [licenses](licenses)。
