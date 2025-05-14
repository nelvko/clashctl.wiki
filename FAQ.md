### 配置下载失败或无效

- 脚本使用 `wget`、`curl` 命令进行了多次重试下载，下载成功后会使用内核对配置内容进行校验，若校验失败将在本地启动订阅转换服务进行重试，仍无效请检查订阅链接是否为有效的 `clash` 订阅。
- 解决：自行将订阅内容写入到配置文件后重新安装。[issue#14](https://github.com/nelvko/clash-for-linux-install/issues/14#issuecomment-2513303276)

### 安装 `clash` 内核

将 `resources/zip/` 路径下的 `mihomo` 内核压缩包移出或删除即可，安装时会自动下载对应架构版本的 `clash` 内核。

安装逻辑：

- `resources/zip/` 路径下无任何内核压缩包时，下载安装 `clash` 。
- 有且仅有一个内核压缩包时，安装该内核。
- `clash` 和 `mihomo` 压缩包共存时，优先安装 `mihomo` 。

注意：手动替换内核或其他命令版本时，需从官方渠道获取软件包且**勿重命名**。

### bash: clashon: command not found

- 原因：当前 `shell` 没有加载 `bashrc` 文件。
- 解决：执行下 `bash` 或 `. ~/.bashrc`。

<details>

<summary>几种运行方式的区别：</summary>

- `bash` 命令运行：当前 `shell` 开启一个子 `shell` 执行脚本，对环境的修改不会作用到当前 `shell`。

  ```bash
  # 需要有可执行权限
  $ ./install.sh
   
  # 不需要可执行权限，需要读权限
  $ bash ./install.sh
  ```

- `shell` 内建命令运行：脚本在当前 `shell` 环境中执行，变量和函数的定义对当前 `shell` 有效。

  ```bash
  # 不需要可执行权限，需要读权限
  $ . install.sh
  $ source uninstall.sh
  ```

</details>

### 无法连接外网

- 若无 ipv4 地址，咨询机场客服是否支持 ipv6 入站。

- 浏览器无法访问外网：设置里配置代理地址。[issue#60](https://github.com/nelvko/clash-for-linux-install/issues/60#issuecomment-2692151630)

- `git clone / pull / push` 无响应：[启用通过 HTTPS 的 SSH 连接](https://docs.github.com/zh/authentication/troubleshooting-ssh/using-ssh-over-the-https-port#enabling-ssh-connections-over-https)

- 无法访问 `Docker` 容器内的服务。[issue#53](https://github.com/nelvko/clash-for-linux-install/issues/53)

- 网络波动：多试几次。[issue#55](https://github.com/nelvko/clash-for-linux-install/issues/55)


### ping 不通外网

- `ping` 命令使用的是第三层中的 `ICMP` 协议，不依赖 `clash` 代理的上层 `TCP` 协议。
- 执行 `clashtun on` 开启 `Tun` 模式后可以 `ping` 通，但得到的是 fake ip，原理详见：[clash.wiki](https://clash.wiki/configuration/dns.html#fake-ip)。

### 服务启动失败/未启动

- ~~[端口占用](https://github.com/nelvko/clash-for-linux-install/issues/15#issuecomment-2507341281)~~ 已支持随机分配闲置端口。
- [系统为 WSL 环境或不具备 systemd](https://github.com/nelvko/clash-for-linux-install/issues/11#issuecomment-2469817217)

### Web控制台相关

- 无法访问：
  - 检查端口：云服务器安全组、系统防火墙的相应端口都要放行。[issue#51](https://github.com/nelvko/clash-for-linux-install/issues/51)
  - 检查绑定 IP：公网访问建议绑定 `0.0.0.0`。[issue#35](https://github.com/nelvko/clash-for-linux-install/issues/35)
- 无法登录：
  - 确保登录信息填写正确，详见：[issue#40](https://github.com/nelvko/clash-for-linux-install/issues/40#issuecomment-2655735585)
  - 使用 http 协议访问：[issue](https://github.com/haishanh/yacd/issues/816#issuecomment-1913431004)
  - 浏览器允许不安全内容：[issue](https://github.com/haishanh/yacd/issues/816#issuecomment-1925564882)
- `clashui` 使用介绍：[issue#47](https://github.com/nelvko/clash-for-linux-install/issues/47#issuecomment-2660816237)

### 其他

- 使用的加速链接可能会克隆旧版本，更换其他链接。[issue#33](https://github.com/nelvko/clash-for-linux-install/issues/33#issuecomment-2614706406)
- 校园服务器：无解，请勿再反馈相关 issue。[#142](https://github.com/nelvko/clash-for-linux-install/issues/142#issuecomment-2879622770)