# 星轨科幻风格 · Sci-fi style

深蓝轨道、星轨装饰、时间轴与清晰的记录内容。

Deep-blue orbital artwork and a crisp timeline for daily entries.

- 主题 ID：justdid.scifi
- 源码版本：1.0.2（修复今天无记录时的空态文字与日报正文列对齐；正式发布状态以 Releases 为准）
- 作者：JustDid
- 兼容：支持 JustDid Android versionCode 8 及以上（公开 v1.3.0 起）。
- 许可证：[Apache-2.0](LICENSE) · [声明](NOTICE) · [素材来源](assets-provenance.md)

## 预览

以下为先前隔离 Android 模拟器实拍的 390dp 明暗开发预览，使用合成测试日报。并非本次正式 v1 发布版重新拍摄；不以截图代替新版实际验收。

| 浅色 | 深色 |
|---|---|
| <img src="preview/light.png" width="240" alt="浅色开发预览"> | <img src="preview/dark.png" width="240" alt="深色开发预览"> |

## 安装与使用

在本仓的 [GitHub Releases](https://github.com/just-did/jdat-sci-fi-style/releases) 查看已公开版本并下载 .jdtheme；以经过中央官方验签的发布资产为准。手机端依次打开「数据管理 → 主题管理 → 导入安装」，选择主题包，按提示确认后手动点击应用。安装不会自动切换主题。官方来源由 APP 验签；个人无签主题可以自行确认“未验证来源”，但不可跳过安全校验。

早期测试时若安装过同 ID 的候选 v1 或高版本，可先切换默认/其他主题、正常返回首页完成切换，再卸载旧测试主题版本并安装正式初版。无需卸载 APP 或清除日报。

## 源码与开发

项目是独立声明式主题，不包含 Android 应用代码或业务数据：

| 文件 | 内容 |
|---|---|
| theme.json | 中央版本与主题身份元数据 |
| src/global.json | DTCG 全局明暗语义样式 |
| src/home.json | DivKit 原生动态首页布局 |
| src/diary/day-header.json | 日期标题模板 |
| src/diary/entry.json | 日报条目模板 |
| src/assets/ | 有需要时的本地静态图片 |

实际记录、扫码、推送、日历、管理由 Android 宿主提供。主题不能执行任意业务代码或访问外部网络/数据库。

- 依照 [官方主题开发模板](https://github.com/just-did/just-did-theme-template) 与 [固定中央工具说明](https://github.com/just-did/just-did-theme-registry/blob/145ce7ba8dbba78a3e68ce707c439a85af608e21/tools/README.md)，安装该版本的 Python 依赖并执行源码预检、个人免签构建、Android 安装测试。
- 修改源码后递增 theme.json 的 version、displayVersion，保持主题 ID 不变；元数据遵循 [schema](https://github.com/just-did/just-did-theme-registry/blob/145ce7ba8dbba78a3e68ce707c439a85af608e21/spec/theme-project-v1.schema.json)。
- validate.yml 只检查元数据、源码及临时无签主题包；不签名、不发布、不包含任何密钥。官方签发仅由中央 Registry 审核、版本准入及受保护发布工作流完成。

## License

Licensed under Apache-2.0. The package is a declarative theme for JustDid Android; no application source, private signing key or user data is distributed.
