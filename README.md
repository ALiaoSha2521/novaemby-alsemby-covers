# ALSemby 封面工作室

NovaEmby 静态媒体库封面插件。提供 18 套模板，支持封面预览、批量应用、恢复原图、标题翻译、样式预设和新片入库自动刷新。

## 通过 Nova 插件仓库安装

1. 在已激活插件功能的 Nova 管理后台，打开「插件 → 仓库」，添加下方清单地址。
2. 到「商店」查找「ALSemby 封面工作室」，确认第三方仓库提示并安装。
3. 在 Nova 创建专用 API 密钥，在插件设置里填写该密钥和 Nova 容器内实际监听的端口。
4. 打开左侧「封面工作室」，选一个媒体库生成预览，满意后应用。

```text
https://raw.githubusercontent.com/ALiaoSha2521/novaemby-alsemby-covers/main/index.json
```

## 字体与兼容性

安装包内置思源黑体、思源宋体和站酷快乐体。要使用其他字体，可在「模板样式与预设 → 管理字体」导入自己有权使用的字体，也可以复用 Nova 的自定义字库。

0.4.2 提供 Linux amd64 和 arm64 双架构包，已在 NovaEmby 0.17.40 验证。插件读取 Nova 的媒体图片并通过 Nova 的接口更新媒体库封面，媒体目录可以只读挂载。

手动安装时，在 Nova 中打开「插件 → 已安装 → 上传插件包」，选择 Release 中的 `alsemby-covers-0.4.2.zip`。[下载发行版](https://github.com/ALiaoSha2521/novaemby-alsemby-covers/releases)
