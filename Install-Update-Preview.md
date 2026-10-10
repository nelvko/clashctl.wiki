# 安装/更新重构候选版

此页适用于 `install-update`，该分支尚未合入 `master`。Wiki 首页与旧 FAQ 的其余说明仍针对旧版 `master`。试用前请备份现有安装、Shell 配置和服务状态。

## 安装与升级

入口脚本和源码分支需要同时选择：

```bash
curl -fsSL https://raw.githubusercontent.com/nelvko/clash-for-linux-install/install-update/install.sh | \
  bash -s -- --branch install-update --gh-proxy https://gh-proxy.org
```

新安装默认目录为 `~/.clashctl`，配置、订阅和日志放在 `data/`。通过 `--home /绝对路径` 指定目标，优先于 `CLASHCTL_HOME`；已有 Shell 若导出了旧安装路径，未指定 `--home` 时会沿该路径升级。初装可用 `--kernel mihomo` 或 `--kernel clash`，已有安装不能直接切换内核。

没有订阅时只准备组件、服务和命令，不启动内核或设置自启。可稍后执行 `clashctl sub add --use "<URL>"` 和 `clashctl on`。通过安装器 `--sub "<URL>"` 启用有效订阅后，内核启动；支持自启的服务管理器会设置自启。旧参数 `--install-dir` 和 `--subscription` 已移除。

旧 `master` 默认安装于 `~/clashctl`。升级命令加上 `--home "$HOME/.clashctl"` 可搬迁到新默认目录；原路径升级使用 `--home "$HOME/clashctl"`，自定义路径使用对应旧绝对路径。安装器识别旧数据并保留完整备份，迁移可能短暂重启内核。

本地源码试用可执行 `bash install.sh --local --branch install-update`，依赖仍按需下载。源码目录与安装目录应分开；Git 安装使用 `clashctl update` 获取已推送提交。

分支优先级为 `--branch`、`CLASHCTL_UPDATE_BRANCH` 环境变量、已保存配置、`master`。目录优先级为 `--home`、`CLASHCTL_HOME`、`~/.clashctl`。通过 `--gh-proxy` 指定的加速前缀会保存在安装目录 `.env` 中。

日常执行 `clashctl update` 更新脚本与资源，保留配置和内核；它跟踪安装目录 `.env` 中的 `CLASHCTL_UPDATE_BRANCH`。已有 `iu` 用户须显式改为 `install-update` 才会试用此候选版；正式合并后要跟踪正式版，再改为 `master`。

## 启停变化

| 命令 | 候选版行为 |
| --- | --- |
| `clashctl on` | 设置当前终端代理，内核未运行时先启动 |
| `clashctl off` | 清除当前终端代理，内核继续运行 |
| `clashctl start` | 启动内核 |
| `clashctl stop` | 停止内核 |

`on/off` 移除 `-e`、`-s`、`--env-only`、`--service-only`；仅保留帮助选项。原先用 `off` 同时关闭内核和终端代理的操作，改为依次执行 `stop` 和 `off`。

## 失败与回退

安装失败请按输出的重试命令继续，不要删除安装状态标记。旧版迁移失败会尝试恢复旧服务、目录和 Shell 配置；若提示恢复失败，保留现场和备份。Git/压缩包更新失败会恢复原版本，恢复失败时会保留更新临时目录。

迁移备份与失败现场集中放在安装目录旁的 `.clashctl-backups/`：`backups/` 保存旧版完整目录，`failed/` 保存失败现场。具体路径以安装输出为准；已有分散的 `.bak.*`、`.failed.*` 不会自动搬动。卸载会保留恢复资料并提示路径，确认无需回退后再自行清理。

成功迁移后退回旧版，应先备份新版新增数据，使用新版卸载器清理新服务与 Shell 引导，再将 `backups/` 中对应的完整旧目录恢复到迁移前的原路径，并恢复旧服务和 Shell 引导。仓库版本回退不会自动恢复用户目录。

- [候选版使用指南](https://github.com/nelvko/clash-for-linux-install/blob/install-update/docs/guide.md)
- [回退步骤](https://github.com/nelvko/clash-for-linux-install/blob/install-update/docs/rollback-install-update.md)
- [发布验收与当前状态](https://github.com/nelvko/clash-for-linux-install/blob/install-update/docs/release-install-update.md)

若试用遇到问题，请提供版本提交、安装方式、安装路径、init 类型与相关错误输出，并先去除订阅凭据和访问密钥。
