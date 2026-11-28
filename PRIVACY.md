[产品说明 / Documentation](https://github.com/sipeter/zian_ime_public) · [HTML](privacy.html) · [旧版政策 / Previous policy](privacy-20261116.html)
# ZianIME Privacy Policy

Updated: November 28, 2026

This policy applies to **ZianIME**, the Android voice keyboard (**com.zian.ime**) provided by **ZianStudio**. Privacy contact: **support@ziansoft.com**.

## 1. Voice and keyboard input

The microphone is used when you activate voice input. Speech recognition runs on your phone after the recognition model is available. The app does not send your recordings, typed content or recognition results to our servers for recognition, advertising or analytics. As a keyboard, it processes input and the editing context provided by the current app to enter text. Text you submit is then handled by the destination app under its own privacy practices.

## 2. Bundled speech model

The following bundled-model description applies to the updated 0.9.6.0 and 0.9.7.0 builds that include the speech recognition model. Older builds that download a model use the behavior described in the November 16, 2026 policy.

The speech recognition model is included in the installation package and prepared automatically on your phone. This version does not offer model selection or online model downloads and does not request internet permission. Speech recognition and keyboard processing run locally. Android, Google Play and any file provider you choose for backups operate separately under their own policies.

## 3. Optional text history

Saving recognized text is **off by default**. If you enable it, completed speech recognition results are stored privately on your device. The app excludes fields identified by Android as password fields and fields requesting no personalized learning; this depends on the destination app marking its fields correctly. You can browse, search, delete or export records. The optional automatic cleanup retains the latest 30 calendar days; when it is off, records remain until you delete them or clear the app data. Turning history off stops new records but does not delete existing ones.

History is stored in Android's no-backup directory. If you export records, the chosen file or storage provider is outside this private history store; deleting the in-app record does not delete an exported copy.

## 4. Local storage, backups and deletion

Clipboard history is also **off by default**. Enabling it in the clipboard panel keeps the number of copied text entries you choose (20 by default, configurable from 1 to 200; up to 10,000 characters per entry) privately on this device while the keyboard service is running and Android allows clipboard access. The app skips clipboard items marked sensitive by Android or the source app, and skips new copies observed while the keyboard is visible in a password or no-personalized-learning field. Refreshing an existing clip in such a field is deferred. When the keyboard is hidden, a previous field does not block copies from other apps. Android does not reliably identify the source window to the keyboard; protection depends on the supplied labels. Clipboard history is not uploaded and is excluded from both system backups and manual app backups. Reducing the history limit removes older excess entries after confirmation. You can delete individual entries, clear all history, or turn the feature off to delete all saved clipboard history. These actions do not change the system clipboard.

Saved phrases are text you explicitly save, such as account names or phone numbers. You can keep up to 200 phrases, with up to 10,000 characters of text and an optional title of up to 80 characters per entry. They are stored separately from clipboard history and remain when you clear or disable that history. You can edit and delete them. Saved phrases are not uploaded or included in system backups; you may explicitly select them for a manual backup.

The app stores settings, the bundled model and local keyboard dictionary data to provide its features. You can remove app-managed data through Android's app storage controls or uninstall the app. Android backup or device transfer may include keyboard settings and learned words according to your system settings and device provider; speech models, private recognition history and saved phrases are excluded. You can manually export and restore a backup of your learned words, settings and optionally recognition history and saved phrases. Exported backups are not encrypted and are saved with the file provider you choose. Restoring replaces the selected words, settings and complete phrase collection, and history for matching dates. A local copy is retained to undo the last restore; uninstalling removes that local copy. Copies you export and backups managed by your device provider must be managed separately.

## 5. Permissions and third parties

Microphone permission enables speech input and may be revoked in Android settings. The app must be enabled as an input method to function as a keyboard. This app does not require an accessibility service or PC connection. It contains no advertising SDK or app-level analytics SDK and does not require an account. Google Play and Android may separately process installation, diagnostic or backup data under their own policies and your settings.

## 6. Contact and policy updates

If you contact **support@ziansoft.com**, your email address and the information you choose to send are used to respond to your request. Please do not include private recordings or input history unless needed for your request. You may contact us with privacy questions or to request deletion of support correspondence, subject to applicable record-keeping requirements. Changes to this policy will be reflected in its update date and made available with the app or on our website.

When you choose to open a product page or GitHub Issue, the external browser and website process the connection under their own policies. Public Issues are visible to others. When available, support actions only open a draft or copy information at your request; you review and send it yourself. The app does not automatically attach recordings, input history or clipboard data. Basic support information may include the app version, Android version and device model.

# ZianIME 语音输入法隐私政策

更新日期：2026 年 11 月 28 日

本政策适用于 **ZianStudio** 提供的 **ZianIME 语音输入法（com.zian.ime）**。隐私联系邮箱：**support@ziansoft.com**。

## 1. 语音与键盘输入

您启动语音输入时，应用使用麦克风采集语音。在识别模型就绪后，语音识别在手机本地完成。应用不会将录音、键盘输入内容或识别结果发送至我们的服务器用于识别、广告或分析。作为输入法，应用处理输入和当前应用提供的编辑上下文，以完成文字输入。您提交给其他应用的文字由目标应用按照其自身隐私规则处理。

## 2. 内置语音模型

以下内置模型说明适用于内置语音识别模型的更新版 0.9.6.0 和 0.9.7.0 构建。仍需下载模型的旧构建按 2026 年 11 月 16 日政策中的联网行为运行。

语音识别模型随安装包提供，由应用在本机自动准备。本版本不提供模型选择或在线模型下载，也不申请网络权限。语音识别和键盘处理均在本机进行。Android、Google Play 及您选择的备份文件服务按照其自身政策独立运行。

## 3. 可选文字日志

保存识别文字**默认关闭**。开启后，完成的语音识别结果保存在设备内的应用私有目录。应用排除被 Android 标识为密码的输入框及声明禁止个性化学习的输入框；这依赖目标应用正确标识输入框。您可以查看、搜索、删除或导出日志。可选自动清理功能保留最近 30 个自然日；未开启时，记录将保留至您删除记录或清除应用数据。关闭日志开关只停止新增记录，不会删除已有记录。

日志存放在 Android 的不备份目录。主动导出的文件属于您选择的文件或存储服务，不再属于该私有日志目录；删除应用内记录不会删除导出副本。

## 4. 本地存储、备份和删除

剪贴板历史同样**默认关闭**。在剪贴板面板开启后，输入法服务运行且 Android 允许读取剪贴板时，按您设置的条数将最近复制的文字保存在本机私有目录（默认 20 条，可设置为 1–200 条），每条最多 10,000 个字符。减少条数时，会在确认后删除较早的多余记录。系统或来源应用标记为敏感的剪贴板内容会跳过；键盘在密码或禁止个性化学习输入框中显示时，观察到的新复制不记录，已有剪贴板的刷新暂缓处理。键盘隐藏后，旧输入框不会阻止其他应用的复制。Android 不向输入法可靠提供复制来源窗口，这些保护依赖相关应用提供的标记。剪贴板历史不上传，也不参与系统备份和应用内手动备份。您可删除单条、清空历史，或关闭开关删除全部已保存历史；这些操作不会改动系统剪贴板。

常用语是您主动保存的账号、电话号码等文字，最多 200 条，每条正文最多 10,000 个字符，可选标题最多 80 个字符。常用语独立于剪贴板历史保存，清空或关闭历史不会删除常用语；您可编辑和删除条目。常用语不上传、不参与系统自动备份，可由您在手动备份时单独勾选。

应用在本地保存设置、内置模型和键盘词库数据，以提供相应功能。您可通过 Android 的应用存储管理或卸载应用移除应用管理的数据。根据系统设置和设备提供方的行为，Android 备份或设备迁移可能包含输入法设置和用户词库；语音模型、私有识别日志及常用语不参与自动备份。您也可主动备份和恢复用户词库、设置及可选的文字日志和常用语。导出的备份未加密，由您选择的文件或存储服务保存。恢复会替换所选词库、设置、完整常用语集合及同日期日志；恢复前保留一份本机副本用于撤销上次恢复，该本机副本会随卸载删除。导出文件和设备提供方管理的备份需要单独管理。

## 5. 权限与第三方

麦克风权限用于语音输入，您可随时在 Android 设置中撤销。使用键盘需要在系统中启用本输入法。本应用不需要无障碍服务或电脑连接，不包含广告 SDK 或应用级统计分析 SDK，也不要求注册账号。Google Play 和 Android 可能依照其政策及您的设置，独立处理安装、诊断或备份数据。

## 6. 联系与政策更新

当您联系 **support@ziansoft.com** 时，您的邮箱地址及主动提供的信息用于回复您的请求。除非解决问题确有需要，请勿发送私人录音或输入日志。您可通过此邮箱咨询隐私问题或申请删除客服往来信息；适用的记录保存要求除外。本政策发生变更时，会更新日期，并通过应用或官网提供更新内容。

当您主动打开产品网页或 GitHub Issue 时，外部浏览器与网站按其政策处理连接信息，公开 Issue 可被其他人看到。如版本提供反馈操作，应用仅按您的操作打开草稿或复制信息，由您检查并自行发送；不会自动附带录音、输入历史或剪贴板内容。基础排障信息可包含应用版本、Android 版本和机型。
