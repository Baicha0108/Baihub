# Baihub Fork 记录

## 固定约定

- 固定约定永久放在文件最上方；任务记录按完成时间从新到旧排列，最新记录直接放在固定约定下方。
- 每次任务时都总结内容写入fork.md，并在每条记录开头写明任务完成时间（Asia/Shanghai）。
- 每次开始前必须先说明方案并等待用户明确确认；只有需求、视觉目标以及排查问题时的根因都完全明确后，得到了用户的确认才可以开始修改。
- 默认每次修改应用源码、资源或新增/调整功能后都要本地提交，但不主动向 GitHub 推送，只有用户明确要求时才推送。
- 每次完成应用功能改动后都要构建apk 只构建 Release arm64-v8a；versionName / versionCode 与上游保持一致。
- 纯文档、规则、方案分析、代码检查和排查不自动提交或构建。
- 不主动同步上游更新，只有用户明确要求时才同步。
- 不向上游提交 PR（上游不接受 PR）。
- APK 命名：`baihub-<versionName>-arm64-v8a-<本次改动摘要>-<feature-commit-id>.apk`。

## 2026-11-26 16:39

任务：同步上游新提交，兼容 Baihub 二开，构建 Release arm64-v8a APK 并推送。

上游同步：

- 合并上游提交 `f37f66b3`：降低发送图片的像素上限，并在 OOM 时提示错误。
- 合并上游提交 `cc873543`：语音输入录音期间保持屏幕常亮。
- 合并上游提交 `7f11a5f1`：手动压缩上下文改为在对话中后台进行。
- 合并上游提交 `eb417de2`：通知设置新增忽略电池优化入口。
- 合并上游提交 `22b3473d`：新增 APIMart 提供商，支持 GPT-Image 图像与 MiniMax H3 视频。
- 合并上游提交 `e258d9de`：媒体生成默认轮询间隔由 15 秒改为 5 秒。
- 合并上游提交 `1fb09152`：连接测试使用模型实际的提供商重写配置。
- 合并上游提交 `b2b4eca6`：修复悬浮球变形阴影缓存无限增长导致的 OOM。
- 合并上游提交 `3aade2e5`：长时间工具调用中途定期落库，避免崩溃后整轮记录丢失。
- 合并上游提交 `2afc907d`：发送消息后用户消息滚到顶部，回复在下方展开。
- 合并上游提交 `55a0631f`：Shell 工具新增可选 `description` 参数并作为步骤标题显示。
- 合并提交：`9c4f6f68`。
- 版本保持上游 `3.3.1 (198)`。

冲突处理：

- `CompressContextDialog.kt` 出现内容冲突。
- 采用上游的后台压缩流程：确认后关闭弹窗，在对话页面显示压缩中状态并允许停止生成取消。
- 保留 Baihub 在“追加内容”输入框中的自定义 Emoji 字体渲染。

兼容检查：

- 保留包名 `me.baicha.baihub`、显示名 `Baihub`、仅 `arm64-v8a`。
- 聊天输入栏、聊天页面滚动和设置页的自动合并结果保留现有 Baihub 二开内容。
- 本次无数据库 schema 和版本号变更。

验证与构建：

- `FileEncoderExifTransformTest` 通过。
- `MediaGenerationCapabilitiesTest` 通过。
- `ApiMartMediaGenerationProviderTest` 通过。
- `:app:assembleGithubRelease` 成功，耗时 7 分 29 秒。
- 产物：`dist/baihub-3.3.1-arm64-v8a-同步上游20261126-9c4f6f68.apk`（16,545,405 字节）。
- SHA-256：`91A1489BFB2F9642C7EF1CF2D03BB99468F3D9700B5FF369EC706DB2B792C221`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `198`，versionName `3.3.1`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：本次任务完成后将合并提交和本记录推送到 `origin/master`。

## 2026-11-22 04:17

任务：同步上游新提交，兼容 Baihub 二开，构建 Release arm64-v8a APK 并推送。

上游同步：

- 合并上游提交 `a2479770`：新增打 tag 自动构建发布的工作流。
- 合并上游提交 `e4646a77`：Markdown 导出写入消息时间。
- 合并上游提交 `b7cf74dd`：识别被系统停掉的无障碍服务并提示重新开启。
- 合并上游提交 `48a68f87`：模型名最多显示两行。
- 合并上游提交 `fbfb9926`：Google 模型列表缺少 `displayName` 时回退到 `modelId`。
- 合并上游提交 `2d93676e`：安全模式页支持导出和导入备份。
- 合并上游提交 `2435dbdf`：版本升级到 `3.3.1 (198)`。
- 合并提交：`f60c318a`。

冲突处理：

- `BackupManager.kt` 出现内容冲突。
- 先使用上游新增的数据库安全快照逻辑，在 Room 无法打开数据库时改为直接读取数据库文件快照。
- 快照生成后继续执行 Baihub 的附件路径重写和 `baihub_export_info.json` 写入，保持导出的备份能够导入原项目。
- 保留自定义提示词目录备份，以及现有 `baihub_backup_*.zip` 命名。

兼容检查：

- 保留包名 `me.baicha.baihub`、显示名 `Baihub`、仅 `arm64-v8a`。
- 安全模式备份复用现有 Baihub 备份格式，未新增会破坏原版导入的字段。
- 本次无数据库 schema 变更。

验证与构建：

- `PhoneUseToolTest` 通过。
- `:app:assembleGithubRelease` 成功，耗时 6 分 14 秒。
- 产物：`dist/baihub-3.3.1-arm64-v8a-同步上游20261122-f60c318a.apk`（16,531,241 字节）。
- SHA-256：`BA6105C656485FA2EAA763FF2E422FA72EB9F37747921AB78ADF60867D865A32`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `198`，versionName `3.3.1`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：本次任务完成后将合并提交和本记录推送到 `origin/master`。

## 2026-11-20 01:30

任务：同步上游新提交，处理助手删除逻辑冲突，构建 Release arm64-v8a APK 并推送。

上游同步：

- 合并上游提交 `2cd6acac`：修复开启 VPN 时应用内更新包无法下载。
- 合并上游提交 `a8508e23`：修复 Android 9/10 导入文件名含 `#` 的 DeepSeek 附件时崩溃。
- 合并上游提交 `ce0e3607`：允许删除内置默认助手，但至少保留一个。
- 合并上游提交 `a9e9e53a`：移除自动关闭未使用模板 Issue 的工作流。
- 合并上游提交 `1ed0a77c`：新增商汤日日新图标并扩展 NVIDIA 匹配。
- 合并上游提交 `358e2931`：升级 bettertext 至 v0.1.6。
- 合并提交：`0dee6274`，版本保持 `3.3.0 (197)`。

冲突处理：

- `AssistantVM.kt` 出现内容冲突；已合并双方逻辑。
- 保留上游“至少保留一个助手”的检查，同时使用应用级作用域完成删除后的清理。
- 只有助手实际删除成功后才删除对应的自定义提示词、记忆、对话和未被其他助手复用的背景图。
- 复制助手时继续复制 Baihub 自定义提示词。

验证与构建：

- `DeepSeekImporterTest` 通过。
- `:app:assembleGithubRelease` 成功，耗时 9 分 54 秒。
- 产物：`dist/baihub-3.3.0-arm64-v8a-同步上游20261120-0dee6274.apk`（16,527,657 字节）。
- SHA-256：`2C1112920250A0D46B236A878EF8515E35C64BF757F3B85300C24B68A98B5272`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `197`，versionName `3.3.0`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：本次任务完成后将当前提交推送到 `origin/master`。

## 2026-11-18 00:22

任务：同步上游新提交，兼容 Baihub 二开，构建 Release arm64-v8a APK 并推送。

上游同步：

- 合并上游提交 `63a5192d feat(chat): 消息概览标出上下文压缩点`。
- 合并上游提交 `41d77f1e feat(quickstart): 新增快速入门页和未配置模型提示卡片`。
- 合并提交：`9e0e2988`。
- 上游两个提交与 Baihub 当前源码无冲突，版本仍为 `3.3.0 (197)`。

兼容检查：

- 保留包名 `me.baicha.baihub`、显示名 `Baihub`、仅 `arm64-v8a`。
- 快速入门路由与 Baihub 已有自定义页面路由共存。
- 对话地图的压缩检查点与 Baihub 现有概览、Emoji 搜索和滚动逻辑共存。
- DeepSeek 导入、`baihub_backup_*.zip` 命名、Emoji 字体、聊天背景和设置页二开内容均保留。

验证与构建：

- `:app:assembleGithubRelease` 成功，耗时 6 分 24 秒。
- 产物：`dist/baihub-3.3.0-arm64-v8a-同步上游20261118-9e0e2988.apk`（16,522,551 字节）。
- SHA-256：`10F4F9BC51AE1AB57A7148EF8CF4E0F384A87D01264D09676F1D54D5AF479FDA`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `197`，versionName `3.3.0`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：本次任务完成后将当前提交推送到 `origin/master`。

## 2026-11-17 02:55

任务：同步上游 `3.3.0`，检查 Baihub 二开兼容，构建 Release arm64-v8a APK 并提交。

上游同步：

- 合并上游 12 个提交，发布版本由 `3.2.0 (196)` 升级到 `3.3.0 (197)`。
- 新增助手回复按段落拆分气泡、Gemini `thoughtSignature` 兼容、DeepSeek TTS/ASR、DeepSeek 聊天记录导入、本地工作区共享存储挂载和安全模式超大字段清理。
- 修复测试连接弹窗自动关闭、后台任务长命令无法滚动等问题。
- 合并提交：`9afce961`。

兼容检查：

- 保留包名 `me.baicha.baihub`、显示名 `Baihub`、仅 `arm64-v8a` 和关闭 universal APK。
- 保留 Baihub 的 `baihub_backup_*.zip` 导出命名。
- 保留聊天阴影、背景遮罩、Emoji 字体、透明设置顶栏和聊天背景轮换字段。
- 上游新增的段落气泡设置、Emoji 助手名称、DeepSeek 导入和设置页改动均与 Baihub 二开内容共存。
- 数据库升级到 v34，新增工作区共享存储挂载字段；使用 Room 自动迁移。
- GitHub 渠道新增共享存储所需的 `MANAGE_EXTERNAL_STORAGE` 权限。

验证与构建：

- AI 模块测试通过。
- DeepSeek 导入、段落拆分、背景设置、设置序列化、备份路径和本地文件修复相关测试通过。
- 数据库 v34 Android 测试代码编译成功。
- `WorkspaceStorageMountTest` 中 2 项仅在 Windows 上失败：Windows 把 `/sdcard` 解释为当前盘符路径；对应 Android 路径规范化实现未修改。
- 新增工作区挂载及路径解析测试单独通过。
- `:app:assembleGithubRelease` 成功，耗时 53 秒。
- 产物：`dist/baihub-3.3.0-arm64-v8a-同步上游3.3.0-9afce961.apk`（16,472,887 字节）。
- SHA-256：`E3F870575E982D5EF94DD57B10AF0C94C8728A281981E4739EB054889C8D0231`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `197`，versionName `3.3.0`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：未推送 GitHub。

## 2026-11-15 23:38

任务：同步上游新提交，兼容 Baihub 二开，构建 Release arm64-v8a APK 并推送。

上游同步：

- 合并上游提交 `7677f649 fix(phone-use): 后台生成期间由悬浮窗保持亮屏`。
- 合并上游提交 `90ef90b7 feat(ai): Vertex 服务账号支持 Interactions API`。
- 合并提交：`6a04c73d`。
- 两个上游提交与 Baihub 当前源码无冲突。
- Vertex Interactions API 变更已保留在 Baihub，悬浮窗亮屏逻辑与现有 Phone Use 功能兼容。

验证与构建：

- `InteractionsApiTest` 通过。
- `:app:assembleGithubRelease` 成功，耗时 6 分 16 秒。
- 产物：`dist/baihub-3.2.0-arm64-v8a-同步上游20261115-6a04c73d.apk`（16,422,363 字节）。
- SHA-256：`D4DE847BED823B172942EED4B69D77859A9374DED7EE443DF559E89710F4A3C8`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `196`，versionName `3.2.0`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：本次任务完成后将当前提交推送到 `origin/master`。

## 2026-11-15 22:56

任务：按用户要求回退聊天侧栏与对话地图预测返回功能提交 `c498375a`。

处理：

- 使用 `git revert c498375a` 生成回退提交，没有改写或删除已有提交历史。
- 回退提交：`c88e7083 Revert "feat:完善聊天侧栏与地图预测返回"`。
- 回退涉及的 6 个文件与功能提交前完全一致。
- 侧栏、对话地图重新恢复为此前的普通返回处理。

验证与构建：

- `:app:assembleGithubRelease` 成功，耗时 5 分 10 秒。
- 产物：`dist/baihub-3.2.0-arm64-v8a-回退聊天预测返回-c88e7083.apk`（16,421,067 字节）。
- SHA-256：`DB82A584775540A025136ECF726A874D8EF9F82F449F368E58754734163FCD32`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `196`，versionName `3.2.0`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：未推送 GitHub。

## 2026-11-15 22:33

任务：完善聊天侧栏和对话地图的预测返回，并为后续排查保留可回退提交与 APK。

实现：

- 在聊天页建立统一的预测返回协调器，同一时间只处理一个本地返回层。
- 返回优先级固定为：对话地图 → 侧栏 → Navigation 3 页面返回。
- 侧栏和对话地图原先只切换布尔值的普通 `BackHandler` 已移除，改用 `PredictiveBackHandler` 的系统进度流。
- 系统返回手势会直接驱动侧栏进度或 `previewProgress`，支持完整返回和中途取消。
- 手势开始时先停止正在进行的动画并记录当前进度，避免重新开始时跳变。
- 完整返回后将对应界面状态设为关闭；中途取消时平滑恢复到完全打开。
- 系统预测返回期间会暂停侧栏和地图的自定义指针拖动，避免两套手势同时修改动画状态。
- 从侧栏进入设置、对话、助手、历史等任一页面前先关闭侧栏，防止侧栏状态在返回聊天页时重新参与返回事件竞争。
- 新增进度映射单元测试，覆盖起点、完成、中间进度和越界进度。

验证与构建：

- `spotlessApply` 成功。
- `ChatPredictiveBackTest` 通过。
- `:app:assembleGithubRelease` 成功，耗时 5 分 35 秒。
- 功能提交：`c498375a feat:完善聊天侧栏与地图预测返回`。
- 产物：`dist/baihub-3.2.0-arm64-v8a-聊天侧栏与地图预测返回-c498375a.apk`（16,420,587 字节）。
- SHA-256：`3356273D927895F803C995A0EF977728D2458EB6BA3AD654B841A06A58E0BE9A`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `196`，versionName `3.2.0`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：当前没有连接设备，尚未真机验证侧栏和对话地图的完整返回、中途取消及从侧栏进入设置后的页面返回。未推送 GitHub。

## 2026-11-14 02:15

任务：同步上游新提交，检查 Baihub 二开兼容性，构建 Release arm64-v8a APK 并本地提交。

上游同步：

- 合并上游提交 `c1c3c4d1`：数据库升级到 v33，为 `message_node` 增加 `(conversation_id, node_index)` 复合索引。
- 合并上游提交 `3adeba47`：请求体日志只在 Debug 构建打印。
- 合并上游提交 `66149047`：自动压缩上下文默认开启。
- 合并上游提交 `64452581`：手机使用截图用完后立即回收位图。
- 合并提交：`64b56d5f`。
- 上游版本仍为 `3.2.0 (196)`。

兼容检查：

- `Settings.kt` 是唯一与本地改动重叠的文件。上游修改 `enableAutoCompress`，本地聊天阴影、背景遮罩和 Emoji 字体字段均完整保留。
- 数据库 v32→v33 迁移只创建复合索引并删除旧索引，不修改表内数据。
- 自动压缩默认值变化不覆盖已保存设置；已有配置仍按保存值读取。
- 未发现需要额外修改 Baihub 二开功能的兼容问题。

验证与构建：

- `spotlessApply` 成功。
- `:app:compileGithubDebugAndroidTestKotlin` 成功，数据库迁移测试代码可正常编译。
- 当前没有连接 Android 设备，因此未实际执行 v32→v33 仪器测试。
- `SettingsFieldsTest`、`AssistantBackgroundTest` 通过。
- 完整 `:app:testGithubDebugUnitTest` 中 558 个测试有 7 个失败：6 个 `SettingsStoreTest` 和 1 个 `ProviderAccountManagerTest`，均为 Windows 下 DataStore 测试文件原子重命名 `IOException`；相关测试和 `PreferencesStore` 未被上游修改。
- `:app:assembleGithubRelease` 成功，耗时 58 秒。
- 产物：`dist/baihub-3.2.0-arm64-v8a-同步上游20261114-64b56d5f.apk`（16,421,163 字节）。
- SHA-256：`3C2734C1A8EB2B2A2BEF8E54EC5778257742BD70E68452DEFD3C2D5636C3B1A7`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `196`，versionName `3.2.0`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：本次未推送 GitHub。

## 2026-11-13 05:18

任务：调整多图轮换默认值，同步上游新提交，构建 Release arm64-v8a APK 并推送。

调整：

- 多图自动轮换默认开启。
- 默认轮换间隔由 `30s` 改为 `10s`。
- 默认淡入淡出时长由 `1000ms` 改为 `1500ms`。
- 同步更新无效旧值的回退值和对应单元测试。
- 按要求不迁移已有助手的已保存设置；此次修改只影响新助手、缺少相关字段的导入数据及后续默认值。

上游同步：

- 合并上游提交 `b10c1685 feat(phone-use): 将微信加入禁止操作的应用列表`。
- 上游提交只修改 `PhoneUseTool.kt` 的禁止操作应用列表，与 Baihub 二开内容无冲突。
- 合并提交：`32575f3b`。

验证与构建：

- `spotlessApply` 成功。
- `AssistantBackgroundTest` 通过，`:app:testGithubDebugUnitTest` 构建成功，耗时 6 分 26 秒。
- `:app:assembleGithubRelease` 成功，耗时 8 分 58 秒。
- 功能提交：`691fe807 feat:调整多图轮换默认值`。
- 产物：`dist/baihub-3.2.0-arm64-v8a-多图轮换默认值-691fe807.apk`（16,420,795 字节）。
- SHA-256：`32321883FE42214FF1A34292A64CC6B4D967E863FC2BF49D0C0CE36B609DD7B4`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `196`，versionName `3.2.0`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：本次任务完成后将当前本地提交推送至 `origin/master`。

## 2026-11-12 05:05

任务：推送本地尚未推送的提交。

结果：

- 将 `master` 的 15 个待推送提交推送到 `origin/master`。
- 远端分支由 `fca6ebed` 更新到 `98f718f2`。
- 推送后本地 `HEAD` 与 `origin/master` 均为 `98f718f21b3c1500ec6367c74fac1b93cedc725f`。
- 未修改应用源码或资源，未重新构建 APK。

备注：未跟踪目录 `highlight/` 保持原样，未删除、未修改、未提交。

## 2026-11-12 04:53

任务：修复头像裁剪后文件管理显示临时文件名的问题。

实现：

- 用户或助手选择头像后，在裁剪前记录原图片名。
- 显示名称去掉原文件最后一个后缀，并统一追加 `.jpg`，例如 `149654603_p0.png` 显示为 `149654603_p0.jpg`。
- 原文件无后缀时直接追加 `.jpg`；无法获取名称时回退为 `avatar.jpg`。
- 裁剪、UUID 实际文件名、`image/jpeg` MIME、数据库登记和备份逻辑保持原样。
- 裁剪回调改为等待头像文件复制完成后再删除临时文件，避免异步保存与临时文件清理竞争。
- 同名头像不会互相覆盖；实际路径通过 UUID 保持唯一，显示名称允许重复。

验证：

- `spotlessApply` 成功。
- 新增 `AvatarDisplayNameTest`，覆盖后缀替换、无后缀补全和名称缺失回退。
- `:app:assembleGithubRelease` 成功，耗时 4 分 22 秒。
- 功能提交：`addbfa75 fix:头像裁剪保留原文件名主体`。
- 产物：`dist/baihub-3.2.0-arm64-v8a-头像裁剪保留原名-addbfa75.apk`（16,420,855 字节）。
- SHA-256：`B921FEAD061A8A448B2956DB1CD1C95B1ADB1781786B29FB6982095EE1DF7066`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `196`，versionName `3.2.0`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：当前没有连接设备，尚未真机验证用户头像和助手头像裁剪后的显示名称。未推送。

## 2026-11-12 01:49

任务：统一 `fork.md` 记录顺序，并把规则同步到仓库级约定。

调整：

- 固定约定永久保持文件最上方。
- 所有任务记录按完成时间从新到旧排列，最新任务直接放在固定约定下方。
- 将相同排序规则写入 `AGENTS.md`，后续新增记录不再使用混合插入方式。
- 机械重排现有 87 条任务记录，未修改任何记录正文内容。

验证：

- 重排前后任务数量均为 87。
- 所有任务正文内容保持一致。
- 第一条记录为 `2026-11-12 01:30`，最后一条为 `2026-10-19 05:43`。
- 时间标题已全部按从新到旧排列。

备注：本次仅修改规则和文档，不构建 APK，也不自动创建提交。

## 2026-11-12 01:30

任务：为文件管理页面增加“上传、用户、未分类、各助手”动态分类。

实现：

- 分类顺序固定为：上传、用户、未分类，之后按助手列表当前排序依次显示每个助手。
- “上传”继续显示 upload 目录中的全部文件。
- “用户”只显示当前用户头像；“用户”标签动态使用侧栏昵称，昵称为空时显示 `user`。
- 每个助手分类显示该助手的本地头像和全部聊天背景图，兼容新版多图及旧版单图字段。
- “未分类”显示未被用户头像、助手头像或助手背景引用的文件。
- 图片被多个用户/助手复用时，会同时出现在多个分类；本地 URI 统一转换为 filesDir 下的相对路径后匹配。
- 助手改名、排序、增加或删除后分类自动同步；当前助手被删除时自动返回“上传”。
- “清理”按钮只在“上传”分类启用，避免在分类视图误删其他助手仍在使用的共享图片。
- 不修改数据库字段、文件目录或备份格式。

验证：

- `spotlessApply` 成功。
- `:app:compileGithubDebugKotlin` 成功，耗时 2 分 49 秒。
- `AssistantBackgroundTest`、`LocalFileUrlRepairTest`、`BackupPathRewriterTest` 全部通过。
- `:app:assembleGithubRelease` 成功，耗时 4 分 38 秒。
- 功能提交：`a2727a6a feat:文件管理按用户和助手分类`。
- 产物：`dist/baihub-3.2.0-arm64-v8a-文件按用户和助手分类-a2727a6a.apk`（16,416,131 字节）。
- SHA-256：`5C06D38BDCD362C58D51CDB2A12D8C48518329F00981D93696F065C3C27DFECC`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `196`，versionName `3.2.0`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：当前没有连接设备，尚未真机验证助手排序、昵称更新、共享图片重复分类和空分类显示。未推送。

## 2026-11-12 00:58

任务：调整固定约定中本地提交和 APK 构建的触发条件。

规则更新：

- 只有修改应用源码、资源或新增/调整功能后，才默认创建本地提交并构建 APK。
- 纯文档、规则、方案分析、代码检查和排查不自动提交或构建。
- 同步更新 `AGENTS.md`，确保仓库级操作规则与 `fork.md` 一致。

备注：本次仅修改规则文档，不构建 APK，也不自动创建提交。

## 2026-11-12 00:46

任务：把“开始修改前必须先确认需求和根因”加入仓库固定约定。

规则更新：

- `AGENTS.md` 要求修改代码前先给出方案，并等待用户明确确认；需求、视觉目标和排查问题时的根因必须完全明确后才能开始。
- `fork.md` 固定约定同步加入相同要求，避免只写在一个文件中。

验证：

- 规则提交：`eb68a3dd docs:要求确认后再开始实施`。
- `:app:assembleGithubRelease` 成功，耗时 3 分 45 秒。
- 产物：`dist/baihub-3.2.0-arm64-v8a-确认后实施规则-eb68a3dd.apk`（16,411,131 字节）。
- SHA-256：`F7737B85562F335D75011ECA90B30E3D473D02EF685BE20D772A75A630F780E9`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `196`，versionName `3.2.0`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：本次只修改仓库规则，不改变应用运行逻辑。未推送。

## 2026-11-12 00:34

任务：修复文件管理悬浮卡片在模糊和玻璃模式下都出现的浅色矩形背景。

原因：

- Haze 的模糊和玻璃模式都会在效果内部绘制自己的材料背景。
- 开启效果时卡片外层背景被设为透明，Haze 材料背景与圆角卡片底色范围不一致，便显露出浅色矩形。
- 关闭效果时只使用外层圆角 `Surface` 填色，所以没有矩形。

修复：

- 卡片外层始终保留统一、圆角的主题底色，并继续绘制描边和阴影。
- Haze 改为透明背景的独立叠加层，只负责模糊或玻璃视觉效果，不再自行铺设材料底色。
- 修正共享 `chatInputHaze` 的模糊分支，使其实际使用调用方传入的 `containerColor`。
- 保留 32dp 圆角、淡描边、大标题动画和“上传”筛选行布局。

验证：

- `spotlessApply` 成功。
- `:app:compileGithubDebugKotlin` 成功，耗时 2 分 35 秒。
- `:app:assembleGithubRelease` 成功，耗时 4 分 25 秒。
- 功能提交：`66a1d89b fix:调整文件管理卡片Haze底色`。
- 产物：`dist/baihub-3.2.0-arm64-v8a-文件管理卡片Haze底色修复-66a1d89b.apk`（16,411,915 字节）。
- SHA-256：`6862A983C78231147C8B64BE7B79B78B25D3EB083977F04AC113AD221FDCA54F`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `196`，versionName `3.2.0`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：当前没有连接设备，需用户真机确认模糊和玻璃模式下浅色矩形是否消失。未推送。

## 2026-11-11 23:49

任务：为文件管理悬浮卡片增加描边，并修复卡片内部明显的矩形浅色区域。

原因：

- Haze 背景效果和顶栏内容之前放在同一个 `Surface` 中，效果层可能把内部内容的绘制区域叠加成一块矩形浅色区域。

修复：

- 将卡片拆成独立背景层和内容层：背景层负责 32dp 圆角、模糊/玻璃、阴影和描边，顶栏内容作为独立图层叠加在上方。
- 增加 1dp 淡描边，颜色使用主题的 `outlineVariant`，亮色和暗色模式自动适配。

验证：

- `spotlessApply` 成功。
- `:app:compileGithubDebugKotlin` 成功，耗时 2 分 48 秒。
- `:app:assembleGithubRelease` 成功，耗时 4 分 18 秒。
- 功能提交：`95653493 fix:修复文件管理悬浮卡片背景层`。
- 产物：`dist/baihub-3.2.0-arm64-v8a-文件管理悬浮卡片描边与背景修复-95653493.apk`（16,411,747 字节）。
- SHA-256：`916D0A5AD6774D027B66E1DC0868FD8765E2A8C5DCC79E3F710826A03C86F18B`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `196`，versionName `3.2.0`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：当前没有连接设备，尚未真机验证描边、模糊/玻璃图片内容取样和滚动流畅度。未推送。

## 2026-11-11 23:32

任务：将文件管理页面顶栏改为跟随输入栏背景效果的 32dp 圆角悬浮卡片。

实现：

- 工具栏、大小标题、“上传”文件夹筛选行合并到同一张悬浮卡片。
- 卡片使用 `32dp` 圆角、8dp 外边距和 6dp 阴影，不添加明确描边。
- 顶栏卡片直接复用输入栏的 `chatInputHaze`：开启“模糊”时使用相同模糊，开启“玻璃”时使用相同 Material 3 玻璃样式；关闭背景效果时使用主题自适应实色背景。
- 文件网格可在滚动时经过卡片下方，并通过 Haze source 为卡片提供真实模糊背景。
- 保留现有大标题展开、收起、淡出和“上传”筛选行固定位置逻辑。
- 内部顶栏关闭自身状态栏 inset，由外层卡片容器统一处理状态栏和悬浮边距。

验证：

- `spotlessApply` 成功。
- `:app:compileGithubDebugKotlin` 成功，耗时 2 分 58 秒。
- `:app:assembleGithubRelease` 成功，耗时 5 分 43 秒。
- 功能提交：`e9d8e2e9 feat:文件管理顶栏改为悬浮卡片`。
- 产物：`dist/baihub-3.2.0-arm64-v8a-文件管理悬浮顶栏-e9d8e2e9.apk`（16,411,783 字节）。
- SHA-256：`3FE1FA5FC05DE3786C2CDAEFD3D7C77DAE9DEFF1E6CC302E1FF9FC2B6FF58120`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `196`，versionName `3.2.0`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：当前没有连接设备，尚未真机验证展开/收起、模糊/玻璃切换和大量图片滚动流畅度。未推送。

## 2026-11-11 01:39

任务：将 Baihub 固定开发约定写入仓库级规则，并按新规则整理、提交和构建当前背景动画改动。

规则：

- 在 `AGENTS.md` 新增 `Baihub Fork Rules`，固定方案、记录、本地提交、禁止主动推送和同步上游、禁止上游 PR、仅 Release arm64-v8a、版本跟随上游、构建和 APK 命名等要求。
- 明确 APK 名称中的提交 ID 是包含实际代码的功能提交 ID，构建记录和文档更新使用单独提交。

本地提交：

- `f54d9cf2 docs:建立Baihub固定开发规则`
- `0bc3eb75 feat:完善背景轮换动画与预加载`
- 功能提交包含淡入淡出 300–2000ms 档位、布局说明、背景下一张预加载，以及匹配 `Scale.FILL`、`Precision.INEXACT` 的 Coil 缓存键修复。

验证：

- `AssistantBackgroundTest` 通过。
- `:app:assembleGithubRelease` 成功，耗时 3 分 48 秒。
- 产物：`dist/baihub-3.2.0-arm64-v8a-背景轮换与预加载-0bc3eb75.apk`（16,410,595 字节）。
- SHA-256：`F94FF18118815B75335D913142129B46508970E76E7E14B1A128B7F0C7C388AD`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `196`，versionName `3.2.0`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：当前没有连接设备，真机动画表现以用户后续测试为准。未推送。

## 2026-11-11 01:21

任务：修复背景预加载在 300ms 淡入淡出下仍重复黑屏的问题。

原因：

- 预加载请求虽与显示请求使用相同 URL 和像素尺寸，但未显式设置缩放与精度参数。
- `AsyncImage` 显示时会为 `ContentScale.Crop` 自动补充 `Scale.FILL`，并补充 `Precision.INEXACT`，导致预加载和实际显示的 Coil 内存缓存键不一致。
- 预加载结果因此无法被轮换显示直接命中；300ms 淡出结束后新图仍在重新加载，便出现稳定可见的黑屏。

修复：

- 预加载请求显式设置 `Scale.FILL` 和 `Precision.INEXACT`，与 `AsyncImage` 的实际显示请求保持一致。
- 继续复用相同 URL、背景区域像素尺寸和请求参数，不修改图片裁剪或显示逻辑。

验证：

- `spotlessApply` 成功。
- `AssistantBackgroundTest` 通过。
- `:app:assembleGithubRelease` 成功，耗时 5 分 56 秒。
- 产物：`dist/baihub-3.2.0-arm64-v8a-背景预加载缓存命中修复.apk`（16,410,595 字节）。
- SHA-256：`9D62385F9ED2DF3613891D535338DB12AFAFCBA76BB7A06EAB2C993D1B8346C2`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `196`，versionName `3.2.0`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：当前没有连接设备，尚未做真机 300ms 连续轮换验证。未提交、未推送。

## 2026-11-11 01:05

任务：为多图聊天背景增加下一张预加载机制。

实现：

- 当前背景图片成功加载后，立即通过 Coil 在后台预加载下一张，不等待淡入淡出结束。
- 预加载和正式显示共用同一图片请求构造器，并使用相同的背景区域像素尺寸，确保能够复用 Coil 内存缓存。
- 同一时间只预加载下一张，不会一次性加载全部图片。
- 只有多图且开启轮换、应用位于前台时才预加载；单图、关闭轮换或离开聊天页时不执行。
- 图片列表、顺序、当前索引或背景区域尺寸变化时会自动重新计算并预加载正确的下一张。
- 预加载失败会被忽略，不阻塞当前背景；实际轮换时仍按正常流程加载。
- 显示继续使用原版的 `ContentScale.Crop` 等比缩放与裁剪，不改变图片比例和最终画面。

验证：

- `spotlessApply` 成功。
- `:app:compileGithubDebugKotlin` 成功，耗时 2 分 37 秒。
- `AssistantBackgroundTest` 通过。
- `:app:assembleGithubRelease` 成功，耗时 4 分 15 秒。
- 产物：`dist/baihub-3.2.0-arm64-v8a-背景预加载.apk`（16,410,199 字节）。
- SHA-256：`36F41D64FA0621962FCE1D5FABD5A4B2BF388440029A8882461D7BA142CFA935`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `196`，versionName `3.2.0`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：当前没有连接设备，尚未做真机本地图片、慢速网络图片和快速切页验证。未提交、未推送。

## 2026-11-11 00:40

任务：将背景轮换“淡入淡出”档位调整为 300–2000ms，并确认当前多图背景的图片加载策略。

实现：

- 淡入淡出滑块改为 300–2000ms，每 100ms 一档，共 18 档。
- 默认值继续为 1000ms；旧存档或超出范围的值自动回退到 1000ms。
- 其余轮换、备份和原版兼容逻辑不变。

加载策略结论：

- 当前不会一次性组合并加载全部背景图。
- 静止时通常只组合当前显示图片；轮换发生时才同时保留旧图并创建新图，新图在该时刻开始加载。
- 没有主动预加载下一张图片；之前显示过的图片可能由 Coil 内存或磁盘缓存直接复用。

验证：

- `spotlessApply` 成功。
- `AssistantBackgroundTest` 通过，档位与非法值回退测试已更新。
- `:app:assembleGithubRelease` 成功，耗时 5 分 8 秒。
- 产物：`dist/baihub-3.2.0-arm64-v8a-淡入淡出300至2000ms.apk`（16,408,775 字节）。
- SHA-256：`109EF30FE56DC92F9F9CF472F6A6043398132CB92AB5EEB900462BB5F3C15C87`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `196`，versionName `3.2.0`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：当前没有连接设备，尚未做真机滑块操作和动画验证。未提交、未推送。

## 2026-11-11 00:21

任务：为助手背景轮换增加“淡入淡出”时长档位，并调整“轮换间隔”的标题与说明布局。

实现：

- 每个助手新增 `backgroundRotationFadeMillis`，默认 1000ms。
- 淡入淡出滑块范围为 100–1400ms，每 100ms 一个档位，共 14 档。
- “轮换间隔”和“淡入淡出”均使用大标题、下方小字说明，右上角显示当前值。
- 聊天页背景轮换动画直接使用所选淡入淡出时长。
- 旧设置和旧备份没有该字段时自动使用 1000ms；新字段随现有设置备份，原版会忽略该字段，不影响双方导入。

验证：

- `spotlessApply` 成功。
- `:app:compileGithubDebugKotlin` 成功，耗时 2 分 21 秒。
- `AssistantBackgroundTest` 通过，覆盖默认值、14 个档位、非法值回退和 JSON 序列化。
- `:app:assembleGithubRelease` 成功，耗时 5 分 45 秒。
- 产物：`dist/baihub-3.2.0-arm64-v8a-背景淡入淡出档位.apk`（16,408,779 字节）。
- SHA-256：`34672ABB6882B2376B2A8F117765B8596ECC36B0350FAA35AC3D02DDAB636FB7`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `196`，versionName `3.2.0`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：当前没有连接设备，尚未做真机滑块操作和动画时长切换验证。未提交、未推送。

## 2026-11-10 23:52

任务：同步上游 `3.2.0` 新提交，兼容 Baihub 二开功能，构建 Release arm64-v8a APK 并提交到 GitHub。

上游同步：

- 已合并上游 `055faeb3..90269e39` 的 5 个提交。
- 上游版本更新为 `3.2.0 (196)`。
- 新增可用模型面板手动刷新。
- 修复 Mistral 推理模型多轮对话返回 422 的问题。
- 同步 OpenAI/Mistral 消息转换、流式解析、提供商详情页和 README 更新。

兼容处理：

- 本次 Git 自动合并成功，没有文本冲突。
- `app/build.gradle.kts` 保留 Baihub 的 `me.baicha.baihub` 包名和仅 `arm64-v8a` 配置，同时采用上游 `3.2.0 (196)` 版本号。
- 提供商详情页自动合并后，Baihub 原有界面调整与上游模型手动刷新入口同时保留。
- 自定义提示词、多图背景、Emoji 字体、文件路径修复和备份兼容代码未被此次合并且未删除。

验证：

- `spotlessApply` 成功。
- `:app:compileGithubDebugKotlin` 成功，耗时 1 分 28 秒。
- 上游 `ChatCompletionsMistralContentTest`、`ChatCompletionsRequestMessageTest` 通过。
- 二开 `AssistantBackgroundTest`、`LocalFileUrlRepairTest`、`BackupPathRewriterTest`、`ContinuationHintTest` 全部通过。
- `:app:assembleGithubRelease` 成功，耗时 5 分 6 秒。
- 产物：`dist/baihub-3.2.0-arm64-v8a-同步上游3.2.0与提供商刷新.apk`（16,407,263 字节）。
- SHA-256：`57944C763A4B0E616E9F87E75BA98B77D231371E44C88916E5AEFF42EC2BD5BB`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `196`，versionName `3.2.0`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：当前没有连接设备，尚未做真机验证。本次完成后提交并推送到 `origin/master`。

## 2026-11-10 21:02

任务：为助手多图聊天背景增加长按拖动排序，同步上游新提交并保持二开功能兼容，构建 Release arm64-v8a APK 后提交本地仓库。

实现：

- 多图聊天背景使用现有 `reorderable` 组件支持长按拖动排序；普通快速横向滑动仍用于浏览列表，只有长按图片主体后才进入拖动状态。
- 拖动过程中使用临时顺序，松手时才一次性写入助手设置，避免每次经过其他图片都触发保存。
- 拖动时提供触感和轻微缩放反馈，列表靠近边缘时支持自动滚动；只有一张背景图时不启用排序。
- 右上角删除按钮继续保持独立点击区域和二次确认，不参与拖动。
- 新顺序直接保存到现有有序字段 `backgroundImages`，无需修改数据库或备份格式；第一张图继续同步到旧字段 `background`，保证导回原版时仍显示首图。
- 增加中英文“长按背景图可调整顺序”提示。

上游同步：

- 已合并上游 `055faeb3`，新增上游 Phone Use、按上下文占用比例自动压缩、回合中途续接提示、Claude 思考块签名修复、用户 CA 信任和快捷消息更新等功能。
- `ChatRequestFactory.kt` 冲突按保留双方处理：二开自定义提示词追加逻辑与上游上下文续接提示同时保留。
- `AppModule.kt` 冲突按保留双方处理：二开本地文件路径修复、自定义提示词仓库与上游 Phone Use 管理器同时保留；`LocalTools` 使用上游新增的 6 个依赖参数。

验证：

- `spotlessApply` 成功。
- `:app:compileGithubDebugKotlin` 成功，耗时 4 分 8 秒。
- `AssistantBackgroundTest`、`LocalFileUrlRepairTest`、`BackupPathRewriterTest`、`ContinuationHintTest`、`SettingsFieldsTest` 全部通过。
- `:app:assembleGithubRelease` 成功，耗时 7 分 54 秒。
- 产物：`dist/baihub-3.1.2-arm64-v8a-多图背景长按排序与同步上游.apk`（16,402,283 字节）。
- SHA-256：`78FEC6AC82DF7E09B7D8429E80AB40D16E6F70595F7633739508383C79A74B6D`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `195`，versionName `3.1.2`，仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：当前没有连接设备，尚未做真机长按、拖动、边缘自动滚动和列表顺序持久化检查。未推送。

## 2026-11-10 05:22

任务：调整背景删除按钮、增加删除确认，并扩大自适应预览区域后构建 APK。

实现：

- 删除按钮视觉尺寸改为 28dp，图标改为 16dp，与图片上边和右边各保留 4dp；外层点击区域保持 44dp。
- 点击删除按钮后先显示二次确认弹窗，确认后才移除对应背景图。
- 最大背景预览区域由 220×140dp 调整为 330×210dp，继续按原图宽高比等比缩放且不裁剪。

验证：

- `:app:compileGithubDebugKotlin` 成功。
- `AssistantBackgroundTest` 和 `LocalFileUrlRepairTest` 定向测试成功。
- `spotlessApply` 成功。
- `:app:assembleGithubRelease` 成功，耗时 4 分 13 秒。
- 产物：`dist/baihub-3.1.2-arm64-v8a-背景删除确认与放大预览.apk`（16,328,230 字节）。
- SHA-256：`7CA6A7EF92FBE39916D2FB1651F4F52BFB7CDADF834177FA5F1AAA0DADD8732D`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `195`，versionName `3.1.2`，native-code 仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：本次未推送 GitHub。

## 2026-11-10 05:04

任务：优化助手背景轮换与预览，并构建 Release arm64-v8a APK。

实现：

- 背景轮换淡入淡出时长由 700ms 调整为 1000ms。
- 背景选择器按原图宽高比计算预览尺寸，最大展示区域为 220×140dp，保持比例且不裁剪。
- 图片加载前暂用 16:9 比例，加载成功后平滑切换到真实比例。
- 每张图片的删除按钮视觉尺寸缩小为 22dp、图标 14dp，同时保留 40dp 点击区域和边缘留白。

验证：

- `:app:compileGithubDebugKotlin` 成功。
- `AssistantBackgroundTest` 和 `LocalFileUrlRepairTest` 定向测试成功。
- `spotlessApply` 成功。
- `:app:assembleGithubRelease` 成功，耗时 4 分 17 秒。
- 产物：`dist/baihub-3.1.2-arm64-v8a-自适应背景预览与1000ms轮换.apk`（16,326,578 字节）。
- SHA-256：`F53EB97B17A16E796541326FCC3CF37D2DCFB3CD0E78DA0ED757D9F9C53A9AA8`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `195`，versionName `3.1.2`，native-code 仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：本次未推送 GitHub。

## 2026-11-10 04:34

任务：构建助手多图背景轮换 Release arm64-v8a APK。

验证：

- `:app:assembleGithubRelease` 成功，耗时 6 分 8 秒。
- 产物：`dist/baihub-3.1.2-arm64-v8a-助手多图背景轮换.apk`（16,326,074 字节）。
- SHA-256：`9AD603DCE99508077D072DBB8E7728E0413BBDE66DFCC3460D4F06C62247B95B`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `195`，versionName `3.1.2`，native-code 仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：本次未推送 GitHub。

## 2026-11-10 04:22

任务：为每个助手增加多图背景和自动轮换，不设置图片数量上限。

实现：

- `Assistant` 新增 `backgroundImages`、`backgroundRotationEnabled` 和 `backgroundRotationIntervalSeconds`，保留旧 `background` 字段作为兼容回退。
- 背景选择器支持图库批量添加、URL 添加、逐张删除、清空全部，并使用横向缩略图列表管理任意数量背景。
- 多图时可开启自动轮换，间隔滑块固定为 3、5、8、10、15、30 秒以及 1、5、15、30 分钟。
- 聊天页按列表顺序轮换，使用 700ms 淡入淡出；离开聊天页或应用进入后台时暂停计时。
- 动态渐变背景开启时忽略图片轮换；背景透明度和全局遮罩继续作用于所有图片。
- 旧设置和备份缺少新字段时自动使用单图；导出时旧字段同步为第一张图，保持原版 RikkaHub 兼容。
- 删除或替换背景时只清理不再被任何助手引用的本地文件。
- `BAIHUB.md` 已补充多图背景差异说明。

验证：

- `:app:compileGithubDebugKotlin` 成功。
- `AssistantBackgroundTest` 和 `LocalFileUrlRepairTest` 定向测试成功，覆盖旧 JSON、轮换档位、序列化往返、备份路径修复和多图映射。
- `spotlessCheck` 成功。

备注：本次未构建 APK，未推送 GitHub。

## 2026-11-07 21:36

任务：将上游 `3.1.2` 同步合并、二开兼容修改、构建记录及本次推送记录推送到 Baihub GitHub 仓库。

备注：只推送 `origin/master`，不向上游提交 PR，也不修改上游仓库。

## 2026-11-07 21:33

任务：同步合并上游 `3.1.2` 更新，兼容 Baihub 二开功能并构建 Release arm64-v8a APK。

同步：

- 获取并合并上游 `dfbe9a08..fe5a28f9` 的 11 个提交，版本升级为 `3.1.2 (195)`。
- 新增聊天左滑消息概览、会话菜单、Markdown/图片另存为与分享、世界书条目拖拽排序。
- 新增 SSH 跳板机、历史图片压缩缓存、收藏模型去重和删除对话时同步删除收藏。
- 更新 baseline profile、Markdown 依赖、微软兔子欢迎页图标及多语言资源。

冲突处理：

- `ChatList.kt`：采用上游的滑动概览与多选架构，继续使用共享的顶部渐隐实现；在 `ChatListPreview.kt` 补回搜索框 Emoji 输入转换。
- `ChatPage.kt`：保留 Baihub 的缩放式侧栏、透明顶栏、标题 Emoji 和自定义提示词入口，同时接入上游概览、导出和删除会话菜单。
- `ConversationExport.kt`：采用上游 Markdown/图片保存与分享流程，保留导出图片标题的 Emoji 字体。
- `PromptPage.kt`：继续使用 Baihub 的独立世界书编辑页，不恢复旧弹窗；把上游拖拽排序迁移到 `LorebookEditorPage.kt`，并保留全屏输入和 Emoji 支持。
- `BAIHUB.md` 的当前版本更新为 `3.1.2 (195)`。

验证：

- `:app:compileGithubDebugKotlin` 成功。
- `:ai:testDebugUnitTest` 成功。
- 后台任务、会话收件箱、会话管理、记忆整理、浮动窗口和语音会话定向测试成功。
- `:app:assembleGithubRelease` 成功，耗时 6 分 27 秒。
- 产物：`dist/baihub-3.1.2-arm64-v8a-同步上游聊天概览与世界书排序.apk`（16,314,314 字节）。
- SHA-256：`A73074DC12E4C107DA993E83B58CC397545BC0A0593466FDEE97A3FB29FC48E8`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `195`，versionName `3.1.2`，native-code 仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：同步前保留本地标签 `pre-upstream-20261107-2`；合并提交为 `e2de22ab`。本次未推送 GitHub。

## 2026-11-07 02:16

任务：构建同步后的 Release arm64-v8a APK，并推送最新提交到 GitHub。

构建：

- 基于已完成的 Baihub 二开兼容合并版本构建，版本继续跟随上游 `3.1.1 (194)`。
- `:app:assembleGithubRelease` 成功，耗时 7 分 17 秒。
- 产物：`dist/baihub-3.1.1-arm64-v8a-同步上游后台Shell与聊天顶栏.apk`（16,293,030 字节）。
- SHA-256：`9D4ED34463317728E26DD64945E445B80FEBE8912418E8AFEEF78B90296F6904`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `194`，versionName `3.1.1`，native-code 仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：本次任务完成后按用户要求推送到 GitHub。

## 2026-11-07 02:07

任务：同步合并上游新提交，按用户选择的方案 A 处理冲突并保持 Baihub 二开功能兼容。

同步：

- 获取并合并上游 `1ad51511..dfbe9a08` 的 8 个提交。
- 上游新增后台 Shell 命令、后台任务面板和会话收件箱；聊天顶部按钮新增滚动后出现的浮动胶囊。
- 推荐提供商改为精简描述，并增加已添加状态、固定 ID 和重复添加保护。
- 更新 Workspace 进程清理、Markdown 依赖、models.dev 刷新周期及 Web 导出相关逻辑。
- 版本继续跟随上游 `3.1.1 (194)`。

冲突处理：

- `ChatPage.kt`：保留 Baihub 的缩放式侧栏、透明顶栏、Emoji 标题和自定义提示词快捷入口；左侧按钮接入上游浮动胶囊，点击仍打开缩放式侧栏；同时接入上游后台任务面板。
- `SettingProviderPage.kt`：保留 Baihub 的透明设置顶栏和 Emoji 字体；同时保留上游的提供商图标、精简描述、已添加状态和重复添加保护。
- 其余自动合并文件没有残留冲突标记或可见语义冲突。

验证：

- `:app:compileGithubDebugKotlin` 成功。
- `:ai:testDebugUnitTest` 成功。
- 后台任务、会话收件箱、会话管理、记忆整理、浮动窗口和语音会话相关定向测试成功。
- 完整 `workspace` 测试中的失败来自 Windows 不支持 `/bin/sh`、符号链接和 Unix 绝对路径；完整应用测试中有 7 个临时文件原子替换测试受当前 Windows 环境限制，均不是本次合并代码的编译错误。

备注：同步前保留本地标签 `pre-upstream-20261107`；合并提交为 `862f55df`。本次未构建 APK，未推送 GitHub。

## 2026-11-06 20:19

任务：同步合并上游新提交，保持 Baihub 二开功能兼容，构建 Release arm64-v8a APK 并推送。

同步：

- 获取并合并上游 `f958af6a..1ad51511` 的 2 个提交。
- 自定义余额查询新增 GET / POST 选择和 JSON 请求体，请求体支持模板变量。
- README 中 STA1N API 和 NaAPI 的赞助商说明改为中文。
- 合并由 Git 自动完成，没有文本或语义冲突；新增字段带默认值，旧设置和备份仍可读取。
- Baihub 的包名、显示名、透明顶栏、Emoji 字体和侧栏定制均保持，版本继续跟随上游 `3.1.1 (194)`。

验证：

- `:ai:testDebugUnitTest` 成功，包括上游新增的 POST JSON 请求体测试。
- `:app:assembleGithubRelease` 成功，耗时 5 分 16 秒。
- 产物：`dist/baihub-3.1.1-arm64-v8a-同步上游余额POST查询.apk`（16,079,568 字节）。
- SHA-256：`85DBF6FBC8821B9550E5029D78439975D3A362B136AED8F2F7D5C3DCAA3406DE`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `194`，versionName `3.1.1`，native-code 仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：同步前保留本地标签 `pre-upstream-20261106-2`；合并提交为 `cf7b0d29`。本次任务完成后按用户要求推送到 GitHub。

## 2026-11-06 03:19

任务：同步合并上游新提交，保持 Baihub 自定义功能兼容，构建 Release arm64-v8a APK 并推送。

同步：

- 获取并合并上游 `903e058b..f958af6a` 的 4 个提交。
- 对话压缩弹窗的保留消息数量改为可直接输入，并继续保留 Baihub 的 Emoji 输入转换。
- 推荐提供商新增 STA1N API 及图标匹配，更新相关 README 和赞助商资源。
- 合并由 Git 自动完成，没有文本或语义冲突；Baihub 的包名、显示名、透明顶栏、Emoji 字体和侧栏定制均保持。
- 版本继续跟随上游：`3.1.1 (194)`。

验证：

- `:app:assembleGithubRelease` 成功，耗时 5 分 45 秒。
- 产物：`dist/baihub-3.1.1-arm64-v8a-同步上游压缩参数与STA1N提供商.apk`（16,079,484 字节）。
- SHA-256：`C20026B6C694328F99344CCF7ADF7A0F6573AF0C40333618EDCEA53AC3D00853`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `194`，versionName `3.1.1`，native-code 仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：同步前保留本地标签 `pre-upstream-20261106`；合并提交为 `4d5d1bd2`。本次任务完成后按用户要求推送到 GitHub。

## 2026-11-02 19:09

任务：同步上游新提交，保持功能兼容，构建 Release arm64 APK 并推送。

同步：

- 获取并合并上游 `5ad19405..903e058b` 的 2 个提交。
- `20e9ddcc` 移除 Material Color Utilities Git 子模块，改为内置所需 Kotlin 源码。
- `903e058b` 在设置页顶部增加本地网络权限提示卡片，并补充各语言资源。
- 合并设置页时同时保留 Baihub 透明顶栏遮罩和上游权限提示；所有语言的应用名仍为 `Baihub`。
- 旧子模块工作目录在合并前完整移动到 `D:\0AI\BaiCha\Rikkahub\Baihub-material-color-utilities-backup-20261102`，避免未跟踪文件覆盖，未删除备份。
- 版本继续跟随上游：`3.1.1 (194)`。

验证：

- `:app:compileGithubDebugKotlin` 成功。
- `:app:assembleGithubRelease` 成功，耗时 5 分 36 秒。
- 产物：`dist/baihub-3.1.1-arm64-v8a-同步上游Material源码与网络权限提示.apk`（15,999,144 字节）。
- SHA-256：`37E103F68532ABBBFA19B3554973ADBA14B801BE49037A1D0BD81F6854B8DFBD`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `194`，versionName `3.1.1`，native-code 仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：合并提交为 `13f1c10b`；本次任务完成后按用户要求推送到 GitHub。

## 2026-11-01 18:46

任务：同步上游新提交，保持 Baihub 功能兼容并构建 Release arm64 APK。

同步：

- 获取并合并上游 `a5db9c9b..5ad19405` 的 1 个提交：模型选择面板支持多关键词搜索。
- 上游重构了 `ModelList.kt` 和 `SettingProviderDetailPage.kt` 的筛选逻辑；合并后保留 Baihub 在提供方和模型名称上的 Emoji 字体覆盖。
- 版本继续跟随上游：`3.1.1 (194)`。

验证：

- `:ai:testDebugUnitTest` 成功，包括上游新增的 `ModelFilterTest`。
- `:app:compileGithubDebugKotlin` 成功。
- `:app:assembleGithubRelease` 成功，耗时 6 分 58 秒。
- 产物：`dist/baihub-3.1.1-arm64-v8a-同步上游模型多关键词搜索.apk`（15,997,456 字节）。
- SHA-256：`228F5096EEAEF4E086411D40AA50603A98AFE18187068A00373D04EF6265BCC6`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `194`，versionName `3.1.1`，native-code 仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：合并提交为 `31143284`。本次用户没有要求推送，因此仅保留在本地。

## 2026-10-29 18:00

任务：同步上游新提交，保持 Baihub 功能兼容，构建并推送最新仓库。

同步：

- 获取并合并上游 `a046505a..a5db9c9b` 的 1 个提交：Tinyfish 搜索支持可选 `purpose` 参数以提升结果质量。
- 上游改动只涉及 `search/src/main/java/me/rerere/search/TinyfishSearchService.kt`，与 Baihub 定制文件无重叠，无冲突。
- 版本继续跟随上游：`3.1.1 (194)`。

验证：

- `:search:testDebugUnitTest` 成功。
- `:app:compileGithubDebugKotlin` 成功。
- `:app:assembleGithubRelease` 成功，耗时 4 分 12 秒。
- 产物：`dist/baihub-3.1.1-arm64-v8a-同步上游Tinyfish搜索更新.apk`（16,002,604 字节）。
- SHA-256：`E2654177B717C2D6FC1D5EA45F91D4AFFE296F8DF7F5040825AAD9804B364140`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `194`，versionName `3.1.1`，native-code 仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：合并提交为 `b93a7878`；本次任务完成后按用户要求推送到 GitHub。

## 2026-10-29 17:47

任务：复核全屏编辑时中文一键输入引号、括号后光标跳位是否由代码或上游 Bug 导致。

结论：

- 撤回此前“属于上游 Bug”的判断；当前没有可复现证据证明 Baihub 或上游代码存在该功能缺陷。
- Compose 的 `BasicTextField(value: String)` 重载内部仍保存完整 `TextFieldValue`，会保留 selection 和 IME composition，只向外暴露 String；本地 `mutableStateOf` 也在输入回调中立即更新，满足 Compose 的即时回写要求。
- `EmojiVisualTransformation` 只增加字体 SpanStyle，不改变字符数量，并继续使用原 `OffsetMapping`，没有造成光标索引偏移。
- 重启手机后恢复正常，符合输入法或系统输入服务临时异常，而不是稳定的应用代码问题。
- String 重载在新版 Compose 中已标记为旧式 API，未来可迁移到 `TextFieldState + OutputTransformation` 以保持现代写法，但这不是当前已知 Bug，本次不修改。

备注：本任务仅复核，未修改代码。

## 2026-10-28 23:37

任务：删除明确无意义的 Android 模板单元测试。

实现：

- 删除 `app/src/test/java/me/rerere/rikkahub/ExampleUnitTest.kt`。
- 该测试只验证 `2 + 2 = 4`，与 Baihub 功能无关；其他业务、并发、持久化、备份和定制功能测试全部保留。
- 删除后应用单元测试总数为 515 项。

验证：

- `EmojiMarkdownTest`、`SystemPromptV2CompositionTest`、`CustomPromptExportTest` 共 9 项代表性测试通过。
- 未构建 APK，因为本次只删除测试模板，不改变应用产物。

备注：未推送。

## 2026-10-28 23:34

任务：审查现有 516 项单元测试中是否存在无意义或可以去除的测试。

结论：

- 明确可删除：`ExampleUnitTest` 只验证 `2 + 2 = 4`，属于 Android 项目模板残留，对 Baihub 没有回归保护价值。
- 不建议删除：Windows 下失败的 7 个 `SettingsStoreTest`、`ProviderAccountManagerTest` 测试覆盖真实并发写入、加载时序和持久化行为；应修复跨平台测试环境或按平台跳过，而不是移除测试。
- 不建议删除：备份路径、自定义提示词、世界书注入、Emoji Markdown、记忆、会话队列、设置迁移等定制功能测试均有实际行为覆盖。
- 可后续优化但不必删除：`ModelsDevAssetTest` 和 `DefaultProvidersTest` 对具体模型或默认服务配置有硬编码，存在随上游数据更新而失配的可能；可改用更稳定的代表性样本或参数化测试。
- `FakeMemoryDAO.kt`、`FakeConversationStore.kt` 是测试辅助代码，不计为独立测试。

备注：本任务仅审查，未删除或修改任何测试文件。

## 2026-10-28 23:30

任务：同步上游 `a7d1e6ef..a046505a` 的 7 个新提交，并保持 Baihub 自定义功能兼容。

同步与兼容：

- 合并上游 Markdown 到 BetterText 的重构、颜色代码色块、导出 SAF 修复、OpenAI 空 role 兼容、待审批工具可见和加号面板滚动修复。
- 解决 Markdown、悬浮聊天窗和翻译页的文本冲突，保留 Baihub 的 Emoji 字体、圆角菜单、可选择翻译结果等定制。
- 删除上游已移除的旧 `ui` Markdown 实现；新增 `EmojiMarkdown.kt`，在 BetterText 解析后的段落、标题、列表、表格、折叠块和链接节点中只标注 Emoji 字符。
- 普通文字、代码、代码块和自定义聊天字体保持原字体。

验证：

- `:app:compileGithubDebugKotlin` 成功。
- 新增 `EmojiMarkdownTest`，覆盖嵌套样式、链接、列表、表格、折叠块和代码排除，测试成功。
- 完整 `:app:testGithubDebugUnitTest` 共 516 项，新增测试及其中 509 项通过；7 个既有 DataStore 文件测试因 Windows 临时目录原子重命名失败，与本次合并功能无关。
- `:app:assembleGithubRelease` 成功，耗时 7 分 31 秒。
- 产物：`dist/baihub-3.1.1-arm64-v8a-同步上游BetterText并兼容功能.apk`（16,002,544 字节）。
- SHA-256：`B438308B2AC9E3BD2D312F411DA559E262489818D342246552EC8BDF4440ECB5`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `194`，versionName `3.1.1`，native-code 仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：本地合并提交为 `71da5319`，未推送。上游实验分支 `feat/background-shell` 未同步。

## 2026-10-28 23:01

任务：检查上游是否有新提交，不执行同步合并。

结果：

- 获取到上游 `a7d1e6ef..a046505a` 的 7 个新提交。
- `24a74227 refactor(markdown): 迁移至 BetterText 并保留文本选择与折叠交互`
- `e0914b20 feat(markdown): 颜色代码前显示色块`
- `a1c61c3c chore(baselineprofile): 移除 Markdown 性能对比用的基准测试`
- `79f4b6fb fix(export): 修复部分设备通过 SAF 导出文件时闪退`
- `1575d179 fix(openai): 兼容中转接口返回空 role 导致解析崩溃`
- `50bb5785 fix(message): 折叠思考链时保持待审批工具可见`
- `a046505a fix(chat): 加号面板主页面支持滚动，避免矮屏上压缩对话入口被挤出`
- 上游另有实验分支 `feat/background-shell`，比 `master` 多 2 个提交：后台运行 Shell 命令，以及命令结束后通过会话收件箱通知模型。该分支未合入上游 `master`。

备注：仅执行 `git fetch upstream`，未合并、未构建、未推送；当前项目文件没有同步上游。

## 2026-10-27 16:04

任务：扩大自定义 Emoji 字体在全应用中的覆盖范围，包括此前遗漏的全屏编辑界面。

实现：

- 在 `EmojiFont.kt` 增加统一的 Emoji `AnnotatedString`、`VisualTransformation` 和 `OutputTransformation` 工具，保留原有文字样式、密码转换和高亮区间。
- 覆盖普通输入框、新式 `TextFieldState` 输入框和全屏编辑：聊天输入及全屏输入、通用 `TextArea`、通用全屏内容编辑器、消息队列编辑、媒体生成提示词、工作区文件编辑。
- 覆盖聊天标题、助手名称、标签、快捷消息、模式注入、世界书、自定义提示词、记忆文件、搜索结果、翻译输入、图片生成、媒体生成、技能内容编辑、会话导出预览等用户内容。
- 覆盖用户可命名的主题、MCP、工作区、语音/媒体/TTS 提供方及模型列表展示。
- Emoji 字体继续只作用于 Emoji 字符范围，不改变普通文字、数字、等宽代码字体和自定义聊天字体。

验证：

- `:app:compileGithubDebugKotlin` 成功。
- `:app:assembleGithubRelease` 成功，耗时 6 分 34 秒。
- 产物：`dist/baihub-3.1.1-arm64-v8a-扩展Emoji字体覆盖范围.apk`（16,307,552 字节）。
- SHA-256：`C36B6F724925D41D9F8D0611D88FB8AE278A183C47D5A09B22D54556897A9126`。
- 校验：包名 `me.baicha.baihub`，versionCode `194`，versionName `3.1.1`，所有语言显示名均为 `Baihub`，native-code 仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。
- `spotlessCheck` 被上游已有文件 `common/src/main/java/me/rerere/common/http/JsonExpression.kt` 的格式问题阻断；本次没有批量格式化该无关文件。

备注：未提交、未推送。

## 2026-10-27 15:32

任务：定位 Noto Color Emoji 出现黑点和单侧脸红，而 Noto `COLRv1` 显示正常的原因。

结论：

- 不是 Baihub 的 Emoji 字体加载或颜色处理问题。应用只对 Emoji 字符范围替换 `FontFamily`，没有额外调色、裁剪或位图处理。
- 官方通用 `NotoColorEmoji.ttf` 使用 `CBDT/CBLC 3.0` 位图字体，每个 Emoji 是固定 136x128 PNG；`NotoColorEmoji-emojicompat.ttf` 使用 Android EmojiCompat 的 `CBDT/CBLC 2.0`，但两者的嵌入 PNG 数据逐字一致。
- 从通用版 CBDT 中直接提取 `😊` 和 `🥰` 的嵌入 PNG 后，单侧脸红和黑灰色污点已经存在于原始位图；对应的 Noto SVG 源图左右脸颊是对称的。
- `Noto-COLRv1.ttf` 使用 `COLR/CPAL` 矢量表，同尺寸渲染时没有上述位图缺陷，并能在不同字号下正常缩放。

建议：

- 当前设备优先使用 `Noto-COLRv1.ttf`。
- 如果以后需要兼容不支持 `COLRv1` 的设备，CBDT 回退应选择 `NotoColorEmoji-emojicompat.ttf`，不要优先使用通用 `NotoColorEmoji.ttf`；但 EmojiCompat 版本仍保留同一套位图画面，无法修复位图本身的黑点和不对称脸红。

备注：本任务仅诊断，未修改应用代码，未构建、未推送。

## 2026-10-26 18:24

任务：同步上游更新并构建 Release arm64-v8a APK。

同步：

- 获取并合并上游 `ad2c4430..a7d1e6ef`，共 2 个提交，无冲突。
- `2c4d1979 fix(quota):` 修复非英文系统下余额查询的数字格式错误。
- `a7d1e6ef docs:` 将 README 图标提升到 512x512。
- 合并后修正德语资源中的 `app_name`，由 `RikkaHub` 改为 `Baihub`，确保所有随包语言显示名一致。

验证：

- `:app:assembleGithubRelease` 成功，耗时 3 分 56 秒。
- 产物：`dist/baihub-3.1.1-arm64-v8a-同步上游更新.apk`（16,303,128 字节）。
- SHA-256：`BC6188956FC74D2A9E643D3BC98FB5B41BC7D3D09238B7A2123BF73022BDC67D`。
- 校验：包名 `me.baicha.baihub`，versionCode `194`，versionName `3.1.1`，所有语言显示名均为 `Baihub`，native-code 仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

备注：未推送。

## 2026-10-26 17:31

任务：准备当前官方最新版本的 Noto Color Emoji 和 Twemoji COLR 字体文件。

文件：

- `dist/emoji-fonts/NotoColorEmoji.ttf`：Noto Emoji 官方最新正式版本 `v2026-09-24-unicode18_0` 的 `2D/fonts/NotoColorEmoji.ttf`，10,730,124 字节。
- SHA-256：`15671215AB769FDC7162A045D56FD7D7E477C51B04E6B3C761D914D8FDD6CC44`。
- `dist/emoji-fonts/Twemoji-17.0.3-CBDT-FE0F.ttf`：使用 `Nerixyz/twemoji-colr-font v0.0.2` 构建流水线，基于 Twemoji 官方 `v17.0.3` 源素材生成 CBDT 字体，并补齐 Noto 同款 `U+FE0F` 变体选择符表；9,661,916 字节。
- SHA-256：`32207897634EA90AF8988DC73D7DCDA69A676AAC653694C46C6B02D63B394271`。

验证：

- 两个文件均为合法 TrueType 字体，字体名称分别为 `Noto Color Emoji` 和 `Twemoji CBDT`。
- 两个文件都使用 Android 兼容性更稳定的 `CBDT` / `CBLC` 位图彩色字体。
- 均包含 `😀 😂 👍 ❤ 🔥`、中国国旗组件和肤色修饰符的字符映射。
- Google Fonts 的 Noto `v47` 分发文件使用 `COLRv1 + SVG`，虽然文件更大，但 Android 渲染完整性较差；其有效 Unicode 覆盖与 GitHub 官方 `2D` 版本基本一致，问题来自格式差异而不是字符缺失。
- 使用 HarfBuzz 验证：`❤️‍🔥` 和 `😶‍🌫️` 均整形为单个字形，并在生成字体中存在对应的 CBDT 彩色位图。
- Twemoji 原始构建只包含 `cmap format 4/12`，缺少 `U+FE0F` 使用的 `cmap format 14`；补齐 371 条标准 UVS 映射，并同步 Noto 的 `head.flags = 11` 后重新验证，`🙂‍↔️`、`🙂‍↕️`、`😶‍🌫️`、`❤️‍🔥` 都整形为带 CBDT 彩色数据的单个字形。

备注：文件放在被 Git 忽略的本地 `dist/emoji-fonts/` 目录，不会进入仓库提交。未推送。

## 2026-10-26 16:36

任务：增加导入 Emoji 字体并替换应用内 Emoji 样式的功能，构建 Release arm64-v8a APK。

实现：

- “设置 → 偏好设置 → 界面”新增“Emoji 字体”项，支持导入 `.ttf` / `.otf`、预览常见 Emoji，以及恢复系统 Emoji。
- 字体文件复制到 `filesDir/fonts/`，上限 40 MB；导入时校验 OpenType 文件头、Android 彩色字体表和常见 Emoji 字形。
- 只接受包含 `COLR`、`CBDT` 或 `sbix` 彩色字体表的文件；Twemoji 的 SVG-in-OpenType 构建会被明确拒绝。
- Emoji 字体只应用到 Emoji 字符范围，不改变正文中的数字、中文和英文字体。
- 应用范围包括聊天 Markdown、聊天输入框、Emoji 选择器、皮肤色调选择器和 Emoji 头像；设置页提供实时预览。
- 替换字体时使用临时文件和回滚，字体缺失、损坏或加载失败时自动回退系统 Emoji。
- 字体路径和显示名称保存于 `DisplaySetting`，字体文件跟随应用文件备份。

验证：

- `:app:compileGithubDebugKotlin` 成功。
- `:app:assembleGithubRelease` 成功，耗时 5 分 52 秒。
- 使用官方 Noto Color Emoji 临时文件核对彩色字体表和字形表识别逻辑。
- 产物：`dist/baihub-3.1.1-arm64-v8a-支持导入Emoji字体.apk`（16,303,112 字节）。
- SHA-256：`FDCF1710C58C70D8F1347463E93EA62F033B19CF98A1F0CA6D7AF6E3E005D83A`。
- 校验：包名 `me.baicha.baihub`，versionCode `194`，versionName `3.1.1`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机导入和彩色字体渲染检查。未提交、未推送。

## 2026-10-25 20:44

任务：修复侧栏手动滑动松手后停留在当前位置、不执行自动吸附的问题。

原因：

- `detectHorizontalDragGestures` 会持续监听后续手势，第一轮拖动结束后不会返回。
- 因此位于该调用之后的通道关闭、队列等待和 `onSettle` 永远不会执行。

实现：

- 拖动事件通道改为在整个手势检测期间常驻。
- 每次松手或取消时发送带最终位置和起始位置的 `Finish` 命令。
- 单协程先应用最终拖动位置，再执行原有开合判断和吸附动画。
- 保留拖动事件合并、保留起始速度的 `LinearOutSlowInEasing`，以及程序化开合使用的 `FastOutSlowInEasing`。

验证：

- `:app:assembleGithubRelease` 成功，耗时 3 分 9 秒。
- 产物：`dist/baihub-3.1.1-arm64-v8a-侧栏松手吸附修复.apk`（16,294,492 字节）。
- SHA-256：`3ED84F1DAE461D475E1F2CAF4CAFA9DED40EF410EBEFDCAFDD1AA58E0E2AA5C3`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `194`，versionName `3.1.1`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机松手吸附检查。未推送。

## 2026-10-25 20:38

任务：修复快速轻扫侧栏后，从手动拖动切换到自动吸附时出现的停顿感。

原因：

- 每个拖动事件都会独立启动 `snapTo` 协程；松手后的迟到更新可能取消刚开始的吸附动画。
- 手势检测器以 `open` 为 key，状态改变时会重建检测器并可能重复触发吸附。
- 拖动结束沿用从静止起步的 `FastOutSlowInEasing`，会让原有拖动速度先归零再重新加速。

实现：

- 拖动位置使用同步累计目标，并通过 `Channel.CONFLATED` 合并最新值，由单个协程串行执行 `snapTo`。
- 松手前关闭通道并等待最后一次拖动位置应用完成，再启动吸附动画。
- 手势检测器不再随 `open` 状态重建，并过滤未进入拖动状态的普通点击。
- 拖动松手使用 300ms 的 `LinearOutSlowInEasing`，保留起始速度；按钮、返回键和点击外部仍使用 340ms 的 `FastOutSlowInEasing`。
- 吸附动画先以 `CoroutineStart.UNDISPATCHED` 启动，再更新 `open`，避免状态切换取消动画或重复启动。

验证：

- `:app:assembleGithubRelease` 成功，耗时 3 分 13 秒。
- 产物：`dist/baihub-3.1.1-arm64-v8a-侧栏滑动衔接修复.apk`（16,293,944 字节）。
- SHA-256：`22D1329E1F173566B4B2F9604220BFA6577D824917249D67B5271312001C3F29`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `194`，versionName `3.1.1`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机快速滑动对比。未推送。

## 2026-10-25 20:25

任务：修复缩放式侧栏在完全打开或完全关闭时最后一帧可能卡顿、跳动的问题。

原因：

- 原有弹簧动画使用归一化进度 `0f..1f`，但 Compose 浮点弹簧默认约 `0.01f` 的完成阈值会让动画在距离终点约 1% 时结束并写入准确目标。
- 300dp 的侧栏位移对应约 3dp 的末尾跳变。
- 透明点击拦截层也使用 `progress > 0.01f` 控制组合，切换时间与弹簧收尾重合。

实现：

- 将侧栏 `SettleSpec` 从弹簧改为 340ms 的 `tween`，使用 `FastOutSlowInEasing`，保持原弹簧约 330ms 的总体节奏并准确缓动到 0/1。
- 点击拦截层改为跟随 `open` 状态组合，在打开时加入、开始关闭时移除，不再在动画末尾因进度阈值触发重组。
- 缩放、位移、圆角、阴影和拖拽参数保持不变。

验证：

- `:app:assembleGithubRelease` 成功，耗时 2 分 57 秒。
- 产物：`dist/baihub-3.1.1-arm64-v8a-侧栏动画终点修复.apk`（16,293,592 字节）。
- SHA-256：`23E64DC6CBDC3836174BAF0B3642CA99DCE5CE9A30FE4E1A7D5400A41DC01AE3`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `194`，versionName `3.1.1`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机动画对比。未推送。

## 2026-10-25 18:58

任务：调整侧栏底部设置按钮的水平位置，使其与上方助手头像对齐。

实现：

- 将底部快捷操作行的右侧内边距从 8dp 增加到 16dp。
- 设置圆钮向左移动 8dp，共享胶囊和其余按钮位置不变。

验证：

- `:app:assembleGithubRelease` 成功，耗时 4 分 14 秒。
- 产物：`dist/baihub-3.1.1-arm64-v8a-设置按钮对齐.apk`（16,292,800 字节）。
- SHA-256：`CC221FAFCE632F01EDA64A59637F1A5BAB0BCE870F5927DE87A140C06AC84B6A`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `194`，versionName `3.1.1`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机对齐检查。未推送。

## 2026-10-25 15:14

任务：精简侧栏提示词选择器底部空间。

实现：

- 移除选择提示词弹窗底部的“取消”按钮。
- 弹窗仍可通过点击外部区域或系统返回键关闭。

验证：

- `:app:assembleGithubRelease` 成功，耗时 3 分 25 秒。
- 产物：`dist/baihub-3.1.1-arm64-v8a-侧栏提示词选择器精简.apk`（16,292,688 字节）。
- SHA-256：`29E70058D2A7952561E52C4454A3FA9FB6867955101FAD75C01173228FA63BCF`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `194`，versionName `3.1.1`，仅 `arm64-v8a`。

备注：未推送。

## 2026-10-25 15:08

任务：为侧栏头像区域增加模式注入快捷选择和编辑功能。

实现：

- 长按头像区域弹出居中选择器，标题为“选择提示词”，说明文字和空状态均已配置中英文资源。
- 选择器展示全部模式注入，支持滚动和当前选中标记；点击条目后立即保存选择并关闭。
- 单击头像区域时，若快捷条目有效则直接打开现有“编辑模式注入”底部编辑面板；无选择或原条目已删除时改为打开选择器。
- 快捷目标使用独立的 `sidebar_mode_injection_shortcut_id` SharedPreferences 键保存，不修改设置数据结构和备份格式。
- 复用现有 `ModeInjectionEditSheet`，保存时按条目 ID 更新最新设置，避免覆盖其他设置修改。
- 不修改当前助手的 `modeInjectionIds`，选择快捷编辑目标不会改变模式注入的启用分配。
- 空列表提供“前往提示词管理”入口。

验证：

- `:app:assembleGithubRelease` 成功，耗时 3 分 56 秒。
- 产物：`dist/baihub-3.1.1-arm64-v8a-侧栏提示词快捷编辑.apk`（16,292,836 字节）。
- SHA-256：`77ADD47C4139D5A739F25437C922C80A5D01C0696C1FF262564A3A50E41D4092`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `194`，versionName `3.1.1`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机选择、编辑和返回流程检查。未推送。

## 2026-10-25 14:43

任务：为侧栏头像透明交互区域增加点击反馈。

实现：

- 使用系统默认 `LocalIndication` 波纹作为单击和长按反馈。
- 波纹范围继续由 24dp 大圆角区域裁剪，不增加背景色、边框或阴影。

验证：

- `:app:assembleGithubRelease` 成功，耗时 3 分 8 秒。
- 产物：`dist/baihub-3.1.1-arm64-v8a-侧栏头像点击反馈.apk`（16,290,160 字节）。
- SHA-256：`DA621ABC253B6428173D3C5BF8CA39450BD945C05BD55A7B1E5784D398DC25BA`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `194`，versionName `3.1.1`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机点击和长按反馈检查。未推送。

## 2026-10-25 14:37

任务：为侧栏头像区域增加透明的大圆角交互层。

实现：

- 头像、昵称和问候语区域外层增加透明大圆角点击区域，不设置背景色、边框、阴影或点击波纹。
- 支持单击和长按，新增 `onProfileAreaClick`、`onProfileAreaLongClick` 两个预留回调，当前为空实现。
- 头像、昵称和问候语的位置保持不变，继续作为前景叠在交互层上。
- 头像更换、昵称编辑等现有点击行为保持不变。

验证：

- `:app:assembleGithubRelease` 成功，耗时 3 分 18 秒。
- 产物：`dist/baihub-3.1.1-arm64-v8a-侧栏头像交互区.apk`（16,290,180 字节）。
- SHA-256：`5B2045ABF4A318838BCB960E8E65AE3135BC1C39650218FD57679B960C65AA50`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `194`，versionName `3.1.1`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机点击、长按和布局检查。未推送。

## 2026-10-25 14:20

任务：缩小侧栏共享胶囊高度，使其与右侧圆形设置按钮的直径一致。

实现：

- 胶囊总高度由 56dp 调整为 48dp。
- 四个内部快捷入口的独立点击区域由 48dp 调整为 40dp，图标尺寸和间距保持不变。
- 右侧设置圆钮继续保持 48dp。

验证：

- `:app:assembleGithubRelease` 成功，耗时 2 分 52 秒。
- 产物：`dist/baihub-3.1.1-arm64-v8a-侧栏胶囊高度.apk`（16,290,252 字节）。
- SHA-256：`2249554BBD6757BD4156A0FF475C6D3B8DC53A60F42044E9EC7AC5D08A4DDFF4`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `194`，versionName `3.1.1`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机视觉检查。未推送。

## 2026-10-25 14:13

任务：调整聊天侧栏快捷入口。

实现：

- 底部四个快捷按钮改为共用一个胶囊背景，每个图标仍保留独立点击、波纹、Tooltip 和无障碍描述。
- 第一个入口改为 AI 翻译，第二个入口改为媒体生成；收藏和统计数据保持不变。
- 设置按钮继续作为胶囊右侧的独立圆形按钮。
- 删除侧栏上方原有的媒体生成和 AI 翻译入口，只保留历史记录入口。
- 移除原“助手”和“菜单”快捷按钮及菜单弹层。

验证：

- `:app:assembleGithubRelease` 成功，耗时 4 分 11 秒。
- 产物：`dist/baihub-3.1.1-arm64-v8a-侧栏快捷胶囊.apk`（16,290,072 字节）。
- SHA-256：`C02966F36C8BD5150779E3FF349C536869C3D9C29E3C06E5C6DD7C9F6E05F40A`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `194`，versionName `3.1.1`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机侧栏视觉检查。未推送。

## 2026-10-25 09:35

任务：同步上游 `e48db7bc..ad2c4430`，共 14 个提交，并构建 Release APK。

上游主要内容：

- 版本提升到 `3.1.1 (194)`。
- 新增记忆整理模型设置，媒体提供商配置改为独立详情页。
- 修复 TTS 朗读 HTML 标签、收藏模型拖动抽搐、连续返回导致导航栈弹空、Markdown 公式 `<` 被误判为 HTML。
- 联网搜索入口移到输入栏加号面板，新增公共 `SwipeToDelete` 组件。
- 更新依赖，启用 Gradle 并行构建并调整 R8 keep 规则。

合并处理：

- 创建同步前标签 `pre-upstream-20261025`。
- `ChatInput.kt` 与 `ChatPage.kt` 冲突已解决：采用上游加号面板搜索入口，同时保留自定义提示词快捷按钮。
- 包名继续为 `me.baicha.baihub`，显示名继续为 `Baihub`，仅构建 `arm64-v8a`。

验证：

- `:app:testGithubDebugUnitTest` 共运行 514 项，507 项通过。
- 7 项失败均为 Windows 下 DataStore 临时文件原子重命名 `IOException`，串行复跑结果相同，应用编译正常。
- `:app:assembleGithubRelease` 成功，耗时 5 分 40 秒。
- 产物：`dist/baihub-3.1.1-arm64-v8a-同步上游3.1.1.apk`（16,291,460 字节）。
- SHA-256：`9B9033163ADA7B0152DBA586B8B074053A6DF185C1D7B4D2902E149528E98728`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `194`，versionName `3.1.1`，仅 `arm64-v8a`。

备注：未推送。

## 2026-10-23 19:16

任务：同步上游 `41ce12f6..e48db7bc`，共 6 个提交。

上游主要内容：

- 后台生成时显示可查看进度、快速回复的聊天悬浮窗。
- 抽出应用 Logo 的绘制与变形轮廓。
- Tavily 搜索可关闭生成答案，完善搜索 query 参数说明。
- 修复记忆文件删除内容后仍超限时无法保存的问题。

合并处理：

- 创建同步前标签 `pre-upstream-20261023-2`。
- `SettingAboutPage.kt` 唯一冲突为双方各自新增的 import；合并保留上游 Logo 组件与 Baihub 顶部遮罩。
- 包名继续为 `me.baicha.baihub`，显示名继续为 `Baihub`，仅构建 `arm64-v8a`。

验证：

- `:app:compileGithubDebugKotlin` 成功，耗时 4 分 45 秒。
- 上游新增的 `GenerationPhaseTest`、`ChatFloatingTrackerTest`、`ConversationSessionTest`、`FloatingChatUiStateTest` 全部通过。
- `:app:assembleGithubRelease` 成功，耗时 5 分 38 秒。
- 产物：`dist/baihub-3.1.0-arm64-v8a-同步上游第二批.apk`（16,281,930 字节）。
- SHA-256：`CB90069F0A3583CD04C739C11FF469C22C281FDF127D8D9D185662FE345B12DD`。
- 校验：包名 `me.baicha.baihub`，显示名 `Baihub`，versionCode `193`，versionName `3.1.0`，仅 `arm64-v8a`。

备注：本次已同步、提交并构建，未推送。

## 2026-10-23 15:50

任务：修复大标题向上收起时从下沿开始被裁剪的问题。

原因：

- 大标题放在随滚动缩小的 `Column.weight(1f)` 中，文本在布局阶段就被压缩高度。
- `graphicsLayer` 只能做平移和淡出，无法恢复已被布局约束裁掉的文字。

实现：

- 大标题移出 `Column.weight`，改为外层 `Box` 的独立覆盖层。
- 使用 `requiredHeight(56.dp)` 固定大标题测量高度，布局尺寸不再随外层收起高度缩小。
- 大标题以底边对齐外层，随顶栏高度变化整体上移，再通过 `graphicsLayer` 额外平移和提前淡出。

验证：

- `:app:assembleGithubRelease` 成功，耗时 3 分 19 秒。
- 产物：`dist/baihub-3.1.0-arm64-v8a-设置标题固定图层.apk`（16,237,458 字节）。
- SHA-256：`B36A9C00FD84FC0118C61E0231275AABDA3F2E3B46BBE0D1772E262AFC49141D`。
- 校验：包名 `me.baicha.baihub`，versionCode `193`，versionName `3.1.0`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机滚动和动画验证。未提交、未推送。

## 2026-10-23 15:42

任务：彻底修复透明设置顶栏的大标题向上移动时被硬裁剪的问题。

原因：

- 透明顶栏改造后，Material3 大标题所在的 `TopAppBarLayout` 仍使用 `clipToBounds`；大标题向上收起时，裁剪边界在透明背景下直接可见。
- 只拆分标题插槽或调整胶囊高度都不能绕过这条裁剪线。

实现：

- `SettingsLargeTopAppBar` 改为自定义图层，不再使用 `TwoRowsTopAppBar` 的裁剪容器。
- 小标题固定在 64dp 上行；大标题放在独立、不裁剪的图层中。
- 大标题按滚动进度向上移动并提前淡出，小标题胶囊按进度淡入。
- 保留顶部 insets、透明容器、导航按钮和 actions。
- 18 个设置大标题页继续统一使用新组件。

验证：

- `:app:assembleGithubRelease` 成功，耗时 3 分 20 秒。
- 产物：`dist/baihub-3.1.0-arm64-v8a-设置标题自定义图层.apk`（16,237,394 字节）。
- SHA-256：`2C8DE51C54D7EB5E11ADC5EB5B33BCED0493AE8367B22633C47E8A759EA0C7F3`。
- 校验：包名 `me.baicha.baihub`，versionCode `193`，versionName `3.1.0`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机滚动和动画验证。未提交、未推送。

## 2026-10-23 15:22

任务：修复设置页大标题胶囊在顶栏收起时被裁切的问题。

实现：

- 新增 `SettingsLargeTopAppBar`，改用 `TwoRowsTopAppBar` 的独立 expanded/small title 布局。
- 展开状态使用无胶囊的大标题，收起状态使用带胶囊的小标题。
- `SettingsTopBarTitle` 通过 CompositionLocal 区分展开与收起状态。
- 18 个使用大标题栏的设置页统一切换到新组件。

验证：

- `:app:assembleGithubRelease` 成功，耗时 3 分 8 秒。
- 产物：`dist/baihub-3.1.0-arm64-v8a-设置标题双层修复.apk`（16,232,746 字节）。
- SHA-256：`EBE738145A99E0664BAB80AD87DD882853C537412E0C8F69EE8587A53A7EA8A2`。
- 校验：包名 `me.baicha.baihub`，versionCode `193`，versionName `3.1.0`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机滚动和标题动画验证。未提交、未推送。

## 2026-10-23 14:45

任务：同步合并上游 `rikkahub/rikkahub` 最新 28 个提交。

合并：

- 上游范围：`e5bb7073..41ce12f6`，最新提交为 models.dev 模型能力识别。
- 合并提交：`15e616ba`。
- 同步前创建本地备份标签：`pre-upstream-20261023`。
- 冲突：`RikkaHubApp.kt` 与 `SettingSearchPage.kt` 的 import 块；保留 `LocalFileUrlRepair` 和 `SettingsTopBarTitle`，其余采用上游结构。
- 上游新增 github/play 分发渠道；Baihub 包名 `me.baicha.baihub`、显示名和仅 arm64-v8a 配置均保留。
- 版本继续为 `3.1.0 (193)`。

验证：

- `:app:assembleGithubRelease` 成功，耗时 4 分 17 秒。
- 自定义提示词、导出合并、文件路径修复、备份路径改写单元测试通过，耗时 2 分 23 秒。
- 产物：`dist/baihub-3.1.0-arm64-v8a-同步上游20261023.apk`（16,233,538 字节）。
- SHA-256：`6A47BD25372638D78C1C2108830E4105487F3A99705809214FAEFCD52C332C26`。
- 校验：包名 `me.baicha.baihub`，versionCode `193`，versionName `3.1.0`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机验证。未推送。

## 2026-10-21 17:36

任务：为模式注入和世界书条目的“注入内容”增加全屏编辑按钮。

实现：

- 提取共用 `FullScreenContentField` 和 `FullScreenContentEditor`。
- 自定义提示词、模式注入、世界书条目统一使用同一套全屏编辑组件。
- 模式注入和世界书条目的内容框右下角新增全屏按钮，确认后写回当前编辑草稿。
- 新增“编辑注入内容”和“全屏编辑注入内容”文案。

验证：

- `:app:assembleRelease` 成功，耗时 3 分 30 秒。
- 产物：`dist/baihub-3.1.0-arm64-v8a-注入内容全屏编辑.apk`（42,129,218 字节）。
- SHA-256：`F9A67DCFC26F73416208C1D049CF47299D756B20E5046666F819F5AE4EB3AE65`。
- 校验：包名 `me.baicha.baihub`，versionCode `193`，versionName `3.1.0`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机操作验证。未提交、未推送。

## 2026-10-21 17:10

任务：把世界书编辑从弹窗拆成独立页面，并把条目编辑改成模式注入风格的底部面板。

实现：

- 世界书列表点击和“添加世界书”改为跳转新的 `Screen.LorebookEditor` 页面。
- 新增 `LorebookEditorPage.kt`，使用本地草稿编辑名称、描述、启用状态和条目，顶部保存后写回设置。
- 条目编辑改为 `ModalBottomSheet`，保留关键词、正则、常驻激活、扫描深度、注入位置和内容等全部字段。
- 移除 `PromptPage.kt` 中旧的 `LorebookEditSheet` 和条目 `AlertDialog`。
- 模式注入编辑面板和逻辑保持不变。

验证：

- `:app:assembleRelease` 成功，耗时 3 分 27 秒。
- 产物：`dist/baihub-3.1.0-arm64-v8a-世界书独立编辑页.apk`（42,127,894 字节）。
- SHA-256：`3C4BAA7C1241DE7537E382D1EF11451112B2C0845B97E76E0D191E9AAE98414A`。
- 校验：包名 `me.baicha.baihub`，versionCode `193`，versionName `3.1.0`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机操作验证。未提交、未推送。

## 2026-10-21 13:07

任务：修正“聊天界面底部阴影”开关指向的目标。

修正：

- 之前误把玻璃输入栏的 `edgeShadow` 当成底部阴影；现已恢复玻璃输入栏原逻辑。
- 开关改为控制 `ChatInput.kt` 中聊天界面最底部的背景色渐变阴影。
- 配置字段改为 `enableChatBottomShadow`，设置标题改为“聊天界面底部阴影”。
- 聊天背景图遮罩开关保持不变。

验证：

- `:app:assembleRelease` 成功，耗时 5 分 52 秒。
- 产物：`dist/baihub-3.1.0-arm64-v8a-聊天阴影与背景遮罩开关.apk`（42,126,694 字节）。
- SHA-256：`32E81E22B38A6546C9A3644D52D8562D3704C0E0C922062330BACE073355DB72`。
- 校验：包名 `me.baicha.baihub`，versionCode `193`，versionName `3.1.0`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机视觉验证。未提交、未推送。

## 2026-10-21 12:50

任务：为聊天输入栏底部阴影和聊天背景图遮罩增加独立开关。

实现：

- `DisplaySetting` 新增 `enableChatInputEdgeShadow` 和 `enableChatBackgroundScrim`，默认均开启，旧配置自动兼容。
- 常规设置“输入栏背景效果”块下新增两个独立设置块。
- 输入栏底部阴影开关控制玻璃输入栏的 `edgeShadow`；关闭时使用透明阴影。
- 聊天背景图遮罩开关控制背景图上的主题色渐变遮罩；关闭后只保留背景图和原透明度。
- `BAIHUB.md` 补充两个开关的界面差异。

验证：

- `:app:assembleRelease` 成功，耗时 5 分 13 秒。
- 产物：`dist/baihub-3.1.0-arm64-v8a-聊天阴影与背景遮罩开关.apk`（42,127,014 字节）。
- SHA-256：`942AC24281AB5FA8A45FA4701C529C78DFDE0DC2128BD069DEAE0BBAE90190C9`。
- 校验：包名 `me.baicha.baihub`，versionCode `193`，versionName `3.1.0`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机视觉验证。未提交、未推送。

## 2026-10-21 12:33

任务：优化缩放式侧栏动画的流畅度，不改变现有视觉和交互。

实现：

- 仅修改 `ChatScalingDrawer.kt`。
- 动画进度改为 `State<Float>`，位移、缩放、圆角、阴影在 `graphicsLayer` 中读取，避免逐帧重组侧栏和聊天页。
- 遮罩改为 `drawBehind` 绘制；点击拦截层使用 `derivedStateOf`，只在阈值变化时重组。

验证：

- `:app:assembleRelease` 成功，耗时 4 分 56 秒。
- 产物：`dist/baihub-3.1.0-arm64-v8a-缩放式侧栏流畅优化.apk`（42,123,094 字节）。
- SHA-256：`F7B5CDC12F5F57F2158205BE52B9CEAA3F03E3FAA53DF1F46D1200321164ECF2`。
- 校验：包名 `me.baicha.baihub`，versionCode `193`，versionName `3.1.0`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机流畅度验证。未提交、未推送。

## 2026-10-21 11:00

任务：把手机端聊天侧栏改成 Yuihub 风格的缩放式侧滑效果，不修改侧栏内部内容。

实现：

- 新增 `ChatScalingDrawer`：侧栏从左侧滑入，聊天页右移并围绕左边缘缩放到 90%。
- 展开时聊天页带 22dp 圆角、20dp 阴影和上下留白；背景使用抽屉容器色。
- 保留 300dp 侧栏宽度；`ChatDrawerContent` 内部布局和功能不变。
- 关闭时可在页面任意位置向右滑打开，展开后向左滑关闭；点击聊天页和返回键也可关闭。
- 横屏大屏的 `PermanentNavigationDrawer` 保持不变。
- `BAIHUB.md` 补充该界面差异。

验证：

- `:app:assembleRelease` 成功，耗时 4 分 49 秒。
- 产物：`dist/baihub-3.1.0-arm64-v8a-缩放式侧栏.apk`（42,122,946 字节）。
- SHA-256：`0B90A421C3F929A760A4DDDE68F491A7F0D83D18C2D16877DD5A60DBAE51BBED`。
- 校验：包名 `me.baicha.baihub`，versionCode `193`，versionName `3.1.0`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机拖动和动画验证。未提交、未推送。

## 2026-10-21 10:42

任务：将本地提交推送到 GitHub fork。

推送：

- 远端：`https://github.com/Baicha0108/Baihub.git`
- 分支：`master`
- 范围：`57a758db..31c205b9`
- 包含：`BAIHUB.md` 项目差异说明、自定义提示词底部胶囊、`fork.md` 记录约定调整。
- 未向上游提交 PR。

## 2026-10-20 06:11

任务：把自定义提示词页底部的三个按钮改成可随滚动展开/收拢的胶囊。

实现：

- 使用与提示词注入页一致的 `HorizontalFloatingToolbar` 和 `floatingToolbarVerticalNestedScroll`。
- 胶囊内为导出图标、导入图标和“添加提示词”主按钮；滚动时隐藏按钮文字并收拢。
- 多选状态的“取消 + 导出”底部栏保持原样；空列表和退出多选时胶囊自动展开。
- `BAIHUB.md` 补充该界面差异。

验证：

- `:app:assembleRelease` 成功，耗时 4 分 8 秒。
- 产物：`dist/baihub-3.1.0-arm64-v8a-自定义提示词底部胶囊.apk`（42,133,886 字节）。
- SHA-256：`E1F89EAE142CBFC61EC93E40853F3D860702EEEBFB817D13647523A7006B8FC0`。
- 校验：包名 `me.baicha.baihub`，versionCode `193`，versionName `3.1.0`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机视觉验证。未提交、未推送。

## 2026-10-20 05:58

任务：新增一份简洁的项目差异说明。

内容：

- 新建 `BAIHUB.md`，只记录 Baihub 与上游 RikkaHub 的差异。
- 覆盖身份与构建、助手自定义提示词、备份兼容、界面调整和维护约定。
- 不重复上游通用功能介绍。

备注：未构建、未推送。

## 2026-10-20 05:52

任务：将本地提交推送到 GitHub fork。

推送：

- 远端：`https://github.com/Baicha0108/Baihub.git`
- 分支：`master`
- 范围：`6acf13e5..5550034c`
- 包含：上游 3.1.0 同步合并、聊天顶部渐隐恢复、菜单圆角统一、自定义提示词卡片与导出按钮调整。
- 未向上游提交 PR。

## 2026-10-20 05:47

任务：精简自定义提示词卡片、统一项目弹出菜单的大圆角，并稍微缩小多选导出按钮。

实现：

- 自定义提示词卡片移除左侧 `Message02` 图标，内容左边距调整为 20dp；提示词注入页面布局保持不变。
- 新增 `PopupMenuShape`（24dp 圆角），应用到 `ItemActionMenu` 以及聊天输入、聊天抽屉、会话列表、搜索、翻译、网页、媒体创作等全部直接使用 `DropdownMenu` 的位置。
- 多选导出按钮从 148×56dp 调整为 140×52dp，保持 20dp 圆角和 22sp 半粗体文字。

验证：

- `:app:assembleRelease` 成功，耗时 3 分 37 秒。
- 产物：`dist/baihub-3.1.0-arm64-v8a-自定义提示词卡片与菜单圆角.apk`（42,132,526 字节）。
- SHA-256：`B9304B5698E602C9A772557FE09FD9790D81C57F601F9E32BF62130FDEB956B7`。
- 校验：包名 `me.baicha.baihub`，versionCode `193`，versionName `3.1.0`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机视觉验证。未提交、未推送。

## 2026-10-20 05:17

任务：恢复聊天页顶部渐隐为上游原版效果，让内容在状态栏附近仍隐约可见。

实现：

- `TopFadingEdge.kt` 的 `topFadingEdge` 恢复上游三段渐变：顶部透明、60% 位置 15% alpha、底部完全不透明。
- 设置页继续使用独立的 `topScrimEdge`，不受影响，不会重新出现此前的设置页色带。

验证：

- `:app:assembleRelease` 成功，耗时 3 分 30 秒。
- 产物：`dist/baihub-3.1.0-arm64-v8a-聊天顶部渐隐恢复原版.apk`（42,133,214 字节）。
- SHA-256：`C6E129F3D160017810A7408A8F5E616FD0A21F9A26B318C73B2490D645504D3D`。
- 校验：包名 `me.baicha.baihub`，versionCode `193`，versionName `3.1.0`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机视觉验证。未提交、未推送。

## 2026-10-20 05:05

任务：同步合并上游 `rikkahub/rikkahub` 更新。

合并内容：

- 拉取并合并上游 `upstream/master`（`e5bb7073`，22 个提交），合并提交为 `33fa65be`。
- 唯一冲突为 `di/AppModule.kt` 的 import 块：保留我们的 `LocalFileUrlRepair`、`SystemPromptV2Repository`，同时保留上游新增的 `LocalTools`；没有逻辑冲突。
- 版本跟随上游升级到 `3.1.0`、versionCode `193`；`applicationId = me.baicha.baihub`、显示名 `Baihub`、仅 `arm64-v8a` 均保留。
- 合并前已将本地未提交改动提交为 `237ac2db`，避免丢失。

验证：

- `:app:assembleRelease` 成功，耗时 8 分 19 秒。
- 自定义提示词、导出合并、文件路径修复、备份路径改写相关单元测试全部通过，耗时 2 分 22 秒。
- 产物：`dist/baihub-3.1.0-arm64-v8a-同步上游3.1.0.apk`（42,133,186 字节）。
- SHA-256：`904C4AAF3253912A9CEAF45D7E56CA8397FDEADBAD1A2207CC67D24D40B05A1B`。
- 校验：包名 `me.baicha.baihub`，versionCode `193`，versionName `3.1.0`，仅 `arm64-v8a`。

备注：未推送。当前没有连接设备，尚未做真机验证。

## 2026-10-19 13:01

任务：继续放大自定义提示词多选状态的导出按钮文字；去掉新增提示词时标题框默认预填的“未命名”。

实现：

- 导出按钮文字由 `titleMedium`（16sp）改为 22sp、`FontWeight.SemiBold`。
- “添加提示词”改为创建空标题的 `SystemPromptEntry()`，标题输入框不再预填“未命名”。
- 保留标题为空时列表显示“未命名”的兜底，保存空白标题时仍按原逻辑存为“未命名”。

验证：

- `:app:assembleRelease` 成功，耗时 4 分 26 秒。
- 产物：`dist/baihub-3.0.0-arm64-v8a-导出字号与新增标题.apk`（42,026,770 字节）。
- SHA-256：`293CC3210E661388FAB2EF8AD3F416BAC266ECEE0101C9580431D83399396755`。
- 校验：包名 `me.baicha.baihub`，versionCode `192`，versionName `3.0.0`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机视觉验证。未提交、未推送。

## 2026-10-19 12:40

任务：在聊天页输入栏下方加号左侧增加当前助手的“自定义提示词”快捷入口；调整自定义提示词多选状态的导出按钮样式。

实现：

- `ChatInput.kt` 新增 `onCustomPromptClick`，在加号按钮左侧增加 `Message02` 图标按钮，点击进入当前助手的自定义提示词页面。
- `ChatPage.kt` 通过 `navController.navigate(Screen.AssistantSystemPromptV2(assistant.id))` 压入提示词页面；页面返回时弹栈回到原聊天页，不新开聊天。
- 多选状态右下角导出按钮由 88dp 正方形改为 148×56dp、20dp 圆角的长方形，按钮文字使用 `titleMedium` 字号。

验证：

- `:app:assembleRelease` 成功，耗时 4 分 20 秒。
- 产物：`dist/baihub-3.0.0-arm64-v8a-聊天页快捷入口与导出按钮.apk`（42,027,610 字节）。
- SHA-256：`940EB3FB75F0431348D6C5BDA40278CF9CAB7E62AC90080CE3783C135F7EBCE0`。
- 校验：包名 `me.baicha.baihub`，versionCode `192`，versionName `3.0.0`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机视觉验证。未提交、未推送。

## 2026-10-19 12:29

任务：聊天界面右上角按钮不再跟随主题配色，改为与左侧标题同色（深色模式白、浅色模式黑）。

实现：

- `ChatPage.kt` 的 `TopAppBar` 显式设置 `actionIconContentColor = MaterialTheme.colorScheme.onSurface`。
- 标题原本就使用 `onSurface`，右侧“预览/新对话”两个按钮现在与标题颜色一致，不再使用 `onSurfaceVariant` 的偏灰主题色。

验证：

- `:app:assembleRelease` 成功，耗时 4 分 21 秒。
- 产物：`dist/baihub-3.0.0-arm64-v8a-聊天顶栏按钮配色.apk`（42,020,746 字节）。
- SHA-256：`2C470FEE47FD1C8E138C695936F8C0468237822CB9B34FD93A503EF2844EF797`。
- 校验：包名 `me.baicha.baihub`，versionCode `192`，versionName `3.0.0`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机视觉验证。未提交、未推送。

## 2026-10-19 12:16

任务：完善“自定义提示词”（原系统提示词 V2）的标题、全屏编辑、复制、分隔和导入导出。

实现：

- 用户可见名称统一从“系统提示词 V2”改为“自定义提示词”；内部文件目录仍保留 `system_prompt_v2`，避免迁移已有数据。
- 标题不再必填：新建默认“未命名”，清空后保存也落为“未命名”。
- 编辑面板内容框右下角增加全屏按钮，打开全屏内容编辑器；完成/取消后回到原编辑面板。
- “复制”改为复制该条内容到剪贴板，并提示“已复制”；不再生成副本。
- 自定义提示词之间在最终 system prompt 中用 `\n\n---\n\n` 分隔，方便模型区分相邻条目。
- 正常模式底部工具栏改为 [导出] [导入] [添加提示词]。
- 导出进入选择模式：卡片出现选择框，顶栏右上角“全选”在无选中时全选、有选中时清空；右下角出现方形大圆角“导出”按钮。
- 导出只包含选中条目，文件名默认是助手名字（非法字符替换为 `_`），后缀 `.json`。
- JSON 结构为 `version + entries[]`，每条包含 `title`、`content`、`enabled`，条目彼此独立。
- 导入支持对象格式和裸数组；同标题原位替换，新标题追加；应用前显示二次确认，列出替换和追加的标题。
- 导入空文件、解析失败、导出失败均有提示；导入成功后保存并提示。

验证：

- 拼接测试 4 个、导出/合并/解析测试 3 个，共 7 个全部通过。
- `:app:assembleRelease` 成功，耗时 4 分 24 秒。
- 产物：`dist/baihub-3.0.0-arm64-v8a-自定义提示词完整版.apk`（42,020,722 字节）。
- SHA-256：`303DF1FA3E162945BCC9AF0FC0C26E49C6B537EC62B071573B92CE2033B5C32B`。
- 校验：包名 `me.baicha.baihub`，versionCode `192`，versionName `3.0.0`，显示名 `Baihub`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机 UI、文件选择器和导入导出流程验证。未提交、未推送。

## 2026-10-19 11:25

任务：新增助手专属的“系统提示词 V2”，独立入口、独立文件存储、追加到经典系统提示词。

实现：

- 助手详情页的“提示词”块下新增“系统提示词 V2”入口，进入独立页面。
- 页面支持条目标题、内容、启用开关、长按拖动排序、复制、删除、编辑；空状态为“还没有 V2 提示词”。
- 编辑面板包含标题、内容、启用开关；标题必填，内容支持原有的 `{{变量}}`。
- V2 数据按助手 ID 存到 `filesDir/system_prompt_v2/<assistantId>.json`，不写入 settings/数据库，避免原版导入时解析未知结构。
- 构建请求时按条目顺序追加到经典 `assistant.systemPrompt` 后面；禁用、空白内容跳过；会话自定义系统提示词生效时 V2 不追加。
- 删除助手时清理对应 V2 文件；复制助手时复制 V2 条目。
- V2 目录已加入 Baihub 的备份附件列表；原版应用遇到未知目录会跳过，不会导入。
- 按用户要求，暂不提供 V2 的独立一键导入/导出。

验证：

- 新增 4 个拼接单元测试，覆盖顺序、禁用/空白、无启用条目、经典提示词为空；全部通过。
- `:app:assembleRelease` 成功，耗时 3 分 56 秒。
- 产物：`dist/baihub-3.0.0-arm64-v8a-系统提示词V2.apk`（42,006,538 字节）。
- SHA-256：`4897C99B2EC4BA8A6079A01F1C770E9D89E4B0369969D8B6BF74E7F8D2C32692`。
- 校验：包名 `me.baicha.baihub`，versionCode `192`，versionName `3.0.0`，显示名 `Baihub`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机 UI 与备份恢复验证。未提交、未推送。

## 2026-10-19 10:40

任务：让标题胶囊的高度与左侧返回按钮的圆形直径一致。

实现：

- 返回按钮使用 Material3 `FilledTonalIconButton`，默认容器直径 40dp。
- `SettingsTopBarTitle` 改为 `heightIn(min = 40.dp)`，去掉上下 padding，只保留水平 12dp；文字在 40dp 高度内垂直居中。
- 所有 21 个设置页共用该组件，自动同步。

验证：

- `:app:assembleRelease` 成功，耗时 4 分 15 秒。
- 产物：`dist/baihub-3.0.0-arm64-v8a-设置页标题胶囊对齐.apk`（41,990,098 字节）。
- SHA-256：`468CAEF4D8995A31597913145113EA764CAD2D3493E94E50800D8AE03B5C6BD0`。
- 校验：包名 `me.baicha.baihub`，versionCode `192`，versionName `3.0.0`，显示名 `Baihub`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机视觉验证。未提交、未推送。

## 2026-10-19 10:26

任务：给设置页左上角标题加胶囊背景，透明度跟随标题淡入淡出；其他设置页面同样处理。

实现：

- 新增 `SettingsTopBarTitle`：在标题文字外绘制 `CircleShape` 胶囊，背景为 `surfaceContainerHigh` 85% 不透明度，内边距 12dp × 4dp。
- 胶囊放在 Material3 顶栏的 `title` 槽内部，标题容器的 graphicsLayer 透明度会同时作用于文字和胶囊，因此两者一起淡入淡出。
- 21 个设置页的顶栏标题全部套用该组件，包括设置首页、偏好设置、各偏好子页、关于、主题、Web、搜索、MCP、赞助、存储、媒体、模型、供应商和语音。

验证：

- `:app:compileReleaseKotlin` 编译通过。
- `:app:assembleRelease` 成功，耗时 3 分 58 秒。
- 产物：`dist/baihub-3.0.0-arm64-v8a-设置页标题胶囊.apk`（41,990,058 字节）。
- SHA-256：`0D5B5DAA640B67D2298B2F7E130590484FF89B36B5F0D8CCFF27B29109F189D4`。
- 校验：包名 `me.baicha.baihub`，versionCode `192`，versionName `3.0.0`，显示名 `Baihub`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机视觉验证。未提交、未推送。

## 2026-10-19 10:11

任务：把遮罩最大不透明度改成 70%，并把其余设置页顶栏统一成透明顶栏。

实现：

- `topScrimEdge` 默认 `maxAlpha` 改为 0.7f；新增 `CustomColors.transparentTopBarColors` 和 `Modifier.settingsTopScrim(topPadding)`，所有设置页复用。
- 21 个设置页顶栏全部改为透明色。
- 13 个内容可以滚到顶栏下方的页面加了 70% 柔和遮罩：SettingPage、Preferences、PreferencesGeneral、PreferencesNetwork、PreferencesNotification、PreferencesTheme、PreferencesUI、About、Theme、Web、Search、SearchDetail、Mcp。
- 8 个页面有固定子标题/搜索栏，内容不会滚到顶栏下方，因此只做透明顶栏、不加遮罩：Donate、Files、McpDetail、Media、Model、Provider、ProviderDetail、Speech。

验证：

- `:app:compileReleaseKotlin` 编译通过。
- `:app:assembleRelease` 成功，耗时 4 分 2 秒。
- 产物：`dist/baihub-3.0.0-arm64-v8a-设置页顶栏全透明70.apk`（41,988,362 字节）。
- SHA-256：`AB5FA93CAFDCA5CA6F92515CE16CE28557AD6E0A4973FAA3A6EBA2018E89FA70`。
- 校验：包名 `me.baicha.baihub`，versionCode `192`，versionName `3.0.0`，显示名 `Baihub`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机视觉验证。未提交、未推送。

## 2026-10-19 10:00

任务：把设置页柔和遮罩的最大不透明度从 30% 调到 50%。

实现：

- `topScrimEdge` 默认 `maxAlpha` 从 0.3f 改为 0.5f；设置页和偏好设置页自动跟随。
- 遮罩范围、曲线和聊天页逻辑不变。

验证：

- `:app:assembleRelease` 成功，耗时 4 分 11 秒。
- 产物：`dist/baihub-3.0.0-arm64-v8a-设置页柔和遮罩50.apk`（41,986,858 字节）。
- SHA-256：`842D7C1AA035AD953D9FF106CFF00896396D76CF0D56C2D446AA6EB032886198`。
- 校验：包名 `me.baicha.baihub`，versionCode `192`，versionName `3.0.0`，显示名 `Baihub`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机视觉验证。未提交、未推送。

## 2026-10-19 09:53

任务：把设置页淡化改得更柔和，按 0%→30% 的背景色遮罩处理。

实现：

- 新增 `topScrimEdge`：在内容上方绘制页面背景色遮罩，顶部 30% 不透明度，向下平滑降到 0%，不再把内容 alpha 直接压到透明。
- 设置页和偏好设置页改用 `topScrimEdge`，范围保持上次的一半。
- 聊天页继续使用原来的 `topFadingEdge`，不受影响。
- 遮罩使用二次曲线衰减，底部导数为 0，避免再次出现硬边界。

验证：

- `:app:assembleRelease` 成功，耗时 4 分 7 秒。
- 产物：`dist/baihub-3.0.0-arm64-v8a-设置页柔和遮罩.apk`（41,986,822 字节）。
- SHA-256：`77D671D5412A7056D56CC53A6C4AB714B82AFC472CF40B4EEF59AFDD74383775`。
- 校验：包名 `me.baicha.baihub`，versionCode `192`，versionName `3.0.0`，显示名 `Baihub`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机视觉验证。未提交、未推送。

## 2026-10-19 09:40

任务：继续处理设置页淡出色带，并把淡化范围缩小到约一半。

原因：

- 截图里的色带正好落在第一张卡片和第二张卡片之间的分隔位置；淡出末端与卡片边界重合，第一张卡片被压暗、下一张完全恢复，形成明显的横向对比。

修复：

- 设置页和偏好设置页的淡出高度从 `顶栏高度 + 24dp` 改为 `(顶栏高度 + 24dp) / 2`，让淡出结束在卡片内部，不再压在卡片分隔线上。
- 聊天页仍使用原来的完整高度，不受影响。

验证：

- `:app:assembleRelease` 成功，耗时 4 分 4 秒。
- 产物：`dist/baihub-3.0.0-arm64-v8a-设置页透明顶栏v3.apk`（41,987,186 字节）。
- SHA-256：`D329AD5977A84077AFA0E0C9A445D54B2E547DB8885AA8826095A460FC2EE857`。
- 校验：包名 `me.baicha.baihub`，versionCode `192`，versionName `3.0.0`，显示名 `Baihub`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机视觉验证。未提交、未推送。

## 2026-10-19 09:30

任务：修复设置页顶栏淡出出现明显分界线和横向色带的问题。

原因：

- 原 `topFadingEdge` 使用三个硬停点：`0f` 透明、`0.6f` 处 alpha 0.15、`1f` 全黑。
- 60% 位置的 alpha 斜率从约 0.25 突然变成约 2.1，形成明显的斜率断点；在卡片/内容背景上表现为一条横向色带。

修复：

- 改为 64 段采样的四次曲线 alpha（`t^4`），从 0 连续增长到 1，不再有硬停点。
- 保留原有的“内容靠近顶栏时更透明、靠近底边时完全显示”的视觉分布。
- 共享修饰符同时作用于聊天列表和设置页，聊天的淡出也会更平滑。

验证：

- `:app:assembleRelease` 成功，耗时 4 分 7 秒。
- 产物：`dist/baihub-3.0.0-arm64-v8a-设置页透明顶栏v2.apk`（41,987,186 字节）。
- SHA-256：`D17F053AEA42485FD787A278DE2A8C084328CF8B9D1D7A51B2702B55AD6527F6`。
- 校验：包名 `me.baicha.baihub`，versionCode `192`，versionName `3.0.0`，显示名 `Baihub`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机视觉验证。未提交、未推送。

## 2026-10-19 09:19

任务：把主设置页和偏好设置页的顶栏改成和对话页一致的透明顶栏 + 内容顶部淡出。

实现：

- 把原本只在 `ChatList` 里私有的 `topFadingEdge` 抽到 `ui/components/ui/TopFadingEdge.kt`，聊天列表和设置页共用同一实现，行为保持一致。
- `SettingPage`、`SettingPreferencesPage` 的 `LargeFlexibleTopAppBar` 改为透明容器色（普通和滚动状态都透明）。
- 两个页面的 `LazyColumn` 增加 `topFadingEdge(当前顶栏高度 + 24.dp)`，内容滚到顶栏下方时从状态栏位置逐渐淡出。
- 页面背景色和整体布局保持不变；没有引入 Haze、磨砂或玻璃效果。

验证：

- `:app:compileReleaseKotlin` 编译通过。
- `:app:assembleRelease` 成功，耗时 3 分 53 秒。
- 产物：`dist/baihub-3.0.0-arm64-v8a-设置页透明顶栏.apk`（41,987,198 字节）。
- SHA-256：`0B87DABAA517091D43327D0CBCBCC5EC50D7AA99E684B8BD8A7A4822EA905694`。
- 校验：包名 `me.baicha.baihub`，versionCode `192`，versionName `3.0.0`，显示名 `Baihub`，仅 `arm64-v8a`。

备注：当前没有连接设备，尚未做真机视觉验证；其余设置子页暂未改动。未提交、未推送。

## 2026-10-19 08:35

任务：把本地导出备份的默认文件名前缀改成 baihub；关于页的 RikkaHub 品牌改成 Baihub。

改动：

- `ImportExportTab.kt`：本地导出保存对话框的默认文件名由 `rikkahub_backup_<时间>.zip` 改为 `baihub_backup_<时间>.zip`。
- `SettingAboutPage.kt`：关于页大标题改用 `R.string.app_name`（Baihub）；GitHub 链接改为 `https://github.com/Baicha0108/Baihub`；License 链接改为该仓库的 `LICENSE`。
- 关于页的 Website 行仍指向上游 `https://rikka-ai.com/`，本次未改；如果以后有 Baihub 自己的站点再替换。
- WebDAV/S3 的远程备份文件名仍保持 `backup_...`，远程目录仍为 `rikkahub_backups`，避免已有备份和原版应用的列表过滤失效。

说明：备份文件名不影响导入导出；导入端读取的是 zip 内容，不校验文件名。本地保存对话框的名字只是默认建议。

未改的可见品牌：`setting_page_share_text` 和 `setting_page_web_server_desc` 在 7 个语言资源里仍含 RikkaHub，留待后续统一处理。

本次按用户要求未构建、未提交、未推送。

## 2026-10-19 08:31

任务：对比原版备份与 Baihub 备份，检查改进点；删除旧的解压目录。

对比文件：

- 原版：`rikkahub_backup_20261019_060236.zip`
- Baihub：`baihub_backup_20261019_081826.zip`

结果：

- 两份备份都是 `user_version=30`，`message_node` 605 行，且都没有消息附件 URL；数据库逐表逻辑内容一致，文件字节差异来自 SQLite `VACUUM` 的页布局。
- Baihub 备份的 `settings.json` 中 `me.baicha.baihub` 出现 0 次，`me.rerere.rikkahub` 出现 26 次；17 个本地图片引用全部改写成功。
- 两份备份的 17 个引用附件都能在 zip 中找到，缺失 0 个；skills/fonts 也完整。
- zip 条目原版 21 个、Baihub 22 个，唯一差异是 `baihub_export_info.json`，原版会忽略。
- 发现 Baihub 备份的 URL 被写成 `/data/data/...`，原版是 `/data/user/0/...`。同一用户下可用，但多用户/工作资料会指向错误目录。
- 修复：`rewriteFileUrl` 与 `repairFilePath` 不再使用 `canonicalFile` 输出路径，保留 `/data/user/<id>` 形式；新增路径穿越测试。
- 原版备份缺少 `autoConsolidateMemory`、`voiceModeListenWhileReplying` 等新字段，属于版本差异，原版 `ignoreUnknownKeys` 会忽略；`launchCount`、`lastBackupTime` 差异正常。

构建：

- 16 个单元测试全部通过。
- `BUILD SUCCESSFUL in 3m 48s`。
- 产物：`dist/baihub-3.0.0-arm64-v8a-备份导回原版v3.apk`（41,988,526 字节）。
- SHA-256：`7B2F85A6E5823E60D2C2704B6A137BFC4887BBD0BF71C76A1A6A637928D6D18C`。

清理：已删除旧的解压目录 `D:\0AI\BaiCha\Rikkahub\Baihub-master`（确认不是 git 仓库，正式仓库 `Baihub` 保留）。

## 2026-10-19 08:16

任务：排查“备份导回原版没效果”。

排查结果：

- 本地导出链路确认是 `BackupPage -> BackupVM.exportToFile() -> WebDavSync.prepareBackupFile() -> BackupManager.createBackup()`，改写逻辑确实接在导出路径上。
- 发现一个代码缺口：导出改写原先只匹配当前 `context.filesDir` 的精确前缀；如果数据库里仍是 `/data/data/<包名>/files/...` 或其它用户目录形式，会静默跳过。已改为同时识别 `/data/` 下的当前包名路径。
- 新增 `baihub_export_info.json` 到每个备份：记录源包名、目标包名、源/目标目录和实际改写的消息行数，用于确认导出时是否执行了改写。原版应用会忽略这个额外文件。
- 新增对应的 `/data/data` 路径测试，目前共 15 个用例全部通过。
- 构建：`BUILD SUCCESSFUL in 3m 44s`。
- 产物：`dist/baihub-3.0.0-arm64-v8a-备份导回原版v2.apk`（41,988,674 字节）。
- SHA-256：`6C742CC490D31C47CF1D0A25AB946ED5A17C44BFF7A0D2124FDAB6184DCF454D`。
- 校验：包名 `me.baicha.baihub`，versionCode `192`，versionName `3.0.0`，显示名 `Baihub`，仅 `arm64-v8a`。

待确认：需要实际导出的备份 zip（检查 `settings.json`、`rikka_hub.db` 和 `baihub_export_info.json`），以及导入目标是正式版还是 debug 版、是否同时勾选了“聊天记录”和“文件”、导入后是否重启。未提交、未推送。

## 2026-10-19 07:45

任务：实现 Baihub 导出的备份可以导回原版 RikkaHub。

实现：

- `LocalFileUrlRepair.kt` 抽成通用映射：保留原来的修复模式，新增 `rewriteFileUrl`、`mapAssistantLocalFiles`、`mapSettingsLocalFiles`、`mapMessageNodeLocalFiles`。
- 新增 `data/sync/BackupPathRewriter.kt`：在导出时把 `me.baicha.baihub` 的文件路径重写为 `me.rerere.rikkahub`，目标目录按当前设备/用户目录推算。
- `BackupManager.createBackup()` 在写 `settings.json` 前重写头像、聊天背景、预设消息和用户头像；数据库快照写入 zip 前扫描并重写 `message_node.messages`，只修改快照，不动在线数据库。
- 导出快照改写后会 checkpoint、关闭并清理 sidecar，保证 zip 里的数据库是完整独立的。
- 导回 Baihub 仍由恢复时的强制路径修复兜底。

验证：

- 新增 3 个目录映射测试，加上原有路径/设置/消息测试，共 14 个用例全部通过。
- `BUILD SUCCESSFUL in 3m 52s`。
- 产物：`dist/baihub-3.0.0-arm64-v8a-备份可导回原版.apk`（41,988,526 字节）。
- SHA-256：`9726CC4DDC0A658486111BE158E9ACED95DD5F206870F92C25C4C115682CA00E`。
- 校验：包名 `me.baicha.baihub`，versionCode `192`，versionName `3.0.0`，显示名 `Baihub`，仅 `arm64-v8a`，V2 签名有效。

备注：当前没有连接设备，尚未做“导出后实际导入原版”的端到端验证；已导出的旧备份需要重新导出才会带新路径。未提交、未推送。

## 2026-10-19 07:34

任务：让 Baihub 导出的备份可以正常导回原版 RikkaHub（`me.rerere.rikkahub`）。

结论：可以做，且不需要修改原版应用。备份格式本身完全一致，当前唯一的阻断点是数据库和设置里保存的本地附件绝对路径仍指向 `me.baicha.baihub`。

方案（待确认）：

1. 把现有的路径修复逻辑抽成通用映射：修复模式仍按当前 `filesDir` 查找文件；导出模式则把 `me.baicha.baihub/files/...` 无条件重写为 `me.rerere.rikkahub/files/...`，保留相对路径和 URI 编码。
2. 导出设置时，在内存里重写 `assistants[].avatar`、`assistants[].background`、`assistants[].presetMessages` 中的附件，以及 `displaySetting.userAvatar`，再写入 `settings.json`。
3. 导出数据库时，只改写 `VACUUM INTO` 生成的数据库快照，不动在线数据库：扫描 `message_node.messages`，重写图片/文档/视频/音频和嵌套工具附件中的 `file://` 路径，然后 checkpoint、关闭并清理 sidecar，再放入 zip。
4. 附件在 zip 中仍使用 `upload/...`、`skills/...`、`fonts/...`、`media_creation/...` 相对路径，与原版备份格式完全一致。
5. 导回 Baihub 也保持可用：Baihub 恢复备份时会强制运行路径修复，把原版路径重新映射到当前包名。
6. 新增单元测试：路径前缀改写、设置字段改写、预设消息附件改写；构建后实际导出一次备份检查 zip 内容和 URL。

边界与风险：

- 原版与 Baihub 需要处于同一上游数据库版本（当前都是 3.0.0 / versionCode 192）；更旧的 RikkaHub 可能无法打开新 schema。
- 重写后的绝对路径按当前设备/用户推算，适用于同一设备同一用户；跨设备或工作资料导入时绝对路径可能仍需目标端修复。
- 工作区文件本来就不在备份范围内，这是上游行为；工作区记录不会因此变得可用。
- `JsonInstant` 开启了 `ignoreUnknownKeys`，以后 fork 新增普通设置字段时原版可以忽略；不要新增原版不认识的枚举值。
- 已导出的旧备份不会自动变化，需要安装新版本后重新导出；必要时可以后续增加“转换已有备份”的独立功能。

状态：方案已确认并实施，见下一条记录。

## 2026-10-19 06:41

补充：上一版只修了消息附件和头像，漏掉了聊天背景。

- 根因：聊天背景保存在 `Assistant.background`（本地 `file://` 地址），与头像字段不同，未纳入修复范围。
- 修复范围补充 `Assistant.background`，以及助手 `presetMessages` 中的本地图片/附件。
- 修复标记版本从 1 升到 2，已运行过上一版的设备会重新扫描一次。
- 新增对应单元测试，现在共 7 个用例全部通过。
- 构建：`BUILD SUCCESSFUL in 3m 35s`。
- 产物：`dist/baihub-3.0.0-arm64-v8a-修复聊天背景和图片路径.apk`（41,987,074 字节）。
- SHA-256：`CAC248D55F644DFFE67BBBE72AFC2DB3CE108C8A6B532285C999B2ECD0D2834D`。
- 校验：包名 `me.baicha.baihub`，versionCode `192`，versionName `3.0.0`，显示名 `Baihub`，仅 `arm64-v8a`。

备注：未提交、未推送。

## 2026-10-19 06:33

任务：修复从原版备份导入后图片不显示的问题。

实现：

- 新增 `data/files/LocalFileUrlRepair.kt`：把指向旧包名 `/files/` 的绝对 `file://` 路径按相对路径重映射到当前 `filesDir`；只处理已知附件目录，目标文件必须存在，并做路径越界校验。
- `MessageNodeDAO` 新增 `getAllWithFileReferences()`，只扫描包含 `file://` 的消息行。
- `RikkaHubApp` 启动时执行一次修复；检测到本次启动应用了备份恢复时强制再跑一次。
- 修复范围包含聊天消息中的图片/文档/视频/音频/嵌套工具附件，以及助手头像和用户头像。
- 使用 SharedPreferences 记录修复版本与包名，避免每次启动重复扫描；换包名或恢复备份会自动重新执行。
- 新增 `LocalFileUrlRepairTest`，6 个用例全部通过（旧包名路径、`/data/data` 形式、已存在路径、缺失目标、未知目录、路径穿越）。

构建结果：

- 命令：`gradlew.bat :app:assembleRelease`，`BUILD SUCCESSFUL in 3m 51s`。
- 产物：`dist/baihub-3.0.0-arm64-v8a-修复备份导入后图片不显示.apk`（41,986,802 字节）。
- SHA-256：`AFF16DBEFA86CA7471668C1A3DB75033D93A093CE29380345FE81CFB4C3596F6`。
- 校验：包名 `me.baicha.baihub`，versionCode `192`，versionName `3.0.0`，显示名 `Baihub`，仅 `arm64-v8a`，V2 签名有效。

备注：版本号未变，可直接覆盖安装现有 Baihub（同一签名）；首次启动会自动修复已经导入的数据。未提交、未推送。

## 2026-10-19 06:07

任务一：构建配置限定为仅 arm64。

- `app/build.gradle.kts`：`abiFilters` 仅保留 `arm64-v8a`；ABI split 仅保留 `arm64-v8a`，关闭 universal APK。
- `workspace/build.gradle.kts`：原生构建也限定 `arm64-v8a`，避免继续编译 x86 / x86_64 / armeabi-v7a。
- 验证：重新执行 `:app:assembleRelease` 成功（3m 57s），输出目录只有 `app-arm64-v8a-release.apk`，`aapt2` 确认 `native-code: 'arm64-v8a'`。
- 产物已覆盖 `dist/baihub-3.0.0-arm64-v8a-修改了包名和软件名.apk`，SHA-256 与上次一致；构建可复现。

任务二：诊断“从原版 Rikkahub 导入备份后图片不显示，但存储管理里能看到图片”。

结论：聊天记录里保存的是旧包名的绝对文件路径，备份恢复只搬运了文件内容，没有改写数据库中的路径。

- 备份写入时按 `文件夹/相对路径` 打包，见 `data/sync/BackupManager.kt:71`。
- 恢复时文件被还原到新应用的 `filesDir`，见 `data/sync/PendingRestore.kt:129`。
- 新图片写入聊天时保存的是 `file.toUri().toString()` 绝对路径，见 `data/files/FilesManager.kt:252`；原版应用的路径形如 `file:///data/user/0/me.rerere.rikkahub/files/upload/xxx.png`。
- 聊天图片直接用这个 URL 加载，见 `ui/components/message/ChatMessage.kt:468`。
- 存储管理页用 `FilesManager.getFile(entity)` 按 `filesDir + relativePath` 重新解析，见 `FilesManager.kt:102` 与 `SettingFilesPage.kt:236/390`，所以能正常显示缩略图。

候选方案：

1. 推荐：恢复时改写路径 + 启动时一次性修复已有数据。恢复阶段把数据库和 settings 中指向 `/files/` 的旧绝对路径按相对路径重映射到当前 `filesDir`；升级后对已导入的数据做一次性扫描修复（message_node JSON、助手/用户头像）。兼容 `/data/user/0/...` 与 `/data/data/...` 两种形式。
2. 只做启动时扫描修复：改动集中在应用层，但首次启动需要遍历会话记录。
3. 不改代码，重新导入修改过路径的备份：需要手工改备份数据库，易出错，不推荐。

状态：方案已确认并实施，见下一条记录。

## 2026-10-19 05:43

任务：将软件包名改为 `me.baicha.baihub`，软件名改为 `Baihub`，然后构建 Release arm64-v8a APK。

改动内容：

- `app/build.gradle.kts`：`applicationId` 由 `me.rerere.rikkahub` 改为 `me.baicha.baihub`。
- `app/src/main/res/values*/strings.xml`：`app_name` 统一改为 `Baihub`（含所有语言）。
- 保留 Kotlin `namespace` 与源码包路径 `me.rerere.rikkahub` 不变，避免大规模移动源码；用户可见的安装包 ID 由 `applicationId` 决定。
- 版本号保持上游一致：`versionName = 3.0.0`，`versionCode = 192`。
- 目标 APK：`baihub-3.0.0-arm64-v8a-修改了包名和软件名.apk`。

状态：已完成（2026-10-19 06:00）。

构建结果：

- 构建命令：`gradlew.bat :app:assembleRelease`（JDK 21，Android SDK Platform 37.2）。
- 结果：`BUILD SUCCESSFUL in 15m 48s`，504 个任务全部执行完成。
- 产物：`dist/baihub-3.0.0-arm64-v8a-修改了包名和软件名.apk`（41,982,126 字节）。
- SHA-256：`DBC205F8074FF79BAA6DDA2E33F362C27B0E9B23F46D249016DD06C027569BDF`。
- 校验：包名 `me.baicha.baihub`，versionCode `192`，versionName `3.0.0`，所有语言的显示名均为 `Baihub`，native-code 仅 `arm64-v8a`，V2 签名有效（CN=Baihub）。

本地构建配置（均未纳入 git）：

- `local.properties`：指向本机 Android SDK，并引用本地签名密钥。
- `app/google-services.json`：本地占位配置，仅用于让 google-services 插件通过构建；不连接真实 Firebase 项目。
- 签名密钥：`D:\0AI\BaiCha\Rikkahub\.keys\baihub-release.jks`（仓库目录之外，请妥善保留；丢失后无法覆盖升级已安装的 APK）。

备注：

- 修改 `applicationId` 后，新包不会继承原 RikkaHub（`me.rerere.rikkahub`）的本地应用数据，需要时通过备份导出/导入迁移。
- 本次改动未提交、未推送。
