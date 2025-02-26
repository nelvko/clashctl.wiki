### 配置下载失败或无效

- 下载失败：脚本使用 `wget`、`curl` 命令进行了多次[重试](https://github.com/nelvko/clash-for-linux-install/blob/035c85ac92166e95b7503b2a678a6b535fbd4449/script/common.sh#L32-L46)下载，如果还是失败可能是机场限制，请自行粘贴订阅内容到配置文件：[issue#1](https://github.com/nelvko/clash-for-linux-install/issues/1#issuecomment-2066334716)
- 订阅配置无效：~~[issue#14](https://github.com/nelvko/clash-for-linux-install/issues/14#issuecomment-2513303276)~~
配置下载成功后会对其进行校验，若校验失败，将在本地启动订阅转换服务进行重试下载，仍无效请检查订阅链接是否为有效的 `clash` 订阅。

### bash: clashon: command not found

- 原因：使用 `bash install.sh` 执行脚本不会对当前 `shell` 生效。
- 解决：当前 `shell` 执行下 `bash` 即可。

<details>

<summary>几种运行方式的区别：</summary>

- `bash` 命令运行：当前 `shell` 开启一个子 `shell` 执行脚本，对环境的修改不会作用到当前 `shell`，因此不具备 `clashon`
   等命令。

  ```bash
  # 需要有可执行权限
  $ ./install.sh
   
  # 不需要可执行权限，需要读权限
  $ bash ./install.sh
  ```

- `shell` 内建命令运行：脚本在当前 `shell` 环境中执行，变量和函数的定义对当前 `shell` 有效，`root` 用户推荐这种方式执行脚本。

  ```bash
  # 不需要可执行权限，需要读权限
  $ . install.sh
  $ source uninstall.sh
  ```

</details>

### ping 不通外网

- `ping` 命令使用的是第三层中的 `ICMP` 协议，不依赖 `clash` 代理的上层 `TCP` 协议。
- 执行 `clashtun on` 后~~可以 `ping` 通~~，但得到的是 fake ip，原理详见：[clash.wiki](https://clash.wiki/configuration/dns.html#fake-ip)。

### 服务启动失败/未启动

- [端口占用](https://github.com/nelvko/clash-for-linux-install/issues/15#issuecomment-2507341281)
- [系统为 WSL 环境或不具备 systemd](https://github.com/nelvko/clash-for-linux-install/issues/11#issuecomment-2469817217)

### 安装 `clash` 内核

将 `resources/zip/` 路径下的 `mihomo` 内核压缩包移出或删除即可，安装时会自动下载对应架构版本的 `clash` 内核。

安装逻辑：

- `resources/zip/` 路径下无任何内核压缩包时，默认下载安装 `clash` 。
- 有且仅有一个内核压缩包时，安装该内核。
- `clash` 和 `mihomo` 压缩包共存时，优先安装 `mihomo` 。

注意：手动替换内核或其他命令版本时，需从官方渠道获取软件包且**勿重命名**。
