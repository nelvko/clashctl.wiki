> 本页以下 FAQ 适用于当前 `master` 旧版。`install-update` 候选版的安装、迁移、失败重试及回退说明见 [安装/更新重构候选版](Install-Update-Preview)。

### 安装/更新候选版常见问题

- 为什么没有安装到 `~/.clashctl`？新安装默认使用该目录；已有终端的 `CLASHCTL_HOME` 可能指向旧目录。使用 `--home "$HOME/.clashctl"` 可明确指定搬迁目标。
- 参数为什么不识别？候选版使用 `--home` 指定目录、`--sub` 指定订阅，旧参数 `--install-dir`、`--subscription` 已移除。
- 为什么 `off` 后内核还在运行？候选版 `off` 只关闭当前终端代理，停止内核请执行 `clashctl stop`；`on/off` 不再支持 `-e/-s`。
- 卸载为什么保留 `.clashctl-backups`？该目录保存旧版完整备份和失败现场，供回退与排查使用。确认无需恢复后可自行清理，步骤见[回退说明](https://github.com/nelvko/clash-for-linux-install/blob/install-update/docs/rollback-install-update.md)。

以下内容仍为旧版 `master` 的 FAQ。

### 配置下载失败或无效

- 脚本使用 `wget`、`curl` 命令进行了多次重试下载，下载成功后会使用内核对配置内容进行校验，若校验失败将在本地启动订阅转换服务进行重试，仍无效请检查订阅链接是否为有效的 `clash` 订阅。
- 解决：自行将订阅内容写入到配置文件后重新安装。[issue#14](https://github.com/nelvko/clash-for-linux-install/issues/14#issuecomment-2513303276)

### bash: clashon: command not found

- 原因：当前 `shell` 没有加载 `clashctl.sh` 等脚本。
- 解决：查看 `~/.bashrc` 中是否具有加载 `clashctl.sh` 的命令，然后在当前终端执行下 `bash -i` 或 `. ~/.bashrc`。

### 无法连接外网

- 若无 ipv4 地址，咨询机场客服是否支持 ipv6 入站。

- 浏览器无法访问外网：设置里配置代理地址。[issue#60](https://github.com/nelvko/clash-for-linux-install/issues/60#issuecomment-2692151630)

- `git clone / pull / push` 无响应：[启用通过 HTTPS 的 SSH 连接](https://docs.github.com/zh/authentication/troubleshooting-ssh/using-ssh-over-the-https-port#enabling-ssh-connections-over-https)

- 无法访问 `Docker` 容器内的服务。[issue#53](https://github.com/nelvko/clash-for-linux-install/issues/53)

- 网络波动：多试几次。[issue#55](https://github.com/nelvko/clash-for-linux-install/issues/55)


### ping 不通外网

- `ping` 命令使用的是第三层中的 `ICMP` 协议，不依赖 `clash` 代理的上层 `TCP` 协议。
- 执行 `clashtun on` 开启 `Tun` 模式后可以 `ping` 通，但得到的是 fake ip，原理详见：[clash.wiki](https://clash.wiki/configuration/dns.html#fake-ip)。

### Web控制台相关

- 无法访问：
  - 检查端口：云服务器安全组、系统防火墙的相应端口都要放行。[issue#51](https://github.com/nelvko/clash-for-linux-install/issues/51)
  - 检查绑定 IP：公网访问建议绑定 `0.0.0.0`。[issue#35](https://github.com/nelvko/clash-for-linux-install/issues/35)
  - 浏览器打不开控制台时，检查本地是否使用了代理，关闭或设置直连规则：境外代理节点可能会导致请求境内ip失败

- 无法登录：
  - 确保登录信息填写正确，详见：[issue#40](https://github.com/nelvko/clash-for-linux-install/issues/40#issuecomment-2655735585)
  - 使用 http 协议访问：[issue](https://github.com/haishanh/yacd/issues/816#issuecomment-1913431004)
  - 浏览器允许不安全内容：[issue](https://github.com/haishanh/yacd/issues/816#issuecomment-1925564882)
- `clashui` 使用介绍：[issue#47](https://github.com/nelvko/clash-for-linux-install/issues/47#issuecomment-2660816237)
- 使用 https 访问 ui 面板：[issue#516](https://github.com/nelvko/clash-for-linux-install/issues/516)
### 其他

- 使用的加速链接可能会克隆旧版本，更换其他链接。[issue#33](https://github.com/nelvko/clash-for-linux-install/issues/33#issuecomment-2614706406)
- 校园服务器：无解，请勿再反馈相关 issue。[#142](https://github.com/nelvko/clash-for-linux-install/issues/142#issuecomment-2879622770)
