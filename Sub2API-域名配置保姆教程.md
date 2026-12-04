# Sub2API 域名配置保姆级教程（CentOS）

> 这份教程假设你对域名、DNS、Nginx 都不熟。每个概念先用大白话解释，再告诉你**在哪操作、点什么、填什么**。
> 全程只有两个操作地点：**① 卖域名的网站** 和 **② 你的服务器**。跟着顺序做，不要跳。

---

## 目录

- [第 0 章 先把 5 个概念搞懂（5 分钟）](#第-0-章-先把-5-个概念搞懂5-分钟)
- [第 1 章 你现在有什么、还缺什么](#第-1-章-你现在有什么还缺什么)
- [第 2 章 目录地图：文件都在哪](#第-2-章-目录地图文件都在哪)
- [第 3 章 第一处操作：在域名商那里加解析（不在服务器上）](#第-3-章-第一处操作在域名商那里加解析不在服务器上)
- [第 4 章 验证解析到底成没成](#第-4-章-验证解析到底成没成)
- [第 5 章 第二处操作：在服务器上加 Nginx 站点](#第-5-章-第二处操作在服务器上加-nginx-站点)
- [第 6 章 先用 http 把域名访问测通（先别急着上 https）](#第-6-章-先用-http-把域名访问测通先别急着上-https)
- [第 7 章 上 https 证书](#第-7-章-上-https-证书)
- [第 8 章 告诉应用「我前面有代理」](#第-8-章-告诉应用我前面有代理)
- [第 9 章 关掉 2015 的公网入口](#第-9-章-关掉-2015-的公网入口)
- [第 10 章 最终验证](#第-10-章-最终验证)
- [第 11 章 出问题时怎么自己定位](#第-11-章-出问题时怎么自己定位)
- [附录 A 完整配置全文（可直接复制）](#附录-a-完整配置全文可直接复制)
- [附录 B 名词对照表](#附录-b-名词对照表)

---

## 第 0 章 先把 5 个概念搞懂（5 分钟）

### 概念 1：域名和 IP 的关系

**IP** 是你服务器的真实地址，像身份证号：`47.100.xx.xx`。能直接访问，但难记、没加密、换服务器就失效。

**域名** 是给它起的名字：`api.example.com`。好记，还能配证书。

> 类比：IP 是你家的经纬度坐标，域名是「XX 路 8 号」这个门牌。

**关键点：域名本身不含端口。** 浏览器输入 `https://api.example.com` 时，默认走 **443** 端口；输入 `http://api.example.com` 默认走 **80**。它**不会**自动走到 2015。

这就是为什么必须装 Nginx：让 Nginx 站在 443 端口上接待，再由它转给本机 2015。

### 概念 2：DNS 解析 = 一本公共通讯录

DNS 就是把「域名 → IP」登记进公共通讯录的机制。你写一条 **A 记录**，等于告诉全世界：「查 api.example.com 的，去 47.100.xx.xx」。

这条记录写在**卖你域名的那家公司**的系统里，**不在你的服务器上**。很多人卡在这里：以为要在服务器上配域名，其实是先去域名商网站配解析。

### 概念 3：Nginx 是门口接待员

Nginx 一个程序能同时服务多个域名。它靠 `server_name` 区分：

```
有人访问 api.example.com:443
        ↓
Nginx 看请求头里的 Host = api.example.com
        ↓
找到写着 server_name api.example.com; 的那一段配置
        ↓
按那段配置转发给 127.0.0.1:2015
```

所以「在服务器上添加域名」= 新建一个 `.conf` 文件，里面写 `server_name 你的域名;`。

### 概念 4：端口、反代

| 名词 | 大白话 |
|---|---|
| 端口 | 同一台机器上的不同门。2015 是 Sub2API 的门，80 是 http 的门，443 是 https 的门 |
| 反向代理 | Nginx 站在 443 门口，收到请求后自己再走到 2015 门口拿结果，然后交给访客 |
| 反代的好处 | 只暴露 443 一道门；能上证书；能限流；能隐藏内部端口 |

### 概念 5：证书

HTTPS 就是带证书的 HTTP。证书由 Let's Encrypt 免费签发，作用是让浏览器相信「这个域名确实是你在访问」，同时加密内容。没有证书，管理员的密码在网络上是明文传输的。

---

## 第 1 章 你现在有什么、还缺什么

### 1.1 检查清单

| 需要的东西 | 你现在有没有 | 怎么确认 |
|---|---|---|
| 一台公网服务器 | 有 | 你能 SSH 登进去 |
| 服务器公网 IP | 有 | 见下面 1.2 |
| 已装好 Sub2API 并能在 IP:2015 打开 | 有 | 浏览器打开过设置向导 |
| **一个域名** | ？ | 如果还没有，见 1.3 |
| 域名解析到服务器 | **缺** | 第 3 章做 |
| Nginx + 站点配置 | **缺** | 第 5 章做 |
| HTTPS 证书 | **缺** | 第 7 章做 |

### 1.2 拿到你的公网 IP

SSH 登录服务器后执行：

```bash
curl -s ifconfig.me; echo
```

输出形如 `47.100.123.45`，记下来。这是你后面填进 DNS 的值。

**别搞错**：`ip addr` 里看到的 `172.16.1.153`、`10.x.x.x`、`192.168.x.x` 都是内网地址，**不能填进 DNS**。

### 1.3 如果没有域名

买一个，20~60 元/年。常见渠道：

| 渠道 | 适合 | 备注 |
|---|---|---|
| 阿里云万网 | 服务器在阿里云 | 解析和备案一体，最省事 |
| 腾讯云 | 服务器在腾讯云 | 同上 |
| Cloudflare Registrar | 海外/不想备案 | 成本价，DNS 好用 |
| NameSilo / GoDaddy | 海外 | 便宜但界面一般 |

> 域名和服务器**不必**在同一家买，但**在国内机房用，域名必须备案**（第 3.5 节）。

假设你买的域名是 `example.com`，下面用 `api.example.com` 做示例（`api` 叫「子域名」，你也可以直接用 `example.com` 主域名）。

---

## 第 2 章 目录地图：文件都在哪

很多人「不懂」，是因为不知道东西该放哪。这张表存下来。

### 2.1 两处操作的对照

| 要配的东西 | 在哪操作 | 具体位置 |
|---|---|---|
| 域名 → IP 的对应（A 记录） | **域名商网站**（浏览器） | 阿里云/腾讯云/Cloudflare 的 DNS 控制台 |
| 域名备案 | **域名商或服务器商的备案系统** | 阿里云「备案」、腾讯云「网站备案」 |
| Nginx 站点配置 | **服务器** | `/etc/nginx/conf.d/你的域名.conf` |
| Nginx 主配置 | **服务器** | `/etc/nginx/nginx.conf` |
| 证书 | **服务器** | `/etc/letsencrypt/live/api.example.com/` |
| 应用配置 | **服务器** | `/etc/sub2api/config.yaml` |
| 服务启动参数 | **服务器** | `/etc/systemd/system/sub2api.service` |
| 访问日志 | **服务器** | `/var/log/nginx/access.log`、`error.log` |
| 应用日志 | **服务器** | `journalctl -u sub2api` |

### 2.2 CentOS 上 Nginx 的目录结构

```bash
tree -L 2 /etc/nginx 2>/dev/null || ls -R /etc/nginx | head -40
```

```
/etc/nginx/
├── nginx.conf                     ← 主配置文件（有 http 块、include conf.d/*.conf）
├── conf.d/                        ← 【站点配置目录】你的域名配置放这里
│   ├── sub2api.conf               ← 你要新建的文件
│   └── sub2api-proxy.inc          ← 公共代理参数（不要以 .conf 结尾，避免被自动加载）
├── default.d/
├── mime.types
└── ...

/var/log/nginx/
├── access.log                     ← 每个请求的记录（含客户端 IP）
└── error.log                      ← 出错信息（502 就来这里看）

/etc/letsencrypt/live/api.example.com/
├── fullchain.pem                  ← 证书链（给 nginx 用）
└── privkey.pem                    ← 私钥（给 nginx 用）

/etc/sub2api/
├── config.yaml                    ← Sub2API 的应用配置
└── .installed                     ← 安装完成标记（删了会重新走向导）

/opt/sub2api/
├── sub2api                        ← 主程序
└── data/                          ← 运行数据
```

**记住一句话**：**新建站点 = 在 `/etc/nginx/conf.d/` 里新建一个 `.conf` 文件，然后 `nginx -t` + `reload`。**

### 2.3 为什么要分两个文件

- `sub2api.conf`：写 `server { ... }` 站点主体；
- `sub2api-proxy.inc`：写公共的 `proxy_set_header` 等参数，被 `include` 多次复用。

`.inc` 不以 `.conf` 结尾，所以不会被 `include conf.d/*.conf` 自动当成站点加载——这是故意的。

---

## 第 3 章 第一处操作：在域名商那里加解析（不在服务器上）

这一章全程在**浏览器**里点，不用 SSH。

### 3.1 先确认你的域名托管在哪

打开你买域名时注册的账号，或者用命令查域名的 NS 服务器：

```bash
dig +short NS example.com
```

如果返回 `*.aliyun.com` → 在阿里云解析；`*.dnspod.net` → 腾讯云；`*.cloudflare.com` → Cloudflare。

### 3.2 阿里云（最常见）

1. 浏览器打开 <https://www.aliyun.com>，登录；
2. 右上角「控制台」；
3. 左侧菜单 →「域名」→「**云解析 DNS**」；
4. 顶部选「域名解析」，找到你的域名，点右侧「**解析设置**」；
5. 点「**添加记录**」，按下表填：

| 字段 | 填什么 |
|---|---|
| 记录类型 | `A` |
| 主机记录 | `api`（想用主域名就填 `@`；想用 www 就填 `www`） |
| 解析线路 | 默认 |
| 记录值 | 你的公网 IP，如 `47.100.123.45` |
| TTL | `10 分钟`（默认） |

6. 点「确认」。

### 3.3 腾讯云 / DNSPod

1. 打开 <https://console.cloud.tencent.com>，登录；
2. 搜「**DNSPod**」或「域名与网站 → 域名管理」；
3. 「我的域名」里找到域名，点「**解析**」；
4. 点「**添加记录**」：

| 字段 | 填什么 |
|---|---|
| 主机记录 | `api` |
| 记录类型 | `A` |
| 线路类型 | 默认 |
| 记录值 | 公网 IP |
| TTL | 600 |

5. 保存。

### 3.4 Cloudflare

1. 打开 <https://dash.cloudflare.com>，选你的域名；
2. 左侧「**DNS**」→「Records」；
3. 点「**Add record**」：

| 字段 | 填什么 |
|---|---|
| Type | `A` |
| Name | `api` |
| IPv4 address | 公网 IP |
| Proxy status | **DNS only（灰色云朵）** ← 第一次一定要选灰云 |
| TTL | Auto |

4. 「Save」。

> 灰云 = 只做解析，流量直连你的服务器，certbot 签证书才不会被干扰。证书搞定后再考虑改橙云（第 7.6 节）。

### 3.5 备案（国内服务器绕不过）

如果服务器在中国大陆机房，域名**必须完成 ICP 备案**，否则运营商侧会拦掉 80/443 的访问。表现是：`http://公网IP:2015` 能开，`http://你的域名` 打不开。

- 阿里云服务器 → 阿里云「备案」系统提交；
- 腾讯云服务器 → 腾讯云「网站备案」；
- 备案需要服务器、域名、主体信息，通常 3~20 个工作日；
- 备案期间可以继续用 `IP:2015` 过渡，不影响使用。

海外/香港服务器没有这个要求。

---

## 第 4 章 验证解析到底成没成

**这一步必须先过，再往下做。** 解析没生效就去配 Nginx，会陷入「502 还是 404」的混乱。

### 4.1 查解析结果

在任何一台能上网的机器（包括服务器自己）：

```bash
dig +short api.example.com
```

**期望**：输出你填的公网 IP，如 `47.100.123.45`。

**如果输出为空**：解析没生效或记录填错，等 5~10 分钟再试。

**如果输出的是别的 IP**：检查是不是填错了，或者域名有旧的 A 记录没删。

### 4.2 查是不是解析到了本机

```bash
echo "解析结果: $(dig +short api.example.com)"
echo "本机公网: $(curl -s ifconfig.me)"
```

两个值一致才算对。

### 4.3 用多个 DNS 交叉验证（可选）

```bash
nslookup api.example.com 8.8.8.8
nslookup api.example.com 223.5.5.5
```

两个都返回同一个 IP 就稳了。

### 4.4 解析生效时间的真相

| TTL 设置 | 生效速度 |
|---|---|
| 600 秒（10 分钟） | 通常 1~10 分钟 |
| 3600 秒 | 可能要 1 小时 |
| 刚改过记录 | 旧记录可能还在缓存里，最多等 TTL 时间 |

等不及可以换 DNS 服务器测：

```bash
dig +short @8.8.8.8 api.example.com
```

---

## 第 5 章 第二处操作：在服务器上加 Nginx 站点

这一章全程在 **SSH 里**操作。

### 5.1 安装 Nginx（如果还没装）

```bash
yum install -y nginx || dnf install -y nginx
nginx -v
```

### 5.2 SELinux 放行（CentOS 专属，最重要的一步）

CentOS 的 SELinux 默认禁止 Nginx 连接本机后端端口。**不做这一步，一定会 502**。

```bash
setsebool -P httpd_can_network_connect 1
getsebool httpd_can_network_connect
```

期望输出：`httpd_can_network_connect --> on`

### 5.3 把 Sub2API 改成只听本机

现在它是 `0.0.0.0:2015`（谁都能连）。改成只听本机，让 Nginx 做唯一入口：

```bash
sed -i 's|^Environment=SERVER_HOST=.*|Environment=SERVER_HOST=127.0.0.1|' \
  /etc/systemd/system/sub2api.service
systemctl daemon-reload
systemctl restart sub2api

grep SERVER_HOST /etc/systemd/system/sub2api.service     # 应为 127.0.0.1
ss -lntp | grep 2015                                     # 应为 127.0.0.1:2015
curl -I http://127.0.0.1:2015                            # 应返回 HTTP 响应
```

> 做完这条，`http://公网IP:2015` 立刻打不开，这是**预期结果**，不是坏了。别关 SSH 窗口。

### 5.4 检查端口没被占用

```bash
ss -lntp | grep -E ':80 |:443 '
```

有输出说明已有站点占着，先看是哪个程序（可能是默认 nginx 页面，属于正常，继续往下走即可）。

### 5.5 创建站点配置文件

文件名就是你的域名，方便管理：

```bash
vi /etc/nginx/conf.d/api.example.com.conf
```

把下面内容粘进去（**把 `api.example.com` 全部替换成你的实际域名**）：

```nginx
server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://127.0.0.1:2015;

        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade           $http_upgrade;
        proxy_set_header Connection        "upgrade";

        proxy_buffering         off;
        proxy_request_buffering off;
        proxy_read_timeout      1800s;
        proxy_send_timeout      1800s;
    }
}
```

### 5.6 逐行理解这段配置（不懂就看这里）

| 行 | 意思 |
|---|---|
| `server { ... }` | 一个站点块。一个文件里可以有多个 |
| `listen 80;` | 用 80 端口接待（http） |
| `server_name api.example.com;` | **这是「添加域名」的核心**：只有 Host 是这个域名的请求才进这个块 |
| `location / { }` | 所有路径都按下面规则处理 |
| `proxy_pass http://127.0.0.1:2015;` | 把请求转给本机的 Sub2API |
| `proxy_set_header Host $host;` | 把原始域名传给后端，后端才知道自己被谁访问 |
| `X-Real-IP / X-Forwarded-For $remote_addr` | 把**访客真实 IP** 传给后端。用 `$remote_addr` 是**覆盖**，防止访客伪造 IP |
| `Upgrade / Connection` | 支持 WebSocket 升级 |
| `proxy_buffering off;` | 关闭缓冲，流式回答才能一个字一个字出 |
| `proxy_read_timeout 1800s;` | 大模型响应慢，超时放宽到 30 分钟 |

### 5.7 检查语法并生效

```bash
nginx -t
```

**必须**看到：

```
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

然后：

```bash
systemctl enable --now nginx
systemctl reload nginx
systemctl status nginx --no-pager
```

### 5.8 如果 `nginx -t` 报错

| 报错 | 原因 | 处理 |
|---|---|---|
| `unexpected end of file` | 大括号没配对 | 检查 `}` 数量 |
| `unknown directive` | 拼写错或指令放错位置 | 对照第 5.5 节原文 |
| `duplicate default server` | 别的 conf 也 listen 80 且是 default | 找到那个文件改掉 |
| `conflicting server name` | 同一个域名写了两次 | `grep -rn "server_name" /etc/nginx/` 排查 |

---

## 第 6 章 先用 http 把域名访问测通（先别急着上 https）

**这一步很关键**：先用 http 打通，确认 DNS + Nginx + 反代三层都对，再上证书。一次只引入一个变量，出问题好定位。

### 6.1 本机自测

```bash
curl -I http://127.0.0.1:2015
curl -I -H "Host: api.example.com" http://127.0.0.1
```

两条都要有 HTTP 响应。

### 6.2 用域名自测（在服务器上）

```bash
curl -I http://api.example.com
```

**期望**：`HTTP/1.1 200 OK` 或 `302`。

如果返回的是 nginx 默认欢迎页，说明 `server_name` 没匹配上：

```bash
grep -rn "server_name" /etc/nginx/conf.d/
```

### 6.3 从你自己电脑测

浏览器打开：

```
http://api.example.com
```

能看到 Sub2API 的登录/向导页面，就说明三段链路（DNS→Nginx→Sub2API）全通。**没通不要往下走。**

### 6.4 这一步不通的定位顺序

```bash
# ① DNS 对吗
dig +short api.example.com

# ② 80 端口开吗（服务器上）
ss -lntp | grep ':80 '

# ③ 防火墙放行了吗
firewall-cmd --list-all | grep -E 'http|80'

# ④ 云安全组放行 80 了吗（浏览器控制台看）

# ⑤ nginx 有没有报错
tail -20 /var/log/nginx/error.log

# ⑥ 后端活着吗
curl -I http://127.0.0.1:2015
```

按顺序一条条过，哪一步不对就修那一步。

---

## 第 7 章 上 https 证书

### 7.1 装 certbot

```bash
yum install -y certbot python3-certbot-nginx || dnf install -y certbot python3-certbot-nginx
```

### 7.2 先确保 80 端口能从公网访问

certbot 要通过 80 端口验证域名归属：

```bash
firewall-cmd --permanent --add-service=http
firewall-cmd --reload
```

云安全组也要放行 80。**在你的电脑上**验证：

```bash
curl -I http://api.example.com
```

### 7.3 签发

```bash
certbot --nginx -d api.example.com
```

交互问答（按顺序）：

| 提示 | 选什么 |
|---|---|
| Enter email address | 填你的邮箱（到期提醒用） |
| Agree to Terms of Service | `A` |
| Share your email | `Y` 或 `N` 都行 |
| Redirect HTTP to HTTPS | **`2`（Redirect）** ← 自动改成强制 https |

成功标志：

```
Congratulations! You have successfully enabled HTTPS on https://api.example.com
```

### 7.4 certbot 改了什么

它会自动在你的 `.conf` 里加这些行（不用手写）：

```nginx
listen 443 ssl http2;
ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;
include /etc/letsencrypt/options-ssl-nginx.conf;
ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
```

查看改后的文件：

```bash
cat /etc/nginx/conf.d/api.example.com.conf
```

### 7.5 自动续期

证书 90 天有效，certbot 自带定时器会续：

```bash
systemctl status certbot-renew.timer --no-pager
certbot renew --dry-run
```

出现 `Congratulations, all simulated renewals succeeded` 就说明续期链路正常。

> **80 端口要长期保留**，续期靠它验证。签完就关 80，90 天后证书会把服务打成 502。

### 7.6 Cloudflare 用户额外一步

如果用 Cloudflare 并想开橙云代理：

1. 确认上面证书已经签好；
2. 回 Cloudflare 把 Proxy status 改成橙云；
3. SSL/TLS 模式设成 **Full (strict)**；
4. 源站防火墙只允许 Cloudflare IP 段访问 80/443。

（免费版对长连接有 100 秒上限，长流式回答可能被截断，考虑升级或用灰云直连。）

---

## 第 8 章 告诉应用「我前面有代理」

### 8.1 为什么

现在所有请求都来自 Nginx（`127.0.0.1`）。如果应用不做配置，它看到的所有访客 IP 都是 `127.0.0.1`，于是：

- 后台日志里 IP 全是本机，没法排查；
- 按 IP 的失败登录限流变成「全局限流」——一个人输错密码，可能把所有人一起挡掉。

### 8.2 怎么配

```bash
cp /etc/sub2api/config.yaml /etc/sub2api/config.yaml.bak
vi /etc/sub2api/config.yaml
```

找到 `server:` 这一段，加两行（**注意是 2 个空格缩进，不能用 Tab**）：

```yaml
server:
  trusted_proxies:
    - 127.0.0.1/32
    - ::1/128
```

检查缩进没坏：

```bash
grep -n -A3 '^server:' /etc/sub2api/config.yaml
```

重启：

```bash
systemctl restart sub2api
systemctl status sub2api --no-pager
journalctl -u sub2api -n 30 --no-pager | grep -iE 'error|proxy'
```

### 8.3 一个必须知道的安全规矩

应用的 `security.trust_forwarded_ip_for_api_key_acl` 默认是 `true`，意思是**它会信任 `X-Forwarded-For` 头**。

这意味着：**2015 端口绝对不能对公网开放**，否则任何人自己加一个 `X-Forwarded-For: 1.2.3.4` 就能伪造 IP。所以第 5.3 节（只听 127.0.0.1）和第 9 章（防火墙收口）是配套的，缺一不可。

---

## 第 9 章 关掉 2015 的公网入口

```bash
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-service=https
firewall-cmd --permanent --remove-port=2015/tcp
firewall-cmd --reload
firewall-cmd --list-all
```

云控制台安全组：删掉 2015 的入站规则，保留 80、443、SSH。

**在你自己的电脑上**验证 2015 已封：

```bash
curl -m 5 -I http://你的公网IP:2015
```

期望：超时或 `Connection refused`。

---

## 第 10 章 最终验证

逐条跑，全绿就完成了。

```bash
# 1) 解析
dig +short api.example.com

# 2) 服务只听本机
ss -lntp | grep 2015

# 3) Nginx 活着
systemctl is-active nginx

# 4) https 通
curl -I https://api.example.com

# 5) http 自动跳 https
curl -I http://api.example.com

# 6) 证书信息
echo | openssl s_client -connect api.example.com:443 -servername api.example.com 2>/dev/null \
  | openssl x509 -noout -subject -dates

# 7) 续期正常
certbot renew --dry-run

# 8) 防火墙
firewall-cmd --list-all
```

浏览器打开 `https://api.example.com`，能进后台就是成功。

---

## 第 11 章 出问题时怎么自己定位

### 11.1 三句口诀

1. **打不开** → 先 `dig` 查解析，再查防火墙/安全组；
2. **502** → 后端连不上，查 `127.0.0.1:2015` 和 SELinux；
3. **能开但是功能怪**（流式卡、IP 是 127.0.0.1）→ 查 Nginx 的 `proxy_buffering` 和应用的 `trusted_proxies`。

### 11.2 常用命令

```bash
# Nginx 错误日志（502/504 都在这）
tail -50 /var/log/nginx/error.log

# Nginx 访问日志（看请求有没有到 Nginx、IP 是什么）
tail -20 /var/log/nginx/access.log

# SELinux 拒绝记录
ausearch -m avc -ts recent | tail -20

# 后端是否活着
curl -I http://127.0.0.1:2015
systemctl status sub2api --no-pager

# 端口监听
ss -lntp | grep -E ':80 |:443 |:2015'

# 证书是否过期
echo | openssl s_client -connect api.example.com:443 2>/dev/null | openssl x509 -noout -enddate
```

### 11.3 症状对照表

| 症状 | 最可能原因 | 验证 | 处理 |
|---|---|---|---|
| 域名 ping 不通 | DNS 没配/没生效 | `dig +short 域名` | 第 3 章，等 TTL |
| 域名解析到别的 IP | 记录填错/旧记录未删 | `dig` | 改 DNS |
| 域名打不开但 IP:2015 能开 | 国内未备案 | 看是否国内机房 | 第 3.5 节 |
| 502 Bad Gateway | 后端没起 / SELinux 拦 | `curl -I 127.0.0.1:2015`；`ausearch` | 起服务；`setsebool -P httpd_can_network_connect 1` |
| 502 且 error.log 有 `Permission denied ... 2015` | SELinux | `getsebool` | 同上 |
| 403 | 目录权限 / SELinux 上下文 | `ls -l` | `restorecon -Rv /var/www/html` |
| 显示 nginx 默认页 | `server_name` 不匹配 | `grep -rn server_name /etc/nginx/` | 对齐域名 |
| `nginx -t` 报 duplicate | 多个文件都 listen 80 default | `grep -rn "listen 80" /etc/nginx/` | 改掉冲突文件 |
| certbot 超时 | 80 被挡/解析不对 | `curl -I http://域名` | 放行 80；等解析 |
| certbot `too many certificates` | 触发 LE 速率限制 | — | 等 1 周；调试用 `--staging` |
| 流式一次性输出 | gzip 压了 SSE | `grep gzip /etc/nginx/nginx.conf` | 第 11.4 节 |
| 后台 IP 全是 127.0.0.1 | 没配 trusted_proxies | `grep -A3 server: /etc/sub2api/config.yaml` | 第 8 章 |
| 换域名后旧域名还能访问 | 旧 conf 没删 | `ls /etc/nginx/conf.d/` | 删旧文件 + reload |

### 11.4 流式响应被压缩的问题

`proxy_buffering off` 只关缓冲，**不关 gzip**。如果 nginx.conf 里是 `gzip_types *`，SSE 会被攒住。

```bash
grep -n gzip /etc/nginx/nginx.conf
```

改成显式列表：

```nginx
gzip on;
gzip_types text/plain text/css application/json application/javascript application/xml image/svg+xml;
```

或者在流式站点的 `location /` 里加一行 `gzip off;`。

验证流式（逐块输出才是对的）：

```bash
curl -N https://api.example.com/v1/chat/completions \
  -H "Authorization: Bearer 你的Key" \
  -H "Content-Type: application/json" \
  -d '{"model":"你的模型","stream":true,"messages":[{"role":"user","content":"数到10"}]}'
```

---

## 附录 A 完整配置全文（可直接复制）

### A.1 `/etc/nginx/conf.d/api.example.com.conf`

> 这是**证书签完之后**的最终形态。第一次做请先用第 5.5 节的 http 版本，certbot 会自动补上 ssl 部分。

```nginx
# 限流与升级头映射（http 上下文，可放在本文件顶部）
limit_conn_zone $binary_remote_addr zone=sub2api_conn:20m;
limit_req_zone  $binary_remote_addr zone=sub2api_auth:20m rate=5r/s;
limit_req_zone  $binary_remote_addr zone=sub2api_api:40m  rate=30r/s;
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    server_name api.example.com;

    location ^~ /.well-known/acme-challenge/ {
        root /var/www/html;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl http2;
    server_name api.example.com;

    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    client_header_timeout 10s;
    client_max_body_size 256m;
    large_client_header_buffers 4 16k;
    limit_conn sub2api_conn 40;

    add_header X-Content-Type-Options nosniff always;
    add_header X-Frame-Options        SAMEORIGIN always;
    add_header Referrer-Policy        no-referrer-when-downgrade always;

    location ~ ^/(auth|api/auth)/ {
        limit_req zone=sub2api_auth burst=10 nodelay;
        proxy_pass http://127.0.0.1:2015;
        include /etc/nginx/conf.d/sub2api-proxy.inc;
    }

    location ~ ^/(v1/)?(embeddings|alpha/search)$ {
        client_max_body_size 32m;
        limit_req zone=sub2api_api burst=60 nodelay;
        proxy_pass http://127.0.0.1:2015;
        include /etc/nginx/conf.d/sub2api-proxy.inc;
    }

    location / {
        limit_req zone=sub2api_api burst=60 nodelay;
        proxy_pass http://127.0.0.1:2015;
        include /etc/nginx/conf.d/sub2api-proxy.inc;
    }
}
```

### A.2 `/etc/nginx/conf.d/sub2api-proxy.inc`

```nginx
proxy_http_version 1.1;

proxy_set_header Host              $host;
proxy_set_header X-Real-IP         $remote_addr;
proxy_set_header X-Forwarded-For   $remote_addr;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_set_header X-Forwarded-Host  $host;
proxy_set_header Upgrade           $http_upgrade;
proxy_set_header Connection        $connection_upgrade;

proxy_buffering         off;
proxy_cache             off;
proxy_request_buffering off;

proxy_connect_timeout 60s;
proxy_send_timeout    1800s;
proxy_read_timeout    1800s;
```

> 要点：`X-Forwarded-For` 用 `$remote_addr` **覆盖**，不要用 `$proxy_add_x_forwarded_for`。后者会保留访客自己塞的头，导致 IP 伪造、限流被绕过。

### A.3 `/etc/sub2api/config.yaml`（片段）

```yaml
server:
  trusted_proxies:
    - 127.0.0.1/32
    - ::1/128
```

---

## 附录 B 名词对照表

| 名词 | 英文 | 大白话 |
|---|---|---|
| 域名 | domain | 服务器的门牌号 |
| 子域名 | subdomain | `api`.example.com 里的 api |
| A 记录 | A record | 告诉 DNS「这个域名对应这个 IP」的那一行 |
| DNS | Domain Name System | 公共通讯录 |
| NS | nameserver | 你的域名由哪家 DNS 托管 |
| TTL | Time To Live | 这条记录在别处缓存多久 |
| 解析 | resolution | 把域名翻译成 IP 的过程 |
| 端口 | port | 同一台机器上的不同门：80/443/2015 |
| 反向代理 | reverse proxy | 前面的接待员把请求转给后面的服务 |
| 上游 | upstream | 被代理的那个后端（这里是 Sub2API） |
| 证书 | TLS certificate | 证明「这个域名是真的」的电子身份证 |
| 备案 | ICP filing | 国内用域名提供网站的行政登记 |
| 灰云/橙云 | DNS only / Proxied | Cloudflare 只解析 / 走它代理 |
| SSE | Server-Sent Events | 流式回答用的长连接 |

---

## 完成清单

- [ ] 有可用域名，且知道它在哪家 DNS 托管
- [ ] 已加 A 记录，`dig +short 域名` 返回公网 IP
- [ ] （国内机房）备案已完成
- [ ] `setsebool -P httpd_can_network_connect 1` 已执行
- [ ] Sub2API 只听 `127.0.0.1:2015`
- [ ] `/etc/nginx/conf.d/域名.conf` 已创建，`nginx -t` 通过
- [ ] `http://域名` 能打开
- [ ] `certbot --nginx -d 域名` 成功，`https://域名` 能打开
- [ ] `http://域名` 自动 301 跳 https
- [ ] `certbot renew --dry-run` 成功
- [ ] 防火墙/安全组只放行 80/443（+SSH），2015 已封
- [ ] `config.yaml` 里 `trusted_proxies` 已配
- [ ] 后台看到的客户端 IP 是真实 IP
- [ ] `curl -N` 流式响应逐块输出
- [ ] 后台/客户端的 Base URL 改为 `https://域名/v1`