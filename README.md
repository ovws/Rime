# Rime iOS · 仓输入法（Hamster）配置

本分支（`ios`）是专为 iOS「仓输入法」（Hamster）维护的 Rime 用户目录，内容与桌面端 `Office` 分支保持同步（魔然 simp 20261018 / `b86fb9a`），并针对仓输入法做了适配与精简。

## 内容

- 默认方案菜单（`default.custom.yaml`）：`moran`、`moran_fixed`、`moran_sentence`、`moran_aux`、`tiger`
- 魔然系列与依赖：`moran_*`、`tiger`、`zrlf`、`bopomofo`、`cangjie5`、`stroke`、`terra_pinyin` 等
- 个人保留：`PY_c`、`tigress` 及其依赖（`easy_english`、`core2022` 等，不在默认菜单中）
- 运行资源：`lua/`（含 `lua/zrmdb.txt`）、`opencc/`（已包含 iOS 端无法本地生成的 `.ocd2` 与对应配置）、`zh-hans-t-essay-bgc.gram`、`zh-hans-t-essay-bgw.gram`
- `hamster.yaml`：仓输入法配置（配色、键盘布局、RIME 选项等）
- `moran.custom.yaml`：魔然个人偏好（表情候选关、拼音提示关、拆分提示开、默认简体）
- 不包含桌面端与开发文件（`weasel.yaml`、`installation.yaml`、`Makefile`、`tools/`、`tests/` 等）

## 部署到仓输入法

方式一：zip 导入（推荐）

1. 打包（zip 内无根目录）：
   ```bash
   git archive --format=zip -o Rime-iOS-Hamster.zip ios
   ```
2. 把 zip 发送到手机，用系统「分享」→「仓输入法」打开并等待导入完成
3. 打开仓输入法 → RIME → 重新部署

方式二：iCloud 云盘

将本分支文件放入 iCloud 云盘的 `Hamster/RIME/Rime` 目录，然后在仓输入法中开启 iCloud 同步并「重新部署」。

方式三：Wi-Fi 上传

仓输入法 → Wi-Fi 上传方案 → 启动服务，在浏览器中把文件上传到 `Rime` 目录，然后「重新部署」。

## 仓输入法设置要点（已写入 `hamster.yaml`）

- 简繁切换键值：`std_s2t`（魔然的「繁」选项，关闭即简体）
- 部署时覆盖键盘词库文件：关闭（`overrideDictFiles: false`），避免重新部署覆盖键盘自造词
- 拷贝键盘词库文件至应用的正则（`regexOnCopyAppGroupDictFile`）：覆盖 `userdb / txt / yaml / lua / gram / opencc json / ocd2`，保证从键盘目录回写时不丢失拆分、拼音、表情候选等运行资源
- 候选注释显示开启（`displayCommentOfCandidateWord: true`），便于显示拆分与提示

## 与桌面端同步

- 桌面端改动在 `Office` 分支完成后，把对应文件同步到本分支；`hamster.yaml` 为 iOS 专用，请勿用桌面端配置覆盖。
- 更新文件后需在仓输入法中「重新部署」；重新部署后开关记忆状态可能重置。
