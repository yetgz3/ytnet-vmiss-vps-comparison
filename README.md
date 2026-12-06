# YT.NET vs VMISS：同价位谁的配置更实在？香港、日本、美国逐档对位，续费与退款条款怎么算（附 YT.NET 全套餐价格表）

同样买一台香港 1 核 1G 的小机器，YT.NET 的 HK.N3.P 标价 ¥21/月，给 200Mbps 端口和 300GB 月流量；VMISS 的香港 BGP 基础款是 C$5/月（按 1 加元≈5.3 元算约 ¥26.5），端口 100Mbps，流量同为 300GB。同档位 YT.NET 月费低 5 元左右，端口翻倍。

价差不止这一处。往下看会发现两家的产品逻辑完全不同：YT.NET 在同样价钱里堆 CPU、内存和端口，VMISS 则把同一个城市拆成 BGP、INTL、TRI、IIJ 好几条线路分开卖，贵的部分买的是路由。这篇文章把两家的在售机型、六个同价位对位、两年实际支出，以及各自已经被记录在案的短板一次讲清。

> **多数人该买哪个**：预算压在 ¥25/月以内、只要一台香港节点做中转或轻量业务，YT.NET 的 **HK.N3.P（1 vCPU / 1GB / 10GB / 200Mbps / 300GB，¥21/月）** 是同档里配置最宽的一档，比 VMISS 香港 BGP 基础款端口高一倍、月费低约 5 元。要 2 核 2G 就上 **HK.N3.L（¥35/月，300Mbps / 600GB）**，这个价格 VMISS 那边只能买到 1 核 1G 的香港 INTL 年付款。
>
> 👉 [查看 YT.NET 香港节点当前价格与库存](https://cloud.yt.net/deploy/hk-vps?ref=24595)

## YT.NET 全部在售机型与价格

下面几张表是 YT.NET 官网当前列出的机型，分成香港常规款、香港大带宽与不限流量款、海外节点、中国大陆与独立服务器四组。价格是页面标价，标注了划线价和折扣的按页面原样保留。

官网这两页只列了 IP 类型、CPU、内存、硬盘、端口速率和月流量，没有标 CN2、9929、CMI 这类线路名称。下单前如果你对路由有硬性要求，需要直接问客服拿到具体走线，或者收到机器后自己测。

### 香港常规款

| 套餐 | 配置（vCPU / 内存 / 硬盘） | 端口 · 月流量 | 价格 | 选购 |
| --- | --- | --- | --- | --- |
| HK.N3.P | 1 / 1GB / 10GB | 200Mbps · 300GB | ¥21/月 | [前往](https://cloud.yt.net/deploy/hk-vps?ref=24595) |
| HK.N3.L | 2 / 2GB / 20GB | 300Mbps · 600GB | ¥35/月 | [前往](https://cloud.yt.net/deploy/hk-vps?ref=24595) |
| HK.N3.M | 4 / 4GB / 50GB | 500Mbps · 1500GB | ¥58/月 | [前往](https://cloud.yt.net/deploy/hk-vps?ref=24595) |
| HK.N4.A | 2 / 2GB / 20GB | 200Mbps · 500GB | ¥22/月 | [前往](https://cloud.yt.net/deploy/hk-vps?ref=24595) |
| HK.N4.B | 4 / 4GB / 50GB | 350Mbps · 1000GB | ¥38/月 | [前往](https://cloud.yt.net/deploy/hk-vps?ref=24595) |
| HK.AMD.E | 2 / 2GB / 20GB | 300Mbps · 1TB | ¥300/年（划线 ¥400） | [前往](https://cloud.yt.net/deploy/hk-vps?ref=24595) |
| HK.TKO.A | 1 / 1GB / 10GB | 180Mbps · 350GB | ¥22/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| HK.TKO.B | 2 / 2GB / 15GB | 220Mbps · 600GB | ¥31/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| HK.TKO.C | 4 / 4GB / 20GB | 300Mbps · 1000GB | ¥45/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| HK.ES.B | 1 / 1GB / 15GB | 500Mbps · 800GB | ¥38/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| HK.ES.C | 2 / 2GB / 20GB | 1000Mbps · 1200GB | ¥50/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| HK.ES.D | 4 / 4GB / 25GB | 1200Mbps · 1500GB | ¥88/月（八折） | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| HK.ES.X | 8 / 8GB / 50GB | 200Mbps · 不限流量 | ¥148/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| HK.ES.E | 8 / 16GB / 80GB | 300Mbps · 不限流量 | ¥198/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| HK.ES.S | 8 / 16GB / 100GB | 500Mbps · 不限流量 | ¥298/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| HK.BGP.B | 2 / 2GB / 20GB | 1Gbps · 3TB | ¥68/月（划线 ¥88，七七折） | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| HK.BGP.F | 4 / 4GB / 200GB | 1000Mbps · 5000GB | ¥138/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| HK.IX.Nano | 1 / 1GB / 15GB | 1Gbps · 650GB | ¥25/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |

### 香港小端口与不限流量款

| 套餐 | 配置 | 端口 · 月流量 | 价格 | 选购 |
| --- | --- | --- | --- | --- |
| HK.VIP.Nano | 2 / 2GB / 20GB | 20Mbps · 300GB | ¥38/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| HK.VIP.D | 4 / 4GB / 50GB | 30Mbps · 500GB | ¥68/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| HK.VIP.F | 8 / 8GB / 100GB | 35Mbps · 1000GB | ¥89/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| HK.CLD.X | 2 / 2GB / 30GB | 20Mbps · 不限流量 | ¥50/月（九四折） | [前往](https://cloud.yt.net/deploy/hk-vps?ref=24595) |
| HK.CLD.X2 | 4 / 4GB / 40GB | 35Mbps · 不限流量 | ¥85/月 | [前往](https://cloud.yt.net/deploy/hk-vps?ref=24595) |
| HK.CLD.X3 | 8 / 8GB / 200GB | 50Mbps · 不限流量 | ¥128/月 | [前往](https://cloud.yt.net/deploy/hk-vps?ref=24595) |

VIP 和 CLD 这两组端口只有 20–50Mbps，卖点是流量不限，适合长期挂机、跑同步或小流量常驻服务。拿它们当主力上网节点会很难受，端口本身就限制了并发。

### 日本、美国、德国

| 套餐 | 配置 | 端口 · 月流量 | 价格 | 选购 |
| --- | --- | --- | --- | --- |
| JP.BGP.Nano | 1 / 1GB / 10GB | 1000Mbps · 1000GB | ¥25/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| JP.BGP.Core | 2 / 2GB / 15GB | 1500Mbps · 2000GB | ¥45/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| JP.BGP.Turbo | 4 / 4GB / 20GB | 2000Mbps · 3000GB | ¥68/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| US.LAX.Nano | 1 / 1GB / 10GB | 200Mbps · 500GB | ¥29/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| US.LAX.Core | 2 / 2GB / 15GB | 300Mbps · 1000GB | ¥50/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| US.LAX.Turbo | 4 / 4GB / 20GB | 450Mbps · 2000GB | ¥108/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| DE.FRA.A | 1 / 1GB / 10GB | 300Mbps · 500GB | ¥21/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| DE.FRA.B | 2 / 2GB / 20GB | 350Mbps · 1000GB | ¥39/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| DE.FRA.C | 4 / 4GB / 50GB | 400Mbps · 2000GB | ¥85/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |

德国 ¥21/月这一档是本文所有对比里唯一没有对手的项，VMISS 六个机房不含欧洲大陆。

### 中国大陆节点与独立服务器

| 套餐 | 配置 | 端口 · 月流量 | 价格 | 选购 |
| --- | --- | --- | --- | --- |
| CQ.CU.B | E5-2630 v4 × 1 / 64GB / 800GB | 100Mbps · 7500GB | ¥299/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| CQ.CU.A | 8259CL × 1 / 64GB / 960GB | 125Mbps · 7500GB | ¥399/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| HK.DS.M | E5-2630 V2 × 1 / 32GB / 480GB | 1000Mbps · 10TB | ¥350/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| HK.DS.P | 6248 × 1 / 64GB / 1024GB | 2000Mbps · 40TB | ¥750/月（划线 ¥800） | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| HK.DS.S | 6248 × 1 / 128GB / 6000GB | 2000Mbps · 40TB | ¥800/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| HK.DS.B | 8259CL × 2 / 128GB / 2000GB | 1000Mbps · 40TB | ¥1200/月 | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| DS.ES.F | 4114 × 1 / 32GB / 800GB | 1000Mbps · 10TB | ¥399/月（划线 ¥500，六折） | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| DS.ES.C | 5120 × 1 / 64GB / 800GB | 2000Mbps · 40TB | ¥700/月（划线 ¥800，七五折） | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| DS.ES.A | 8163 × 1 / 32GB / 800GB | 2000Mbps · 40TB | ¥800/月（八三折） | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| DS.ES.D | 8163 × 1 / 128GB / 800GB | 2000Mbps · 40TB | ¥900/月（划线 ¥1200，七五折） | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| DS.ES.B | 6138 × 2 / 256GB / 1920GB | 2000Mbps · 30TB | ¥1500/月（划线 ¥1800，八八折） | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| SZ.ZQ.A | 2 / 4GB / 20GB | 300Mbps · 300TB | ¥3000/月（划线 ¥5000，六五折） | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |
| SZ.ZQ.B | 4 / 8GB / 50GB | 1000Mbps · 300TB | ¥6500/月（划线 ¥10000） | [前往](https://cloud.yt.net/server/sz-ct?ref=24595) |

表格里的库存状态会变，部分机型抓取时显示缺货，能不能下单以结算页实时显示为准。划线价与折扣价的关系也建议下单前找客服确认一次，尤其是 HK.AMD.E 这种年付款，续费按哪个价走要问清楚。

## 同价位逐档对位：差的不只是钱

VMISS 的在售价格以 2026 年 11 月 20 日核对的版本为准，人民币按 1 加元≈5.3 元折算，不含任何折扣码。

| 场景 | YT.NET | VMISS | 差在哪 |
| --- | --- | --- | --- |
| 香港 1C1G 入门 | HK.N3.P，1C/1G/10G，200Mbps/300GB，¥21/月 | 香港 BGP 基础，1C/1G/10G，100Mbps/300GB，C$5≈¥26.5/月 | YT.NET 便宜约 5 元，端口翻倍 |
| 香港 2C2G | HK.N3.L，2C/2G/20G，300Mbps/600GB，¥35/月 | 香港 BGP 高配 4G，2C/4G/40G，100Mbps/1000GB，C$12≈¥64/月 | YT.NET 便宜约 29 元，但内存、硬盘、流量各少一档 |
| 香港年付 | HK.AMD.E，2C/2G/20G，300Mbps/1TB，¥300/年 | 香港 INTL 年付，1C/1G/10G，500Mbps/1000GB，C$30≈¥159/年 | VMISS 便宜约 141 元，配置低一档 |
| 美国 1C1G | US.LAX.Nano，1C/1G/10G，200Mbps/500GB，¥29/月 | 洛杉矶 TRI 1G，1C/1G/10G，200Mbps/500GB，C$8≈¥42/月 | 配置完全一致，YT.NET 便宜约 13 元 |
| 日本 1C1G | JP.BGP.Nano，1C/1G/10G，1000Mbps/1000GB，¥25/月 | 东京 STD 三网优化 1G，1C/1G/10G，100Mbps/400GB，C$12≈¥64/月 | YT.NET 便宜约 39 元，端口十倍、流量两倍多 |
| 韩国 | 无韩国节点 | 韩国 INTL 基础，1C/1G，50Mbps/300GB，C$4.5≈¥24/月 | 只有 VMISS 有 |

美国那一档最能说明问题：两边配置一模一样，YT.NET 便宜 13 元，但 VMISS 的洛杉矶 TRI 是全文唯一被第三方实测反复认可的机型，三网稳定在 150Mbps 左右，深电 ping 155ms、0% 丢包。YT.NET 的 US.LAX 系列在这份公开资料里没有对应的实测，谁快谁慢目前没有数据可判。

日本那一档反过来，YT.NET 的端口和流量都是数倍，但 VMISS 东京 TRI 卖的是三网优化这条路由，YT.NET 页面没标线路，两者的钱花在了不同地方。

## VMISS 已经被实测出来的短板

这一节的数据全部来自 2025 年 12 月的一份第三方横评，覆盖 13 款机型，作者自费购买加官方提供机器，共 77 张实测截图。价格是 2026 年 11 月 20 日重新核对的当前在售价。这不是本文作者的当期实测，看的时候请注意时间差。

不推荐直接买的几条线：

- **洛杉矶 CMIN2**：电信丢包 20%、联通 7%，作者的原话是“基本不可用”。
- **洛杉矶 9929**：联通走自家 9929 仍然丢包，电信也丢。
- **香港 DC2**：电信丢包 17.7%，IPv6 三网严重丢包。
- **东京 IIJ**：联通丢包接近 50%，移动下行能到 300Mbps，只适合移动用户。
- **东京 BGP**：联通软银晚高峰断流加丢包，Netflix、Amazon 送中，作者给的评价是“定位迷惑”。
- **韩国全线**：三网都只有 50Mbps 左右且不稳定，ping 丢包 7%，流媒体几乎全掉。

值得看的只有三款：香港 BGP DC3（电信 CTG GIA，9.8ms、0% 丢包，但联通上行不足 1Mbps）、洛杉矶 TRI 1G（全系最强）、香港 INTL 年付（移动 400–500Mbps，电信联通“完全爆炸”）。

此外还有三条适用全系的边界：带宽和流量普遍偏小、IP 质量一般（部分段送中、全系不解锁 Meta AI）、有被 DDoS 打崩的历史。要建站或者对稳定性有硬要求，这家的产品线不适合。

## YT.NET 这边必须先知道的三件事

YT.NET 公开的独立测试比 VMISS 少得多，能找到的一条详细记录来自 2026 年 11 月 1 日的一位 V2EX 用户，买的是香港 VPS，值得在下单前看完。

**第一，低 ping 不等于好用。** 他实测上海电信 ping 香港，100 个包 0 丢包，平均 42ms，看着很漂亮。但真正 SSH 进去操作时卡到几乎无法输入，用 `ss -ti` 看到大量 TCP 重传，拥塞窗口收缩到 2，交付速率只有 64–91kbps。换 BBR 和 CUBIC 都没改善。改测 1500 字节的大包，100 个丢了 11 个。

**第二，客服响应慢。** 他反馈线路异常后等了一个多小时没有回复。

**第三，退款要扣 10%。** 取消服务后申请退款，页面弹出提示“因支付平台收取手续费（10%），退款只会到账金额的 90%”。

这是单个用户的记录，不能直接推及 YT.NET 全系机型，样本只有一台。但它给了一条很实用的操作建议：**别一上来就年付**。先用月付开一台最便宜的，自己跑一遍 TCP 重传测试，确认交付速率正常再考虑长期。

👉 [先月付开一台 HK.N3.P 验证线路](https://cloud.yt.net/deploy/hk-vps?ref=24595)

## 涨价与两年总成本

VMISS 这一年在调价，方向不一致：

- 洛杉矶 TRI 1G 从 C$5/月 涨到 C$8/月，配置没变，涨幅 60%。
- 洛杉矶 9929 基础从 C$5/月 涨到 C$6/月。
- 韩国从 C$5/月 降到 C$4.5/月。

按当前标价、不含任何折扣码、1 加元≈5.3 元折算，四个主力场景的 24 个月支出：

| 场景 | YT.NET 两年 | VMISS 两年 | 差额 |
| --- | --- | --- | --- |
| 香港 1C1G | ¥504 | 约 ¥636 | YT.NET 省约 ¥132 |
| 香港 2C2G | ¥840 | 约 ¥1536 | YT.NET 省约 ¥696 |
| 美国 1C1G | ¥696 | 约 ¥1008 | YT.NET 省约 ¥312 |
| 日本 1C1G | ¥600 | 约 ¥1536 | YT.NET 省约 ¥936 |

加上涨价这条线，VMISS 洛杉矶 TRI 那款如果按 2025 年 12 月的 C$5 算，两年是 C$120；按现在的 C$8 算，两年是 C$192，多出 C$72，约合 ¥382。续费会不会再涨，两家的结算页都得自己确认一遍，本文不给承诺。

## 按需求对号入座

- **只要一台便宜的香港小机器做中转、跑轻量服务**：YT.NET HK.N3.P，¥21/月，200Mbps 端口，同档最宽。
- **要 2 核 2G 香港、在意端口和流量**：YT.NET HK.N3.L，¥35/月。VMISS 同价位给不到 2 核 2G 的香港月付款。
- **香港年付、纯移动落地、价格优先**：VMISS 香港 INTL 年付，C$30≈¥159/年，移动能跑 400–500Mbps。但这条线电信联通用户别碰。
- **美国要三网都能用**：VMISS 洛杉矶 TRI 1G，有第三方实测撑着，代价是从 C$5 涨到了 C$8。
- **日本要高端口大流量、预算敏感到 ¥25/月**：YT.NET JP.BGP.Nano。线路类型页面没标，收到机器先测。
- **要德国或欧洲节点**：只有 YT.NET DE.FRA，¥21/月起。
- **建站、要稳定、依赖流媒体解锁**：两家都不合适。VMISS 有 DDoS 打崩历史和全系不解锁 Meta AI，YT.NET 有 TCP 重传的个案记录和 10% 退款手续费。

下单前最后确认两件事：YT.NET 的退款页面会提示扣 10% 手续费，先月付、别年付；表格里的划线价、折扣和库存都在变，付款前以结算页显示为准，续费价直接问客服。

👉 [从 YT.NET 香港节点月付开始试](https://cloud.yt.net/deploy/hk-vps?ref=24595)
