# 用 Cloudflare WARP 分流解除 Gemini 地区限制

> 服务端：Ubuntu 24.04 + Xray 24.12.31（VLESS + REALITY + Vision，TCP 443）
> 客户端：FlClash（mihomo 内核），**客户端零改动**
> 核心思路：不改线路、不换 VPS，只在服务端按**域名**把 Google / Gemini 的出站交给 Cloudflare WARP，其余流量照旧。

---

## 一、症状

自建节点搭好之后，Claude、YouTube、GitHub 都正常，只有 Google 系被限制：

- `curl https://www.google.com` → `302` 跳到 `google.com.hk?pref=hkredirect&hl=zh-CN`
- Gemini / AI Studio 提示 **"isn't available in your region yet"**
- Antigravity（同样走 Google 账号体系）也用不了

但出口 IP 在常见 GeoIP 库里明明是**美国**（Cloudflare `loc=US`、ipinfo 洛杉矶），说明问题不在线路，而在 **Google 自己的 IP 地区判定**（中文圈俗称「IP 送中」）。

## 二、先确认是 IP 被判、还是账号问题

在 VPS 上直接跑（无 Cookie，排除账号/浏览器干扰）：

```bash
# Google 前端代码里的区域码（CHN / USA / HKG …）
curl -sL --max-time 10 -H "Accept-Language: en-US,en" https://google.com \
  | grep -oP '\[1,null,null,\d+,\d+,"\K[A-Z]{3}' | head -1

# YouTube 官方区域接口
curl -s --max-time 10 -H "Accept-Language: en" \
  -b "CONSENT=YES+cb.20220301-11-p0.en+FX+700" https://www.youtube.com/premium \
  | grep -oP '"contentRegion":"\K[^"]+' | head -1
```

实测结果：区域码 **CHN**，`google.com` 必跳 `.hk`，而 YouTube 显示 `US` —— 典型「网段被 Google 标记」。

> 若区域码是 `USA` 却仍提示地区不支持，那多半是**账号本身**（地区、付款资料、Workspace），换 IP 没用。

## 三、试过但没用的路

| 尝试 | 结果 |
|---|---|
| RackNerd 后台换 IP（超出 72h 每次 $3） | 新 IP 还在同一 `/24`、同一 ASN 池里，「送中」是按**段**给的，换完大概率照样 |
| 开启 VPS 原生 IPv6 | 拿到 `/64`，出站正常，但 Google 区域码 v4 / v6 **都是 CHN**；YouTube 仍 US |
| 换机房 / 换供应商 | 有效，但要花钱迁机器，本次先不折腾 |

结论：出口身份要换成一个 Google 认的区，最快最省事的办法是 **WARP**。

## 四、方案原理

```
你的电脑 ──VLESS/REALITY(VPS:443)──▶ VPS
                                    ├─ geosite:youtube  ──(IPv4 直连)────▶ YouTube
                                    ├─ geosite:google / Gemini ──(SOCKS)──▶ WARP 隧道 ──▶ Cloudflare 出口 ──▶ Google
                                    └─ 其他        ──(IPv4 直连)────▶ 目标
```

- **WARP 是什么**：Cloudflare 的免费 WireGuard 出口服务。注册后给一条到 Cloudflare 的隧道，出口地址是 Cloudflare 自己的 IP，GeoIP 判 US，Google 认它。
- **为什么用 `proxy` 模式**：让 WARP 接管系统默认路由（TUN 模式）会把 VPS 全部流量——包括 SSH、VLESS 回程——都绕进 WARP，慢且危险。`proxy` 模式**只开一个本地 SOCKS5（`127.0.0.1:40000`）**，谁主动走它谁才进隧道。
- **为什么要按域名分流**：客户端（mihomo fake-ip）会把**域名**送给 Xray，Xray 的 sniffing 也能从 TLS SNI 读出域名，所以规则写 `geosite:google` 一级就够，不用维护 IP 表。域名交给 WARP 的 SOCKS5 远端解析，不会把 Google 的 DNS 泄漏到本地。
- **为什么 YouTube 单独直连**：`geosite:google` 会连带 YouTube。前面先插一条 `geosite:youtube → direct`，保留「IPv4 直连看 YouTube 无广告」的效果。
- **客户端为什么不用动**：分流发生在服务端的 outbound 选择上，客户端只看到一个普通的 VLESS 节点。

## 五、实施

### 5.1 安装并连接 WARP

```bash
curl -fsSL https://pkg.cloudflareclient.com/pubkey.gpg \
  | gpg --yes --dearmor -o /usr/share/keyrings/cloudflare-warp-archive-keyring.gpg

echo "deb [signed-by=/usr/share/keyrings/cloudflare-warp-archive-keyring.gpg] \
https://pkg.cloudflareclient.com/ $(. /etc/os-release && echo $VERSION_CODENAME) main" \
  > /etc/apt/sources.list.d/cloudflare-client.list

apt-get update && apt-get install -y cloudflare-warp

warp-cli --accept-tos registration new
warp-cli --accept-tos mode proxy
warp-cli --accept-tos proxy port 40000
warp-cli --accept-tos connect
```

非交互环境下 `warp-cli` 必须带 `--accept-tos`，否则会卡住等确认。

### 5.2 验证 WARP 出口

```bash
curl -s -x socks5h://127.0.0.1:40000 https://www.cloudflare.com/cdn-cgi/trace \
  | grep -E '^(ip|loc)='
# 期望 loc=US

curl -s -x socks5h://127.0.0.1:40000 -o /dev/null -w '%{http_code}\n' https://www.google.com/
# 期望 200（不再是 302 → .hk）
```

### 5.3 给 Xray 加 outbound 和分流规则

在 `/usr/local/etc/xray/config.json` 里：

```json
{
  "outbounds": [
    { "protocol": "freedom", "tag": "direct" },
    { "protocol": "blackhole", "tag": "block" },
    {
      "tag": "warp",
      "protocol": "socks",
      "settings": { "servers": [{ "address": "127.0.0.1", "port": 40000 }] }
    }
  ],
  "routing": {
    "domainStrategy": "AsIs",
    "rules": [
      { "type": "field", "domain": ["geosite:youtube"], "outboundTag": "direct" },
      { "type": "field",
        "domain": [
          "geosite:google",
          "domain:gemini.google.com",
          "domain:aistudio.google.com",
          "domain:generativelanguage.googleapis.com",
          "domain:ai.google.dev",
          "domain:deepmind.google"
        ],
        "outboundTag": "warp"
      }
    ]
  }
}
```

要点：

- **`direct` 必须还是 outbounds 里的第一个**（或显式写 catch-all 规则）：没匹配上的流量走第一个 outbound。
- **`youtube` 规则必须排在 `google` 前面**，否则会被 `geosite:google` 吃掉。
- 入站要开 sniffing（原配置已有）：`"sniffing": { "enabled": true, "destOverride": ["http", "tls", "quic"] }`，域名规则才能命中 TLS 流量。
- 依赖 `geosite.dat`，一般在 `/usr/local/share/xray/`。

### 5.4 重启并验证

```bash
xray -test -config /usr/local/etc/xray/config.json
systemctl restart xray

# 服务端自证
curl -s --max-time 8 https://ifconfig.me   # 非 Google 流量：仍是 VPS IPv4
```

客户端侧（TUN 或系统代理都行）：

```bash
# 经代理访问 google：期望 200，无 Location 跳转
curl -s -x http://127.0.0.1:7890 -o /dev/null -w '%{http_code} %{redirect_url}\n' https://www.google.com/
# 期望 200
```

然后无痕窗口打开 https://gemini.google.com 与 Antigravity，确认可用。实测 **Gemini 和 Antigravity 都恢复**。

## 六、坑

1. **VPS 有 IPv6 时，Xray 的 freedom 出站会自动优先走 IPv6**。如果 VPS 是双栈，`direct` 出站会悄声把普通流量也变成 IPv6 出口。要让 VPS 对外的流量仍是 IPv4，给 `direct` 的出站 settings 加：
   ```json
   { "protocol": "freedom", "tag": "direct", "settings": { "domainStrategy": "UseIPv4" } }
   ```
   （注意不是 `targetStrategy: ForceIPv4` —— Xray 不认这个值，而且静默忽略、配置照过 `xray -test`。）系统工具想一起偏好 IPv4 的话，在 `/etc/gai.conf` 加一行 `precedence ::ffff:0:0/96  100`。
2. **`warp-cli` 非交互要 `--accept-tos`**：每条子命令都带。`warp-svc` 记得 `systemctl enable`，开机自启。
3. **WARP 是共享出口**：Google 偶尔弹验证码或限流，属于正常波动。排查顺序：先 `warp-cli --accept-tos status` 看是不是 `Connected`，再怀疑配置。
4. **防火墙**：确认 `ufw` 放行 443/tcp（VLESS 入口）和 22/tcp（SSH）。WARP 的 SOCKS 只监听 `127.0.0.1:40000`，不用对外放行。
5. **调试时重启 Xray 可能会断一下 SSH**（reload 期间），连接断了重连即可，别慌。
6. 启用 IPv6 或改动 `netplan` 前先备份；若 netplan 是面板生成（文件头 `# Generated by ctrl`），面板后续改网络可能把 IPv6 加回来。

## 七、回滚

```bash
cp /root/backup-xray-config.json.bak /usr/local/etc/xray/config.json
systemctl restart xray
# 或只删掉 routing 段与 warp outbound
warp-cli --accept-tos disconnect
```

## 八、验证清单

- [ ] `curl -x socks5h://127.0.0.1:40000 https://www.google.com/` → 200
- [ ] `warp-cli --accept-tos status` → Connected
- [ ] 经客户端代理访问 `google.com` → 200，不跳 `.hk`
- [ ] Google 区域码（第二节命令）→ `USA`
- [ ] Gemini / Antigravity 可用
- [ ] YouTube 仍走 IPv4 直连
- [ ] 其他站点出口仍为 VPS 原 IPv4
