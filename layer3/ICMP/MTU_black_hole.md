## 如何排查 MTU Black Hole？

### 1. 观察故障现象（Symptoms）

- 普通 Ping 正常。
- TCP 三次握手成功。
- SSH 可以连接，但传输文件时卡住。
- 网页可以建立连接，但加载不出来。
- VPN 建立成功，但大流量传输失败。

**典型特征：小包正常，大包失败。** [rfc-editor.org](https://www.rfc-editor.org/rfc/rfc2923.html?utm_source=chatgpt.com)

### 2. Ping 测试（设置 DF Bit）

**Windows**

```
ping 10.0.0.2 -f -l 1472
ping 10.0.0.2 -f -l 1400
ping 10.0.0.2 -f -l 1372
```

**Linux**

```
ping -M do -s 1472 10.0.0.2
ping -M do -s 1400 10.0.0.2
ping -M do -s 1372 10.0.0.2
```

IPv4 无选项时，IP 包大小 = Payload + 20 bytes IP Header + 8 bytes ICMP Header。[Linux manual page](https://man7.org/linux/man-pages/man8/ping.8.html?utm_source=chatgpt.com)

假设测试结果如下。

| Payload | IP Packet Size | Result    |
| ------- | -------------- | --------- |
| 1472    | 1500           | ❌ Timeout |
| 1400    | 1428           | ❌ Timeout |
| 1373    | 1401           | ❌ Timeout |
| 1372    | 1400           | ✅ Success |

推测 Path MTU 为 **1400 bytes**。

### 3. Wireshark 抓包确认

检查 TCP 重传。

```
tcp.analysis.retransmission
```

检查 ICMP Fragmentation Needed。

```
icmp.type == 3 && icmp.code == 4
```

检查 DF Bit。

```
ip.flags.df == 1
```

如果观察到以下现象，就高度怀疑 MTU Black Hole。

- TCP 三次握手成功。
- 相同 Sequence Number 的大包不断重传。
- ACK 没有推进。
- 发送端收不到 ICMP Fragmentation Needed。

### 4. 如何区分普通 MTU 问题和 Black Hole？

| 测试结果                      | 判断                    |
| ----------------------------- | ----------------------- |
| Packet needs to be fragmented | 收到 MTU 限制提示       |
| Request timed out             | 可能存在 MTU Black Hole |
| 降低 MTU 后业务恢复           | 强烈支持 MTU 问题判断   |
| 防火墙入口收到 ICMP，出口没有 | 确认 ICMP 在此处被丢弃  |

仅凭 Ping 超时无法确诊。

### 5. Solution

- Allow ICMP Type 3 Code 4.
- Allow ICMPv6 Type 2 (Packet Too Big).
- Configure TCP MSS Clamping.
- Adjust tunnel MTU.

------

### 

**How would you troubleshoot an MTU black hole?**

> I would first check whether small packets succeed while large packets fail. Then I would use ping with the DF bit set and gradually reduce the packet size to determine the path MTU. I would also capture traffic in Wireshark to look for repeated TCP retransmissions and missing ICMP Fragmentation Needed messages. Finally, I would verify firewall rules and test whether reducing the MTU or applying TCP MSS clamping resolves the issue.

主要看防火墙的三个地方：**Packet Capture、Traffic Logs、Security Policy**。

## 1. 假设网络拓扑

\#chatgpt-mermaid-_r_552_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_552_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_552_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_552_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-_r_552_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-_r_552_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_552_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_552_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_552_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_552_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_552_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_552_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_552_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_552_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_552_ p{margin:0;}#chatgpt-mermaid-_r_552_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_552_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_552_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_552_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_552_ .label text,#chatgpt-mermaid-_r_552_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_552_ .node rect,#chatgpt-mermaid-_r_552_ .node circle,#chatgpt-mermaid-_r_552_ .node ellipse,#chatgpt-mermaid-_r_552_ .node polygon,#chatgpt-mermaid-_r_552_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-_r_552_ .rough-node .label text,#chatgpt-mermaid-_r_552_ .node .label text,#chatgpt-mermaid-_r_552_ .image-shape .label,#chatgpt-mermaid-_r_552_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_552_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_552_ .rough-node .label,#chatgpt-mermaid-_r_552_ .node .label,#chatgpt-mermaid-_r_552_ .image-shape .label,#chatgpt-mermaid-_r_552_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_552_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_552_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_552_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-_r_552_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-_r_552_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-_r_552_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_552_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-_r_552_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_552_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-_r_552_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_552_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_552_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-_r_552_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_552_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-_r_552_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_552_ .icon-shape,#chatgpt-mermaid-_r_552_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-_r_552_ .icon-shape p,#chatgpt-mermaid-_r_552_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-_r_552_ .icon-shape .label rect,#chatgpt-mermaid-_r_552_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-_r_552_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_552_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_552_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-_r_552_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_552_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_552_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_552_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_552_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_552_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_552_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_552_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_552_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-_r_552_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_552_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_552_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_552_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_552_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_552_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_552_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_552_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-_r_552_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-_r_552_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_552_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_552_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-_r_552_ .node rect,#chatgpt-mermaid-_r_552_ .node circle,#chatgpt-mermaid-_r_552_ .node ellipse,#chatgpt-mermaid-_r_552_ .node polygon,#chatgpt-mermaid-_r_552_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_552_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_552_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_552_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_552_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-_r_552_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}ClientMTU 1500FirewallRouterServerMTU 1400ICMP Type 3 Code 4❌ Blocked

Router 收到 1500 bytes 的 DF 数据包，下一跳 MTU 只有 1400，于是返回 ICMP，但被防火墙拦截。

## 2. 防火墙两侧抓包

以 **FortiGate** 为例。

```
diagnose sniffer packet any 'icmp' 4 0 l
```

`any` 表示所有接口，`4` 表示显示接口名称和方向。[Fortinet Document Library](https://docs.fortinet.com/document/fortigate/7.4.6/administration-guide/819185/verifying-the-traffic?utm_source=chatgpt.com)

如果是 Linux Firewall：

```
tcpdump -ni eth0 'icmp[0] == 3 and icmp[1] == 4' // 禁止地址名称解析，直接显示 IP，指定抓包接口
tcpdump -ni eth1 'icmp[0] == 3 and icmp[1] == 4' //	ICMP Type = 3，Destination Unreachable， CMP Code = 4，Fragmentation Needed

if: 12:30:01.123456 IP 192.168.1.1 > 10.0.0.10:
ICMP 10.0.0.20 unreachable - need to frag (mtu 1400), length 36

12:30:01.123478 IP 192.168.1.1 > 10.0.0.10:
ICMP 10.0.0.20 unreachable - need to frag (mtu 1400), length 36
ok

if:12:30:01.123456 IP 192.168.1.1 > 10.0.0.10:
ICMP 10.0.0.20 unreachable - need to frag (mtu 1400), length 36

0 packets captured
nok
```

然后在 Client 上执行：

```
ping 10.0.0.2 -f -l 1472
```

观察返回的 ICMP 报文。

| Firewall WAN In | Firewall LAN Out | 判断                               |
| --------------- | ---------------- | ---------------------------------- |
| ✅               | ✅                | 防火墙正常转发                     |
| ✅               | ❌                | 重点排查防火墙                     |
| ❌               | ❌                | 排查上游设备、回程路径或抓包可见性 |

## 3. 查看 Firewall Logs

FortiGate GUI：

**Log & Report → Forward Traffic**

重点搜索以下字段（示例）。

| Field          | Value                 |
| -------------- | --------------------- |
| Source IP      | Router IP             |
| Destination IP | Client IP（注意 NAT） |
| Protocol       | ICMP                  |
| Type           | 3                     |
| Code           | 4                     |
| Action         | Deny / Drop           |
| Policy ID      | 具体命中的规则        |

如果没有日志，还要检查是否开启了拒绝流量日志。

## 4. 检查 Firewall Policy

重点检查：

- 是否存在 `Deny All ICMP`。
- 是否只允许 Echo Request / Echo Reply。
- 是否允许 ICMP Fragmentation Needed。
- Stateful Firewall 是否正确识别关联的 ICMP Error。
- NAT 是否正确处理 ICMP 内嵌的原始 IP 报头。

**注意：Ping 能通不代表 PMTUD 能正常工作。**

| ICMP Type | Function             |
| --------- | -------------------- |
| 8         | Echo Request         |
| 0         | Echo Reply           |
| 3 Code 4  | Fragmentation Needed |
| 11        | Time Exceeded        |

完全可能允许 Type 8 和 Type 0，却阻止 Type 3 Code 4。

## 

**How would you verify whether a firewall is causing an MTU black hole?**

> I would capture traffic on both the ingress and egress interfaces of the firewall. If ICMP Fragmentation Needed messages arrive on the external interface but never leave the internal interface, I would check firewall policies, drop logs, NAT and session tracking to identify why they are being dropped.