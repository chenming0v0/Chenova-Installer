# 安装项目

辰夕易达 Windows 安装器采用 WiX 5.0.2 Burn 和自包含 .NET 8 WPF，输出 `Chenova-Oreach-v<版本>-windows-x64-setup.exe`。安装器工程从 [Chenova-Oreach](https://github.com/chenming0v0/Chenova-Oreach/tree/c827370/installer/windows) 独立维护，遵循 AGPL-3.0-only。

## 云端构建

在 [02 · 安装项目](https://github.com/chenming0v0/Chenova-Installer/actions/workflows/build.yml) 选择版本和目标。

- **安装器** 从 [MoFo-Remote 发布页](https://github.com/chenming0v0/MoFo-Remote/releases) 取同版本的 x64 便携 ZIP，直接打包为 Setup EXE。无需重新编译客户端、引擎或原生媒体库。
- **安装器截图** 只编译安装界面，导出 WPF、HTML 原型及并排对照图。无需下载便携包。

客户端发版时使用固定版本的 `action.yml`，直接传入当前构建的 `ChenovaOreachControl` 目录、版本和升级说明。更新客户端引用的安装项目版本后，新安装器才会进入客户端发行包。

```sh
gh workflow run build.yml -R chenming0v0/Chenova-Installer --ref dev -f target=安装器 -f version=0.5-beta.8
```

升级说明在构建时解析并嵌入 WPF 资源，安装器离线运行也会显示相同内容。来源顺序为 `OREACH_RELEASE_NOTES_FILE`、`OREACH_RELEASE_NOTES`、`CHANGELOG.md` 当前版本章节；缺少精确版本时选首个有功能更新的 `[Unreleased]`，再选最新已发布章节，最后才读取 `release-notes.json`。发布工作流的 `release_notes` 输入会传入 Windows 打包步骤。

## 工程结构

- `Core/`：界面与 Burn 共用的状态、安装参数、版本和路径规划。
- `UI/`：纯原生 XAML 窗口、离线 Resource 图片、交互和离屏截图。
- `Runtime/`：WiX 进程外 BA 入口、真实 Burn 检测/计划/执行回调、MSI 日志及注册表读取。
- `Package/`：标准 MSI，固定 UpgradeCode，`MajorUpgrade` 在 `InstallInitialize` 后移除旧版以支持事务回滚。
- `Bundle/`：Burn 自注册卸载/修改入口，按安装范围选择内部 MSI。
- `parity/`：安装器截图使用的原型快照与比较脚本。

机器级 MSI 使用 `ALLUSERS=1` 和 Program Files；用户级 MSI 清空 `ALLUSERS`，使用 LocalAppData。双包使用户级安装无需为机器级组件申请提权；Burn 按选择执行其中一个包。混合范围链的 Burn 自身注册在启动安装的用户账号下，机器级应用载荷仍对所有用户可用。升级和维护沿用原有目录与安装范围。

用户数据位于 `%LOCALAPPDATA%\Chenova\Oreach-Control`，不进入应用文件清单，覆盖升级和修复保留数据。卸载时默认保留数据，关闭保留选项会在 MSI 卸载事务中删除启动安装器的用户数据目录。不会遍历其他用户的个人目录。

自启使用与客户端相同的 `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\ChenovaOreachControl` 注册项，在当前用户登录后启动客户端。更新、修复和卸载确认执行计划后，安装器按安装目录识别客户端和随包辅助进程。客户端收到退出事件后执行托盘退出流程。安装器等待最多 15 秒，超时后结束残留进程，权限不足时请求 Windows 授权。

同一安装包重新运行进入维护页。每次构建为两种安装范围分配新的 MSI ProductCode，通过固定 UpgradeCode 支持同版本覆盖更新和旧版升级，禁止降级。安装器核对目标 MSI 的计划、执行结果及安装登记，跳过目标操作时显示失败。取消交给 Burn/MSI 并等待回滚完成。需要重启时提示用户手动重启。

版本使用 `major.minor.(patch*1000 + 阶段区间 + 序号)`：alpha 为 0–199、beta 为 200–399、rc 为 400–599、正式版为 999。例如 `0.5-beta.4 → 0.5.204`，`1.8.2 → 1.8.2999`。这让 Windows Installer 的三段比较保持预发布到正式版的顺序。
