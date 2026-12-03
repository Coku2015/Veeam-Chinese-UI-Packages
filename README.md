# Veeam 中文 UI 本地化包

Veeam Backup & Replication（VBR）与 Veeam ONE 的非官方简体中文 Web UI 包。增加「简体中文」选项，保留原有语言。请按**产品、平台和完整 build 号**下载。

## 最新下载

| 产品 | Build | 平台 | 下载 | 发布说明 / 校验 |
| --- | --- | --- | --- | --- |
| VBR | `13.2.0.193` | Linux Appliance / VSA | [Linux · tar.gz](https://github.com/Coku2015/Veeam-Chinese-UI-Packages/releases/download/v13.2.0.193/VeeamWebUiZhCN-13.2.0.193-linux.tar.gz) | [Release](https://github.com/Coku2015/Veeam-Chinese-UI-Packages/releases/tag/v13.2.0.193) · [SHA-256](https://github.com/Coku2015/Veeam-Chinese-UI-Packages/releases/download/v13.2.0.193/SHA256SUMS-13.2.0.193.txt) |
| VBR | `13.2.0.193` | Windows | [Windows · ZIP](https://github.com/Coku2015/Veeam-Chinese-UI-Packages/releases/download/v13.2.0.193/VeeamWebUiZhCN-13.2.0.193-windows.zip) | [Release](https://github.com/Coku2015/Veeam-Chinese-UI-Packages/releases/tag/v13.2.0.193) · [SHA-256](https://github.com/Coku2015/Veeam-Chinese-UI-Packages/releases/download/v13.2.0.193/SHA256SUMS-13.2.0.193.txt) |
| Veeam ONE | `13.2.0.8221` | Windows | [Windows · ZIP](https://github.com/Coku2015/Veeam-Chinese-UI-Packages/releases/download/veeamone-v13.2.0.8221/VeeamOneWebUiZhCN-13.2.0.8221-windows.zip) | [Release](https://github.com/Coku2015/Veeam-Chinese-UI-Packages/releases/tag/veeamone-v13.2.0.8221) · [SHA-256](https://github.com/Coku2015/Veeam-Chinese-UI-Packages/releases/download/veeamone-v13.2.0.8221/SHA256SUMS-13.2.0.8221.txt) |

- **VBR Linux**：一键安装 443 Web UI 和 10443 Host Management Console。深信服 aSV、Google Cloud 与 Scale Computing HyperCore 按插件版本和原始文件校验，可选安装。
- **VBR Windows**：安装 443 Web UI；Google Cloud 与 Scale Computing HyperCore 在已安装、原始文件匹配时自动汉化，否则跳过。
- **Veeam ONE**：适配登录页、分析仪表板、报告和告警界面，包含远程分析插件的中文资源。服务端生成的报表正文不在汉化范围内。

## 快速安装

**安装前先对照 build 和 SHA-256。如果装过旧汉化，请先用旧包的卸载脚本还原，再解压新包到新目录。**

### VBR Linux Appliance / VSA

在 Appliance Console 选择 `Enable SSH server`。从客户端上传安装包（将 `vbrvsaip` 换成 Appliance 主机名）：

~~~bash
scp VeeamWebUiZhCN-13.2.0.193-linux.tar.gz veeamadmin@vbrvsaip:/tmp/
~~~

在 Appliance Console 选择 `Enter Shell` 进入 root shell：

~~~bash
vbr_zh_dir="$(mktemp -d /tmp/vbr-zh.XXXXXX)"
tar -xzf /tmp/VeeamWebUiZhCN-13.2.0.193-linux.tar.gz -C "$vbr_zh_dir"
cd "$vbr_zh_dir/VeeamWebUiZhCN-13.2.0.193"
bash linux/install-veeam-webui-zh-cn.sh
~~~

安装命令可加 `--check` 只做预检。卸载时在同一解压目录运行 `bash linux/uninstall-veeam-webui-zh-cn.sh`。

### Windows

在解压后的顶层目录以管理员身份打开 PowerShell，执行与产品对应的命令。

~~~powershell
# VBR
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\windows\Install-VeeamWebUiZhCN.ps1

# Veeam ONE
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\windows\Install-VeeamOneWebUiZhCN.ps1
~~~

卸载时改用对应的 `Uninstall-*.ps1`。VBR 安装命令可加 `-Check` 只做预检；Veeam ONE 安装和卸载会请求重启 Reporting Service，建议在维护窗口执行。完成后重新打开 Web UI，选择「简体中文」。

安装器会备份原始文件；卸载前会校验文件，避免覆盖已升级的版本。**升级 Veeam 前先卸载汉化，保留原包和备份。** 详细步骤见各安装包内的 README；[旧版备份与手工还原](docs/BACKUP-RECOVERY.md)仅适用于文档列出的 build。

## 历史版本

| 产品 | Build | 存档 |
| --- | --- | --- |
| VBR | `13.1.2.57` | [版本目录](VBR%20WebUI%20Chinese%20Package/VBR-13.1.2.57/) |
| VBR | `13.1.0.411` | [版本目录](VBR%20WebUI%20Chinese%20Package/VBR-13.1.0.411/) |
| VBR | `13.0.2.29` | [版本目录](VBR%20WebUI%20Chinese%20Package/VBR-13.0.2.29/) |
| Veeam ONE | `13.1.0.7034` | [版本目录](VeeamONE%20WebUI%20Chinese%20Package/VeeamONE-13.1.0.7034/) |

[全部 Releases](https://github.com/Coku2015/Veeam-Chinese-UI-Packages/releases) · [旧版安装说明](https://github.com/Coku2015/Veeam-Chinese-UI-Packages/blob/680e54789afd44527098f8f861320c79d08bffce/README.md)

<details>
<summary>VBR 界面与 Appliance Console 截图示例</summary>

![VBR Web UI 简体中文示例](screenshots/Xnip2026-08-02_17-27-51.jpg)

![在 Appliance Console 启用 SSH](screenshots/Xnip2026-08-02_19-21-44.jpg)

[更多截图](screenshots/)

</details>

本项目为社区本地化补丁，不是 Veeam 官方 hotfix。
