# ❓常见问题

## 升级/重装时提示`Existing conffile is different from the conffile in the new package.`

忽略即可，如果想知道为什么又看不懂，请善用翻译。

## 打不开/版本号不显示/状态显示错误/找不到新增功能等一切与LuCI界面相关的问题

尝试清理浏览器缓存/使用无痕模式/更换浏览器打开。

## 插件日志提示`timeout, tun device is not online`

1. 使用TUN模式时插件需等待TUN设备创建后才可进行后续步骤。
2. 出现此情况通常是因为设备性能不足或配置文件过于复杂，可以通过在路由器Shell运行`uci set nikki.proxy.tun_timeout=60 && uci commit`，调整超时时长，`60`可以改为你需要的数字。
3. 也有可能是因为核心启动失败，请查看核心日志进行确认。

## 插件日志提示`hijack failed`

1. 确认[环境](https://github.com/nikkinikki-org/OpenWrt-nikki?tab=readme-ov-file#prerequisites)符合要求
2. 确保[依赖](https://github.com/nikkinikki-org/OpenWrt-nikki?tab=readme-ov-file#dependencies)正确安装
3. 确保kmod正确加载（运行`lsmod | grep -e '^inet_diag' -e '^nft_socket' -e '^nft_tproxy' -e '^tun'`，正确加载的情况下，会输出四条信息，缺少则为未正确加载，建议更换固件）

## 核心日志中出现直连无法连接的日志

如果不影响正常上网，忽略即可，原因出在远端，可能是因为：应用/网站的祖传代码、域名不正确、域名未正确配置解析、相关服务已下线等等，只不过是你不走透明代理时看不到这些日志现在能看到了而已。

## 核心日志中出现拒绝回环的日志

1. 如此时无法上网，请关闭路由器代理再试。（常见于Linux内核版本较低或者作为容器运行的OpenWrt系统）
2. 如果可以上网，但部分服务受影响，那么可能是核心的误判（例如哔哩哔哩直播的UDP连接），可以尝试打开`插件配置 -> 环境变量配置 -> 禁用回环检测`。

## Hysteria2 等部分协议出现断流/无法使用的情况

检查Linux内核版本是否为6.6，如果是可以尝试以下方法（任选一种）解决

1. 开启`核心环境变量配置 -> 禁用 quic-go 的通用分段卸载`，副作用是可能会减速
2. 更换使用更高（6.12）或更低（5.15）版本的Linux内核的OpenWrt系统

## 连接匹配了错误的分流规则

1. 检查是否正确的编写了规则。
2. 如果是只有 UDP 连接出现问题，检查是否是节点不支持 UDP 或者未在配置文件中的节点配置里开启 UDP。

## 我想启用`auto-route`、`auto-redirect`、`auto-detect-interface`，然而被插件强制禁用了，为什么要这样做

1. 会导致防火墙规则冲突，`auto-route`开启后核心会自行配置防火墙规则，会与插件的防火墙规则冲突，导致无法正常上网/代理。
2. `auto-route`并不能解决任何（插件带来的）问题，它只能自动配置防火墙规则，将流量导入核心，`auto-redirect`只是使用Redirect处理TCP而不用TUN，没有其他的效果。
3. 如果你一定要开启，请使用开启`仅核心`，这样插件的混入和防火墙规则将不再生效，完全遵循你的配置文件，此时可以正常开始`auto-route`和/或`auto-redirect`，相当于`裸核模式`，插件只是一个管理核心的启动器。

## 如何绕过指定的目标端口

`要代理的目标端口`选项支持设置范围，假设你要绕过目标端口为`22`，可以在`要代理的目标端口`填写`0-21 23-65535`。

## 打开面板后只有框架，不显示信息

点击设置（上方齿轮按钮），再点击`切换后端`按钮即可。

## 使用 http/socks5 代理时无法成功访问

1. 插件安装时会设置一个默认的`身份验证`信息，你可以关闭`覆盖身份验证`，或者在配置代理时正确配置用户名和密码。
2. 使用 socks5 时，请将代理设置为`socks5h://ip:port`而非`socks5://ip:port`。

## 如何配置自动更新订阅

1. 开启定时重启。
2. 将你所使用的订阅设置为优先`远程`。
3. 保存并应用。
4. 插件将会按照你配置的 cron 表达式，定时重启插件，并在启动前更新订阅。

## 如何在`Fake-IP模式`下使`绕过中国大陆 IP`和`要代理的 TCP/UDP 目标端口`功能正常工作？

1. 在`Fake-IP 过滤列表`中添加`GEOSITE:cn`或你的大陆域名的`RULE-SET`。
2. 将`Fake-IP 过滤模式`设置为黑名单模式。

让大陆域名返回真实 IP 后，上述功能即可生效。

## 为什么开启`绕过中国大陆 IP`后依旧有大陆 IP 的连接进入核心？

因为没有完美的中国大陆域名/IP 列表。

## iPhone 等设备在透明代理下高耗电

通过配置`TCP Keep Alive 空闲`和`TCP Keep Alive 间隔`可以解决，`TCP Keep Alive 空闲`设置为`600`，`TCP Keep Alive 间隔`设置为15。

## 开启`绕过中国大陆 IP`后，谷歌商店无法下载

暂时无法解决，且没有计划添加`绕过中国大陆 IP`的`黑/白名单`，建议关闭。

## 无法拉取在内网服务上的规则集/代理集，无法通过配置的入站访问内网服务

将`出站接口`配置为`未指定`即可。

## 为什么即使我关闭了透明代理里的一些选项，对应的链还存在？

这些存在的链并没有使用到（可以通过观察链的计数来判断），仅仅是存在而已。

## 如何更换核心？

核心位于`/usr/bin/mihomo`，自行下载你想要的核心替换即可。以下是x86_64平台替换为Alpha/Smart的命令，可供参考。

```
# if you want to use the smart core, replace the owner 'MetaCubeX' with 'vernesong'
# version
version=$(wget -O - https://github.com/MetaCubeX/mihomo/releases/download/Prerelease-Alpha/version.txt)
# download
wget -O mihomo-linux-amd64.gz https://github.com/MetaCubeX/mihomo/releases/download/Prerelease-Alpha/mihomo-linux-amd64-$version.gz
# extract
gzip -d mihomo-linux-amd64.gz
# move
mv mihomo-linux-amd64 /usr/bin/mihomo
# excutable
chmod +x /usr/bin/mihomo
# restart
service nikki restart
```

## 自动下载面板/GeoX数据失败，我想手动上传面版/GeoX 数据库，应该怎么做？

插件并没有提供相关功能，但是你可以通过 SFTP 上传，默认配置下，面版在`/etc/nikki/run/ui`，GeoX 数据库在`/etc/nikki/run`，上传到对应位置并正确命名即可。注意，如果你修改了`外部控制 -> UI 路径`，面板位置需对应调整。
