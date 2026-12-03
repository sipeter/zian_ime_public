# 功能更新 / Changes

[简体中文介绍](README.md) · [English overview](README.en.md)

## 0.9.8.2

- 新增万象离线上下文语法包（`.zgram`）支持，可在拼音词库设置中直接导入、开关或卸载，提升长句同音词准确率。
- 修复 26 键邻键纠错偶发抢占精确拼音候选的问题。

- Added support for importing offline Wanxiang grammar packs (`.zgram`) with toggle and removal options to improve long-sentence accuracy.
- Fixed an issue where 26-key adjacent-key correction could override exact Pinyin matches.

## 0.9.8.1

- 修复同音单字翻页时生僻字缺失的问题，优化用户自造词的全拼与简拼召回置顶体验。
- 拆分离线语音模型包，后续版本通过 Google Play 更新时无需重复下载语音模型。

- Fixed missing rare single-character candidates when paging through homophones and improved recall and ranking for user-created phrases in full and abbreviated Pinyin.
- Split the offline voice model into a separate Play Asset Pack so future Google Play updates won't need to re-download it.

## 0.9.8.0

- 升级全新离线拼音引擎，新增九键拼音、邻键纠错、模糊音、智能整句排序与上下文联想，支持导入和切换外部词库包。
- 新增键盘快捷面板与高度位置拖拽调节，优化剪贴板界面体验。

- Upgraded the offline Pinyin engine with 9-key Pinyin, typo correction, fuzzy Pinyin, smarter context prediction, and custom dictionary pack support.
- Added a quick keyboard menu, drag-to-resize keyboard controls, and a refreshed clipboard panel.

## 0.9.7.1

- 新增帮助与反馈入口，优化设置使用体验。

- Added Help & Feedback entry and improved settings experience.

## 0.9.7.0

本节说明版本功能，获取范围以你的实际发布渠道为准。

- 新增小鹤双拼、标准大千注音，完善中文简繁输出。
- 中文键盘选择与各方案设置分开，显示对应键位预览。
- 剪贴板、常用语与文字日志采用紧凑预览和全文查看。
- 改进联想及输入框兼容性。
- 继续使用内置语音识别模型，无需另行下载；保留 86 五笔、备份与恢复等功能。

This section describes version features. Availability depends on your release channel.

- Added Xiaohe double Pinyin and standard Daqian Zhuyin, with improved Simplified/Traditional Chinese output.
- Separated keyboard selection from scheme settings, with layout previews.
- Added compact previews and full-text viewing for clipboard entries, phrases and text history.
- Improved related-word suggestions and editor compatibility.
- Continues to use the bundled speech recognition model without a separate download; includes 86 Wubi and backup/restore.
