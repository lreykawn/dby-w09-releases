# dby-w09-releases

DBY-W09 的发布产物：安装用的 APK 与根文件系统压缩包。

不在本仓库放源码。源码分布如下：

| 仓库 | 内容 |
|:--|:--|
| [snowpath](https://github.com/lreykawn/snowpath) | HarmonyOS 侧安装应用 |
| [dby-w09-kernel](https://github.com/lreykawn/dby-w09-kernel) | 内核补丁与文档 |
| [dby-w09-port](https://github.com/lreykawn/dby-w09-port) | 路径归属登记与板级 dts |
| [dby-w09-services](https://github.com/lreykawn/dby-w09-services) | systemd 单元、脚本与内核配置 |
| [dby-w09-linux](https://github.com/lreykawn/dby-w09-linux) | 总览与装机说明 |

产物只发布在 [Releases](https://github.com/lreykawn/dby-w09-releases/releases)，本仓库的 `main` 分支只放这份说明。

Release 资产的 `digest` 字段由 GitHub 计算，snowpath 下载后按该值校验，对不上不写卡。
