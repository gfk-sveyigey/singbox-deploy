# Sing-box 多协议一键部署脚本

一个强大的 Sing-box 自动化部署工具，支持SS/HY2/TUIC/VLESS Reality/AnyTLS Reality 协议自选部署和线路机 VLESS Reality 中转的完整解决方案。

---

## ✨ 主要特性

### 🎯 部署机功能

- ✅ **一键安装** - 自动部署 Sing-box 最新服务端
- ✅ **自动生成** - 自动生成 密钥和配置文件，Reality 自选或默认SNI
- ✅ **多系统支持** - 支持 Alpine, Debian, Ubuntu, CentOS, RHEL, Fedora 等操作系统
- ✅ **开机自启** - 自动配置 Systemd / OpenRC 开机自启，崩溃自动拉起服务端
- ✅ **连接 IP** - 自动获取公网 IP 或手动输入 连接IP/DDNS域名 并生成客户端链接
- ✅ **管理工具** - 输入 sb 指令进入管理界面查看节点链接、重置端口、服务端控制查看等功能

### 🔗 线路机功能

- ✅ **一键生成** - 从落地机直接生成线路机安装脚本
- ✅ **Reality 入站** - 自动部署 VLESS Reality 入站
- ✅ **灵活端口** - 支持自动寻找空闲端口或手动指定
- ✅ **流量转发** - 自动转发流量到落地机SS节点
- ✅ **完整链接** - 生成可用的 VLESS Reality 客户端链接

## 🙏 特别鸣谢以下商家对本项目的赞助支持

<div align="center">

<table>
  <tr>
    <td align="center" width="220">
      <a href="https://app.kaze.network/" target="_blank">
        <img src="https://app.kaze.network/templates/lagom2/assets/img/logo/logo_big.634794647.svg" width="100" alt="Kaze" />
        <br><sub><b>Kaze</b></sub>
      </a>
    </td>
    <td align="center" width="220">
      <a href="https://yuusei.io/" target="_blank">
        <img src="https://github.com/caigouzi121380/singbox-deploy/blob/main/yuu.svg" width="100" alt="Yuusei Network" />
        <br><sub><b>Yuusei Network</b></sub>
      </a>
    </td>
    <td align="center" width="220">
      <a href="https://lxc.lazycat.wiki" target="_blank">
        <img src="https://lxc.lazycat.wiki/upload/logo2.png" width="100" alt="懒猫云" />
        <br><sub><b>懒猫云</b></sub>
      </a>
  

  </tr>
</table>

</div>

## ✅ 一键部署命令

安装全功能 sing-box：

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/gfk-sveyigey/singbox-deploy/main/install-singbox-yyds.sh)"
```

## 从外部机器获取节点链接和配置

运行 `sb`，选择「开启 HTTP 分享（开机自启）」。需要安装包含 `httpd` 的 BusyBox；使用 IPv6 时还需要 BusyBox 支持 IPv6。不需要 Python 或 TLS 证书。

输入用于访问的本机 IP、监听端口（默认 `8443`）和令牌。令牌留空会自动生成；自定义令牌可使用字母、数字、`-`、`_`、`.`、`~`，长度受文件系统单段路径限制（通常为 255 字节）。

```text
http://192.0.2.10:8443/令牌/tylj
http://192.0.2.10:8443/令牌/singbox
http://192.0.2.10:8443/令牌/mihomo
http://[2001:db8::10]:8443/令牌/tylj
http://[2001:db8::10]:8443/令牌/singbox
http://[2001:db8::10]:8443/令牌/mihomo
```

`tylj` 是纯文本节点链接（每行一条）；`singbox` 是服务端 `/etc/sing-box/config.json` 的原样副本，不是客户端配置；`mihomo` 是 Mihomo 客户端 YAML 配置。三个文件都是启动时生成的快照，节点变更后请关闭并重新开启分享。

**HTTP 不加密。服务端配置可能包含密码和 Reality 私钥。** 只在可信网络使用，并用防火墙将该 TCP 端口限制为可信来源。不要公开完整地址。分享默认关闭。开启成功后由 systemd 或 OpenRC 管理，退出 `sb` 不会停止服务，重启后继续使用原端口、令牌和快照。选择「关闭 HTTP 分享（取消开机自启）」会停止服务、取消开机自启，并删除分享副本；不会修改原配置。

## Mihomo 客户端配置

安装完成后会额外生成 `/etc/sing-box/mihomo.yaml`，面向较新的 **Mihomo（Clash Meta）** 内核。导出会保留已部署的 Shadowsocks、Hysteria2、TUIC、VLESS Reality 和 AnyTLS Reality 节点。AnyTLS Reality 的参数会原样保留给支持它的客户端；不支持的客户端可能忽略参数、连接失败或拒绝导入，请按需移除该节点及代理组中的同名条目。已有部署可用更新版 `sb` 的 `c` 选项或 `sb --generate-mihomo` 生成；节点变更后也可用同样方式刷新。

这个文件含客户端节点凭据，但不包含服务端 Reality 私钥，开启 HTTP 分享后可通过 `/令牌/mihomo` 获取。Hysteria2 和 TUIC 沿用安装脚本的自签名证书方案，客户端配置会跳过证书校验。
