---
title: Cloudflare Tunnel + Access - Secure Remote Access to Self-hosted Services
draft: false
created: 2026-11-30 00:36
modified: 2026-11-30 00:49
tags:
  - cloudflare
  - self-hosting
  - networking
  - access-control
---

Cloudflare Tunnel 可以给 Linux 服务器上只监听本地端口的 JupyterLab、OpenCode Web 或 Grafana 提供一个 HTTPS 地址。Cloudflare Access 在入口检查登录身份和访问策略。本文用 `app.example.com` 发布 `127.0.0.1:8080` 上的测试服务，先配置邮箱白名单，再添加 Tunnel 路由。

## 1. Architecture

Cloudflare Tunnel 和 Cloudflare Access 分别负责网络连接与身份认证。

| Component | Responsibility |
|---|---|
| Cloudflare DNS | 域名解析 |
| Cloudflare Tunnel | 建立 Cloudflare 与服务器之间的连接 |
| Cloudflare Access | 用户身份认证与访问控制 |
| cloudflared | 运行在服务器上的 Tunnel Connector |
| Local Service | 实际提供功能的 Web 服务 |

浏览器请求经过 Cloudflare Edge，再经 Tunnel 到达本地服务。

```text
                         Internet
                            │
                      HTTPS Request
                            │
                  ┌─────────▼─────────┐
                  │  Cloudflare Edge   │
                  │                    │
                  │  Cloudflare Access │
                  │  Authentication    │
                  │  Authorization     │
                  └─────────┬─────────┘
                            │
                     Encrypted Tunnel
                            │
 ┌──────────────────────────┼───────────────┐
 │ Linux Server             │               │
 │                  ┌───────▼───────┐       │
 │                  │  cloudflared  │       │
 │                  └───────┬───────┘       │
 │                          │               │
 │                  ┌───────▼───────┐       │
 │                  │  Web Service  │       │
 │                  │ 127.0.0.1:8080│       │
 │                  └───────────────┘       │
 └──────────────────────────────────────────┘
```

`cloudflared` 主动建立出站连接。因此，服务可以留在 `127.0.0.1`，服务器无须开放 Web 入站端口，也无须拥有公网 IP。用户通过浏览器访问。

## 2. Prerequisites

本文采用 Dashboard 管理的 Remotely-managed Tunnel，服务器仅负责运行 `cloudflared`，路由和访问策略均通过 Cloudflare Dashboard 配置。

准备以下环境：

- 一个 Cloudflare Account。
- 一个已经接入 Cloudflare DNS 的域名。
- 一台能够访问互联网的 Linux Server。
- 一个本地 HTTP Web Service。

假设我们的域名及服务地址如下：

| Configuration | Value |
|---|---|
| Domain | `example.com` |
| Public Hostname | `app.example.com` |
| Local Service | `http://127.0.0.1:8080` |
| Allowed User | `me@example.com` |

如果只是测试，可以直接使用 Python 启动一个临时 Web 服务：

```bash
mkdir -p ~/tunnel-demo
cd ~/tunnel-demo

echo "Hello, Cloudflare Tunnel" > index.html

python3 -m http.server 8080 --bind 127.0.0.1
```

在服务器上验证：

```bash
curl http://127.0.0.1:8080
```

预期返回：

```text
Hello, Cloudflare Tunnel
```

后续配置与实际 Web Service 的技术栈无关，只需要替换对应的本地地址和端口。

## 3. Configure Cloudflare Access

先为 hostname 创建 Access Application 和 Allow Policy，再发布 Tunnel 路由。路由发布时应已有访问策略保护。

### 3.1 Initialize Zero Trust

登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)，进入 Zero Trust，完成组织初始化并选择 Free Plan。

Cloudflare 会为 Zero Trust Organization 分配一个 Team Domain，例如：

```text
my-team.cloudflareaccess.com
```

该域名主要用于身份认证，与实际应用使用的 `app.example.com` 相互独立。

### 3.2 Create an Access Application

进入：

```text
Zero Trust
└── Access controls
    └── Applications
        └── Create new application
```

选择 `Self-hosted and private` 类型（部分旧版界面显示为 `Self-hosted`）。

配置 Application：

| Field | Value |
|---|---|
| Application Name | Personal Web Service |
| Session Duration | 24 hours |
| Public Hostname | `app.example.com` |

不指定 Path，以保护该 hostname 下的全部路径，包括应用页面与 API。

Session Duration 决定应用授权会话的有效期。对于个人工具，可以根据使用频率设置更长的会话时间。

### 3.3 Configure Access Policy

在 Application 的 Access policies 中创建一条 Allow Policy。

| Field | Value |
|---|---|
| Policy Name | Personal Access |
| Action | Allow |
| Rule Type | Include |
| Selector | Emails |
| Value | `me@example.com` |

如果需要与其他人共享服务，可以在 Emails 中添加多个地址。

Cloudflare Access 默认拒绝未匹配允许策略的用户，因此个人场景只需要一条明确的 Allow Policy。

Access Policy 支持三种基本规则：

| Rule | Logic |
|---|---|
| Include | 满足至少一个 Include 条件 |
| Require | 满足全部 Require 条件 |
| Exclude | 排除满足相应条件的用户 |

例如，一个小型团队可以使用 `Emails Ending In` 允许特定组织域名的用户，再通过 Require 添加额外的身份或设备要求。

个人使用时，直接维护 Email Allowlist 即可。

### 3.4 Configure Authentication

本例使用 One-time PIN 登录。

在 Application 的 Login Methods / Identity Providers 设置中启用 `One-time PIN`。如果列表中没有该方式，可以先在 Zero Trust 的 Identity Provider 设置中启用。

访问过程如下：

1. 用户打开 `https://app.example.com`。
2. Cloudflare Access 显示登录页面。
3. 用户输入 Email。
4. Cloudflare 向符合条件的邮箱发送一次性验证码。
5. 用户完成验证，获得应用访问权限。

One-time PIN 验证邮箱身份，Access Policy 决定该邮箱能否访问这个应用。

## 4. Configure Cloudflare Tunnel

### 4.1 Create a Tunnel

进入 Cloudflare Dashboard：

```text
Networking
└── Tunnels
    └── Create a tunnel
```

部分旧版 Zero Trust Dashboard 中，该功能位于 `Networks → Connectors → Cloudflare Tunnels`。

选择 Cloudflared Connector，并为 Tunnel 指定名称：

```text
personal-server
```

创建完成后，Dashboard 会生成对应的安装命令与 Tunnel Token。

### 4.2 Install cloudflared

根据服务器的操作系统和架构，执行 Dashboard 提供的安装命令。

对于 Debian / Ubuntu，也可以通过 Cloudflare 官方 Package Repository 安装：

https://pkg.cloudflare.com/

安装后检查版本：

```bash
cloudflared --version
```

将 Tunnel 注册为系统服务：

```bash
sudo cloudflared service install <TUNNEL_TOKEN>
```

其中 `TUNNEL_TOKEN` 使用 Dashboard 生成的实际值。

Remotely-managed Tunnel 不需要在服务器上额外执行 `cloudflared tunnel login`，也不需要手动维护 ingress YAML 文件。

检查服务状态：

```bash
sudo systemctl status cloudflared
```

查看运行日志：

```bash
sudo journalctl -u cloudflared -f
```

确认服务已经启动，并在 Dashboard 中检查 Tunnel 状态是否为 `Healthy`。

Tunnel Token 用于连接对应的 Tunnel，应当作为服务器凭证保存，不要写入公开仓库。

### 4.3 Configure Published Application

选择刚刚创建的 Tunnel，进入 Routes 或 Published Applications，添加一条 Public Hostname Route。

| Field | Value |
|---|---|
| Subdomain | `app` |
| Domain | `example.com` |
| Path | 留空 |
| Service Type | HTTP |
| Service URL | `127.0.0.1:8080` |

最终建立如下映射：

```text
https://app.example.com
          │
          ▼
   personal-server
          │
          ▼
http://127.0.0.1:8080
```

通过 Dashboard 添加 Published Application 时，Cloudflare 通常会自动创建对应的 DNS Record：

```text
Type:    CNAME
Name:    app
Target:  <TUNNEL_ID>.cfargotunnel.com
Proxy:   Enabled
```

不需要将域名解析到服务器的公网 IP，也不需要在服务器上配置 HTTPS 证书。

浏览器与 Cloudflare 之间使用 HTTPS，Cloudflare 与 `cloudflared` 之间使用加密 Tunnel。本例中，`cloudflared` 与同一台服务器上的本地服务通过 HTTP 通信。

### 4.4 Enable Protect with Access

在 Published Application 的附加配置或 Origin Parameters 中找到：

```text
Access
└── Protect with Access
```

启用该选项，并按照 Dashboard 的提示选择对应的 Access Application 或填写其 Team Name、Application Audience（AUD）。

启用后，`cloudflared` 会在向本地服务转发请求前验证 Cloudflare Access 签发的 JWT。

这样形成两层检查：

- Cloudflare Edge 执行用户认证和访问策略。
- cloudflared 验证请求携带的 Access Token。

## 5. Verify the Configuration

在浏览器的无痕窗口访问：

```text
https://app.example.com
```

此时应该首先看到 Cloudflare Access 的认证页面。

使用 Access Policy 中允许的邮箱完成验证，随后即可访问实际的 Web Service。

建议验证以下场景：

| Test | Expected Result |
|---|---|
| 未登录用户访问 | 显示 Access 登录页面 |
| 已授权邮箱登录 | 成功进入应用 |
| 未授权邮箱登录 | 无法进入应用 |
| 已登录用户再次访问 | 有效会话内无须重新认证 |
| 停止本地 Web Service | Origin 连接失败 |
| 停止 cloudflared | Tunnel 不可用 |
| 通过公网 IP 直接访问服务端口 | 无法连接仅监听 loopback 的服务 |

也可以通过以下命令检查未认证的 HTTP 请求：

```bash
curl -I https://app.example.com
```

本例中，未认证请求通常会重定向到 Cloudflare Access 登录地址。

## 6. Multiple Services with a Single Tunnel

一个 Cloudflare Tunnel 可以同时承载多个 Web Service。

例如，在同一台 Linux Server 上部署多个工具：

```text
Linux Server
│
├── cloudflared
│
├── JupyterLab     :8888
├── OpenCode Web   :4096
├── Grafana        :3000
└── Dashboard      :8080
```

只需要在同一个 Tunnel 下创建多条 Published Application Routes：

| Public Hostname | Local Service |
|---|---|
| `lab.example.com` | `http://127.0.0.1:8888` |
| `code.example.com` | `http://127.0.0.1:4096` |
| `grafana.example.com` | `http://127.0.0.1:3000` |
| `dashboard.example.com` | `http://127.0.0.1:8080` |

访问结构如下：

```text
                      Cloudflare Edge
                             │
                  Access Authentication
                             │
                     personal-server
                         Tunnel
                             │
                        cloudflared
                             │
       ┌────────────┬────────┴───────┬────────────┐
       │            │                │            │
    :8888         :4096            :3000        :8080
   JupyterLab     OpenCode         Grafana     Dashboard
```

每个 hostname 可以拥有独立的 Access Application 和访问策略，也可以复用已经创建的 Access Policy。

例如：

| Application | Allowed Users |
|---|---|
| OpenCode Web | 仅个人 |
| JupyterLab | 仅个人 |
| Grafana | 开发团队 |
| Dashboard | 项目成员 |

后续新增 Web Service 时，通常只需要创建对应的 Access Application 和 Published Application Route，无须重新部署 `cloudflared`。

## 7. Troubleshooting

### 7.1 That account does not have access

如果用户无法进入应用，并看到：

```text
That account does not have access.
```

优先检查：

- Access Policy 的 Action 是否为 `Allow`。
- Include Selector 是否为 `Emails`。
- 实际登录邮箱是否与 Allowlist 中的邮箱一致。
- One-time PIN 或其他 Identity Provider 是否已在当前 Application 中启用。
- Access Application 是否配置了正确的 hostname。

这是访问策略或身份认证层的问题，通常与本地 Web Service 无关。

### 7.2 Error 1033

Cloudflare 无法找到当前 Tunnel 的健康连接。

检查：

```bash
sudo systemctl status cloudflared

sudo journalctl -u cloudflared -n 100 --no-pager
```

如果服务没有运行：

```bash
sudo systemctl restart cloudflared
```

同时检查 Dashboard 中的 Tunnel 状态，以及服务器是否可以建立到 Cloudflare 的出站连接。

### 7.3 502 Bad Gateway

Tunnel 已经连接，但 `cloudflared` 无法正常访问目标服务。

首先在服务器上检查：

```bash
curl -v http://127.0.0.1:8080
```

检查端口监听情况：

```bash
ss -lntp
```

常见原因包括：

- Web Service 尚未启动。
- Published Application 配置了错误的端口。
- HTTP / HTTPS 协议配置不一致。
- cloudflared 与 Web Service 处于不同的容器网络。

尤其是在 Docker 环境中，如果 `cloudflared` 自身运行于容器，`127.0.0.1` 指向的是该容器，而非宿主机。

此时需要使用共享 Docker Network、容器服务名称或其他可达的网络地址。

### 7.4 Cache Configuration

对于 JupyterLab、OpenCode Web、管理后台等动态应用，可以考虑显式创建 Cache Rule：

```text
Rules
└── Cache Rules
    └── Create rule
```

匹配条件：

```text
Hostname equals app.example.com
```

缓存行为：

```text
Bypass cache
```

Cloudflare 默认并不会缓存所有动态 HTML 和 API 响应，因此这不是启用 Tunnel 或 Access 的必要步骤。

显式 Bypass 可以避免后续其他 Cache Rules 意外覆盖这些内部应用的缓存行为。

## 8. Maintenance

对于使用 systemd 管理的 Remotely-managed Tunnel，日常维护主要涉及以下命令：

```bash
# Check status
sudo systemctl status cloudflared

# Restart
sudo systemctl restart cloudflared

# View logs
sudo journalctl -u cloudflared -f
```

如果通过 APT Repository 安装，可以使用：

```bash
sudo apt update
sudo apt install --only-upgrade cloudflared
```

Tunnel 的路由配置保存在 Cloudflare 端，升级 `cloudflared` 通常不需要重新创建 Tunnel、DNS Record 或 Access Application。

单 Connector 部署在服务重启期间可能产生短暂的访问中断。

Cloudflare Access 控制应用入口。用户进入应用后，角色和数据权限由应用自身管理。

## References

- [Cloudflare Tunnel — Get Started](https://developers.cloudflare.com/tunnel/get-started/)
- [Publish a Self-hosted Application](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/)
- [Cloudflare Access Policies](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/)
- [One-time PIN Authentication](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/one-time-pin/)
- [Tunnel Origin Parameters](https://developers.cloudflare.com/tunnel/reference/origin-parameters/)
- [Cloudflare Package Repository](https://pkg.cloudflare.com/)
- [Tunnel troubleshooting](https://developers.cloudflare.com/tunnel/troubleshooting/)