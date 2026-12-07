# MiniClash 架构

**一句话**：单 init.d 脚本 + mihomo 内核接管全屋透明代理。UCI 做配置源，REST API 做控制面，订阅节点与规则直通内核不翻译任何协议。

## 双平面总览

```
                    控制面（脚本逻辑，静态/低频）
  ┌─────────────────────────────────────────────────────┐
  │ Mac update-subscribe.sh 拉订阅/过滤/上传 subscribe.yaml │
  │ UCI 配置 → init.d start()                            │
  │   ├─ gen_config()   头部 + 组生成 + 规则注入          │
  │   ├─ start_watchdog() 每 60s 调 guard.sh 自愈 + 上报节点│
  │   ├─ judge.sh cron  每 30min 带宽测速打分 → 选具体节点 │
  │   └─ ipt_start / dns_start  建立劫持与 DNS          │
  └──────────────┬──────────────────────┬──────────────┘
                 │ REST API (9090)      │ 写配置文件
                 ▼                      ▼
              ┌─────────────────────────────────┐
              │           mihomo 内核           │
              │  fake-ip DNS(7874) redir(7892) │
              └───────┬──────────────┬─────────┘
                      │ 规则分流      │
              ┌───────┴─────┐  ┌─────┴──────┐
              │ 节点 anytls │  │ GEOIP,CN   │
              │ → 海外      │  │ → DIRECT   │
              └─────────────┘  └────────────┘
                    数据面（LAN 设备流量，高频）
  LAN 设备 ── DNS → dnsmasq → 127.0.0.1:7874 (fake-ip)
          └─ TCP → iptables REDIRECT → 7892
```

**数据面**：LAN 设备的 DNS 被 dnsmasq 指向内核 fake-ip，TCP 被 iptables 全量 REDIRECT 进内核；内核还原真实域名后按订阅规则分流。

**控制面**：路由器只做低频编排——生成配置、启动内核、上报节点（订阅由 Mac 上传）。运行期不干预转发路径；持续动作是 judge 定时按带宽选节点、watchdog 每 60 秒探活自愈。

## 文件结构

```
root/etc/config/miniclash      UCI 配置（唯一配置源）
root/etc/init.d/miniclash      全部逻辑（生成/劫持/守护）
root/etc/miniclash/Country.mmdb GeoIP 库【不入库，update-kernel.sh 下载】
                               来源 meta-rules-dat/releases/latest/download/country.mmdb
root/etc/miniclash/cn.mrs      GeoSite 国内域名集【不入库，update-kernel.sh 下载】
                               来源 meta-rules-dat/meta/geo/geosite/cn.mrs（DNS 国内外分流用）
root/usr/bin/mihomo            内核二进制【不入库，update-kernel.sh 下载】
                               来源 mihomo/releases/download/<ver>/mihomo-<platform>-<ver>.gz
                               （两文件本地放此处，install.sh 缺失自动补齐；损坏自动重灌）
root/usr/share/miniclash/judge.sh 节点择优（cron 每 30 分钟，带宽判据 + 双确认防抖）
root/usr/share/miniclash/guard.sh 故障自愈（watchdog 每 60s 调：当前节点不通就切备用）
root/usr/share/miniclash/probe.sh 节点带宽实测底座（judge 调用；串行 1MB 下载）
root/usr/share/miniclash/meter.sh 流量字节计量（cron 每分钟，采样连接 API 算字节增量）
scripts/install.sh             root/ → 路由器 / 同步（不覆盖 UCI 配置）
scripts/update-kernel.sh       下载/更新内核 + GeoIP 到 root/（--deploy 同步并重启）
scripts/uninstall.sh           彻底卸载
subscription.url               订阅地址（一行，两个脚本共用）
scripts/update-subscribe.sh    本地拉订阅/过滤日+新节点/上传/重启
scripts/traffic.sh             查看套餐剩余流量/重置/到期（信息条目藏在订阅 proxies 段）

运行时（路由器上，非仓库）:
/etc/miniclash/config.yaml     生成的 mihomo 配置
/etc/miniclash/subscribe.yaml  本地上传的订阅（仅日+新 16 节点）
/etc/miniclash/api_secret      控制 API 密钥（随机生成）
/etc/miniclash/cn.mrs          GeoSite 国内域名集（DNS 分流用，由 update-kernel.sh 下发）
/etc/miniclash/judge.log       judge 裁决历史（每轮一行；独立轮转保留最后 2500 行 ≈ 8.7 天）
/etc/miniclash/miniclash.log   内核 warning + init.d 事件（轮转保留最后 800 行）
/var/run/miniclash_watchdog.pid  watchdog 进程号
/tmp/miniclash_judge.state     judge 防抖状态（PENDING/COUNT）

大分区（eMMC p7，ext4，55.7G/可用 52.8G，开机自动挂载 /mnt/mmcblk0p7）:
/mnt/mmcblk0p7/logs/miniclash/meter-YYYYMMDD.csv  每分钟字节增量（保留 32 天）
/tmp/miniclash-meter.state     meter 连接基线（每连接上轮 upload/download，重启重建）
```

> p7 曾长期空闲：fstab 记录的 UUID 与分区真实 UUID（`bc56f773-…`）不符，修正后开机由 block 自动挂载。

## 配置（UCI 4 字段）

| 字段 | 含义 |
|------|------|
| `enabled` | 总开关，1 启动 / 0 停止 |
| `group` | 主代理组名（自动优选，select；成员=全部节点，judge 按带宽选具体节点） |
| `node` | 当前实际节点（watchdog 每周期上报，仅供查看） |
| `check_interval` | watchdog 上报间隔（秒） |

## 启动序列

```
start()
 1. 校验 enabled 且内核存在、可执行
 2. 校验 subscribe.yaml —— 由 Mac update-subscribe.sh 上传（缺失即报错退出）
 3. gen_config —— 头部 + 组生成 + 规则注入 → config.yaml
 4. wait_wan —— 轮询最多 30s 等 WAN 拿到 IP（治开机时序竞争；手动重启立即返回零开销）
 5. 确保本地 MMDB 在位（缺失先从备份补）→ mihomo -t 真实试读，损坏再从备份恢复
 6. 启动内核（后台）
 7. start_watchdog —— 后台循环（调 guard.sh 探活自愈 + 当前节点落盘 uci node）
 8. ipt_start + dns_start —— 建立透明代理劫持与 DNS 联动
 9. 关闭 WAN GSO/TSO —— 隧道内 TLS record 超 MSS 被网卡合并大包、中间设备丢前段（配合指纹注入）
10. 幂等安装 cron —— judge 每 30 分钟择优；meter 每分钟字节计量
11. BOOT=1 前台跑一次 judge —— 实测带宽直接进当前最优节点（开机直选，绕过双确认；16 节点串行测速约 5 分钟）
```

## 停止序列

```
stop()
 1. stop_watchdog —— 停后台探活循环
 2. dns_stop + ipt_stop —— 撤 dnsmasq 注入、删 MINICLASH 链（PREROUTING 里的跳转一并摘掉）
 3. kill 内核（1s 后仍在则 kill -9）
 4. 恢复 WAN GSO/TSO 默认值
 5. 对称卸掉 start() 第 10 步装的 cron —— judge + meter 两行都删，并重启 cron
```

第 5 步是 2026-12-07 补的：此前 stop() 只停内核，cron 留着——judge/meter 在内核不在时继续空跑
（探活全失败），而下次 start() 的 `sed -i '/judge\.sh/d'` 会把**手工注释掉的** judge 行删掉重写，
等于 stop 的状态被 start 悄悄撤销。start 装哪几行、stop 就卸哪几行，模式串是同一对。

## 配置生成（gen_config）四个要点

**① 头部自有，节点/规则直通**：端口 / DNS / API 三块由脚本写死；上传订阅的 proxies（仅日+新 16 节点）与 rules 原样交给内核，订阅自带的 port/dns 等段 awk 不输出——保证运行时行为可预期。

**② 自动优选组（单池 select）**：从上传订阅提取全部节点名（过滤在本地完成），在 rules 段前生成——
`{ name: 自动优选, type: select, proxies: ['日本1',…,'新加坡8'] }`

**没有国家 url-test 组了**（2026-10-29 决策）：内核 url-test 按延迟选节点，实测它选中的恰是组内带宽最差的节点，
且延迟采样噪声 480~2770ms 根本分不出带宽（见 [单池择优](pool-selection.md)）。
现在选谁、切换、故障自愈全部自己管：judge 按带宽选节点，guard.sh 探活切换。

并把 rules 里所有 `,BoostNet` 引用改为 `,自动优选`。不用订阅自带「自动选择」组：它测 gstatic 会把日本判死，且含香港（Claude 不通）。

**③ 人工域名干预（EXTRA 块）**：在 `rules:` 最前插入一批人工规则，两类——
「订阅 DIRECT 兜底、但本网络直连不通」的海外服务 → 自动优选（Apple / 微软系）；
「国内可直连却被兜进代理」的 → DIRECT（机场订阅源站、Chrome 更新 CDN 等）。

**规则本体、每条为什么存在、实测多少，全部在 [域名干预清单](domain-rules.md)**——那是唯一真源，
改动前先读它，改完同一次提交里同步它。（本节不复制清单，避免两处漂移。）

**④ 缩进自适应**：注入行必须与订阅规则条目缩进**逐字节一致**。gen_config 用 awk 取 rules 首元素缩进，统一对齐组与规则注入；缩进不一致会让 YAML 解析吞掉 `rules[0]` 后续所有规则，表现为 "proxy [自动优选 - ...] not found"。

**⑤ TLS 指纹**：gen_config 对 proxies 段**无 `client-fingerprint` 的 flow 节点**统一注入 `firefox`（跳过已有指纹节点）。mihomo 默认指纹的 ClientHello 超 MSS(1452)，路由器 GSO/TSO 合并大包被中间设备（光猫）丢前段 → SACK 只确认尾部 → 握手永不完整 → `i/o timeout`；firefox 指纹包小单段不分片。配合 start() 关 WAN GSO/TSO，解决隧道内大数据传输间歇失败（2026-09-01 BoostNet 恢复后拨号全灭根因）。

## 透明代理（iptables）

```
PREROUTING TCP → MINICLASH 链 → 排除内网段/组播 → 放行 fnos → REDIRECT 7892
```

**只劫持 LAN 转发流量**（PREROUTING），**本机出站不劫持**——否则内核连接节点的那一跳会被重定向回自己，形成自环，表现为 `context deadline exceeded`。这是最容易回退的故障，重跑 install.sh 即可修复。

**放行 fnos（192.168.100.6）**：fnos 上跑着兜底代理（东方互联），它的上游在境外——若被本链劫持就会绕走主代理，**主代理挂时兜底反被连坐、在唯一需要它的时刻失效**（2026-10-16 实测：主机场入口故障期间，经 fnos 出网全部超时，而其端口、主机、上游直连均正常）。故在 REDIRECT 之前按源 IP 放行，让兜底独立出网。fnos 自带代理客户端，不需要路由器替它分流。

## DNS（fake-ip 国内外分流）

- **fake-ip**：`listen 127.0.0.1:7874` + `enhanced-mode: fake-ip`，域名映射到 `198.18.0.1/16`，客户端永远碰不到真实 IP；连接时内核还原真实域名再匹配规则。
- **nameserver（默认）**：全部域名经节点用国外 DoH（Cloudflare `1.1.1.1` / Google `8.8.8.8`，标 `#自动优选`）解析——不掉国内 DNS、防污染。
- **nameserver-policy（例外）**：国内域名（`rule-set:cn`，由 `cn.mrs` 提供）走国内 DoH（doh.pub/alidns）直连解析，保证国内站拿到本地 CDN；`+.lan`/`+.local` 内网域名走明文。
- **proxy-server-nameserver**：节点域名用国内真实 DNS，防 fake-ip 化导致内核连节点死循环（**必须直连**，否则 DNS 经代理解析节点域名会死循环）。
- **default-nameserver**：bootstrap（223.5.5.5 / 119.29.29.29），解析 DNS 服务器自身域名。
- **direct-nameserver**：DIRECT 命中的域名用国内 DNS 解析（223.5.5.5 / 119.29.29.29）——
  默认跟随 nameserver（国外 DoH 经节点）会把 `dl.google.com` 解析到 142.251.x 境外 IP，直连必然超时
  （2026-10-29 实测）；国内 DNS 给的才是 120.253.x 国内 CDN 节点。
- **联动**：dnsmasq 上游指向 7874，必须 `restart`（`reload` 不重读 `/tmp/dnsmasq.d/` 新文件）。
- **loopback 例外（dnsmasq 层）**：微信桌面端用 `localhost.weixin.qq.com` 连**本机** 14013/14016/14019
  服务，真实答案就是 `127.0.0.1`。fake-ip 化后流量被劫到路由器，路由器去连自己的 127.0.0.1 →
  `connection refused`（2026-10-26 实测 440 次/天）。mihomo 的 DNS 不回传 loopback 地址，
  所以这条例外写在 dnsmasq 的 drop-in 里：`host-record=localhost.weixin.qq.com,127.0.0.1`。
- **权衡**：DNS 默认出口依赖代理链路（代理抖动时海外解析受影响）；国内域名仍走国内直连，不受影响。

## 自动选优（单池 select + judge 选节点 + guard 自愈）

主组「自动优选」是 **select** 组，成员就是全部 16 个节点——**一个池子，谁好谁上**（2026-10-29 起）。
内核不参与选择（原先的"国家 url-test 组"已删除）：它按延迟选，与带宽判据冲突。

```
自动优选 (select)  ← 唯一的组
├── 日本1 … 日本8
└── 新加坡1 … 新加坡8
```

谁在什么时候做什么：

| 组件 | 频率 | 干什么 |
|---|---|---|
| `judge.sh` | cron 每 30 分钟 | 实测每个节点的**真实下载带宽**（probe.sh 经 config.yaml `listeners` 段的钉死端口串行下 1MB），按带宽排名选具体节点 `PUT` 进主组。常规门槛"连续 2 轮 + 领先 25%"；当前节点劣化到最优的 1/3 以下时单轮即切 |
| `guard.sh` | watchdog 每 60 秒（judge 每轮开头也兜底一次） | 用 mihomo delay API 探活当前节点：**两个探活 URL 都失败**且**连续两轮**失败才判不通，然后按 `/tmp/miniclash_rank` 从前往后找第一个活的切过去 |
| `init.d` watchdog | 每 60 秒 | 调 guard.sh 自愈 + 把当前节点名落盘到 UCI `node` |

内核只负责按规则转发。**机制的判据、测速底座、防抖、流量预算与实测依据，全部见
[单池择优](pool-selection.md)**——本节只留结构与调用链。

## watchdog（故障自愈 + 节点上报）

watchdog 每 `check_interval` 秒做两件事：先调 `guard.sh` 做故障自愈（当前节点不通就切备用），
再读 `GET /proxies/自动优选` 取当前节点名落盘到 UCI `node`（供查看/诊断），仅在变化时写。
单池结构下 `now` 直接就是节点名，不再有两层展开。

**为什么 judge 取代固定顺序脚本切换**：2026-08-18 下午新加坡全线劣化，脚本按固定顺序"选第一个可达的"连续 5 次切换（8→2→8→3→7→2）打地鼠——候选全是劣化节点时切谁都不稳。judge 双确认 + 25% margin 后才动，稳定无风暴。

## 流量计量（meter）

`/usr/share/miniclash/meter.sh`（cron 每分钟）解决"每月流量不够用、要找原因"。数连接次数找不到真凶（一个视频长连接顶几千个小请求），必须计**字节**。

每分钟 `GET /connections`（9090，api_secret），对每个连接读累计 `upload/download`、`sourceIP`、`host`（空回退 sniffHost/destinationIP）、`rulePayload`、`chains`（含非 DIRECT/REJECT 节点即记为代理）。与 `/tmp/miniclash-meter.state` 里该连接上一轮累计值相减得本轮字节增量，非零追加一行 `epoch,源IP,域名,规则,是否代理,下载增量,上传增量` 到当天 CSV，再用本轮存活连接重写 state。新连接首轮只建基线不计增量。文件写大分区 p7，保留 32 天。

**局限**：只统计采样时仍存活的连接；两次采样间建立又结束的短连接漏计，但其字节占比极小。视频/下载/系统更新等长连接必被抓，正是流量大头。分析据此回答：哪些域名/设备烧代理流量最多、哪些本可直连却被代理。meter 挂载失败/无连接均静默退出，不影响代理。

## 关键设计决策

| 决策 | 为什么 |
|------|--------|
| 单 init.d 脚本，无界面 | 链路简单，出问题一眼能查；配置即文档 |
| 节点与规则直通内核 | 不翻译协议，订阅格式演进由内核兜底 |
| 只劫持 PREROUTING | 防自环（内核连节点被重定向回自己） |
| 订阅本地过滤：base64 检测 + 16 节点数强校验 | 订阅常被 base64 包裹；强校验必须为 16 个日/新节点（在册仅日/新两国），不符立即拒绝，防脏订阅上传 |
| 内核/GeoIP 内置 root/ | 一条命令恢复，防 F2FS 吞文件 |
| 主组 = 单池 select（成员=全部节点），不用内核 url-test | url-test 按延迟选，实测常选中带宽最差的节点；单池后判据统一为带宽，一套判据一个决策点 |
| judge 双确认 + 25% margin 才切节点 | 杜绝"打地鼠"切换风暴（2026-08-18 教训）与测速噪声误判；最坏 30 分钟延迟 |
| 判据用真实下载带宽而非延迟 | delay API 只测 TTFB 测不出带宽；实测日本组带宽快 41% 而延迟更慢，按延迟选会稳定选到慢线路；2026-10-29 实测延迟排序还会选中带宽最差的节点 |
| 测速目标用 GitHub raw MAINTAINERS | 真实业务目标、服务端支持 Range 可取固定样本、不触发 codeload 限流 |
| 测速走 listeners 的 pinned 端口、必须串行 | 并发测速互相抢带宽、排序失真（2026-10-24 实测）；pinned 端口不干扰线上流量 |
| 海外被 DIRECT 兜底的服务注入代理 | 订阅把 apple.com / 微软域名兜成 DIRECT，本网络直连海外不通（实测超时），故在 rules 最前注入走代理。全部人工域名干预集中在一处，清单见 [域名干预清单](domain-rules.md) |
| 无指纹节点注入 `client-fingerprint: firefox` | 默认指纹 ClientHello 超 MSS，路由器 GSO 合并大包被中间设备丢前段 → 握手超时（2026-09-01 拨号全灭根因）；firefox 指纹包小单段不分片 |
| 关闭 WAN GSO/TSO | 隧道内 TLS record 超 MSS 被网卡合并大包、中间设备丢前段，配合指纹注入根治大数据传输间歇失败 |
| watchdog 调 guard.sh 自愈 + 上报 | 单池后内核不再兜底，故障切换必须自己做（60s 粒度，实测 2 秒内切走） |
| `connect-timeout: 15000`（内核建连超时） | mihomo 默认 5s 太紧，会把"慢但通"的线路判死：2026-11-16 实测 X(Cloudflare) 到部分节点要 6~10s 才建连，5s 口径下内核直接掐断 → 浏览器表现为"内容加载不出来"（curl 固定 5.00s 返回 000）；提到 15s 后同一批节点 x.com 全部 200 |
| guard 探活用两个 URL + 连续两轮确认 | 单 URL 采样噪声大（同一批 16 节点，github 超时 4 个、gstatic 超时 5 个，**失败的还不是同一批**）→ guard 把活节点当死的，2026-11-16 一天切了 606 次，每次断连 |
| 开机 wait_wan + 启动前确保 MMDB 在位 | 2026-09-25 冷启动时 WAN/MMDB 未就绪，mihomo 运行时联网下 MMDB 失败反复 fatal（折腾 15 分钟）；先就绪再拉起，一次成功 |
