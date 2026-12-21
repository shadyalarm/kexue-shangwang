# 2026科学上网是什么？VPN、代理客户端和机场订阅怎么选

装好 Clash，打开后却找不到可用线路，这时候缺的通常是服务配置。科学上网相关的工具常被放在同一张下载清单里，但它们解决的问题各不相同。把软件、服务和线路分开看，就容易判断自己还需要什么。

## 从一次网页访问理解三个概念

假设你希望浏览器走指定线路，同时让本地音乐软件维持直连。在支持分流的配置里，客户端先判断这次请求适用哪条规则，再决定直连还是交给某个节点。

- **客户端**负责读取配置、应用规则和建立连接。安装软件本身不一定附带线路。
- **节点**是可供选择的连接入口。同一地区可能有多条线路，名称相似，实际负载却不同。
- **订阅**把一组节点和相关配置交给客户端。服务商更新了线路，用户通常可以通过更新订阅获取变更。

想了解链接和配置文件之间的关系，可以看 [clash订阅链接](https://www.clashdoor.com/clash-subscription/)的说明。订阅地址可能带有个人凭据，分享截图时请遮住完整地址和二维码。

## 三种方案分别适合什么设备？

| 方案 | 适用场景 | 初次设置 | 后续维护 |
| --- | --- | --- | --- |
| 独立 VPN 应用 | 手机和电脑都想登录后直接连接 | 安装官方应用，登录并选择位置 | 查看系统支持和同时连接数 |
| 代理客户端搭配订阅 | 想给不同网站选不同线路 | 核对格式，导入订阅，选择规则 | 更新配置，检查失效节点 |
| 路由器统一管理 | 家里有电视等不方便装软件的设备 | 核对硬件、固件和网络拓扑 | 保留原配置，准备恢复网络的办法 |

只有一部 iPhone 时，可以先对照[苹果vpn](https://www.shadowrocket.blog/iphone-vpn/)的使用场景。家里有六七台设备，也可以先在一台电脑上验证线路，再决定是否值得改动路由器。

## 用十个套餐读懂服务说明

以下用公开的代理订阅套餐举例，具体价格和使用限制可能调整。先找和自己设备匹配的那一组，再比较流量。

### 已装好软件，先看能否导入

| 服务商 | 套餐样例 | 需要确认什么 |
| --- | --- | --- |
| [全球云](https://aff.kitdude.com/quanqiu?utm_source=github.com%2Fshadyalarm%2Fkexue-shangwang&utm_content=article_inline) | ¥20/月，120GB | 使用 Shadowsocks，先确认现有客户端支持对应配置 |
| [疾风云 JFCLOUD](https://aff.kitdude.com/jifeng?utm_source=github.com%2Fshadyalarm%2Fkexue-shangwang&utm_content=article_inline) | ¥24.99/月，100GB | 支持 Clash、SSR、V2Ray，入门档限 3 台设备 |
| [BoostNet](https://aff.kitdude.com/boostnet?utm_source=github.com%2Fshadyalarm%2Fkexue-shangwang&utm_content=article_inline) | ¥49/月，200GB | 5 台设备，提供 Windows、macOS、Android 客户端，禁止账号分享 |

同一个服务可能给出几种订阅格式。使用 iPhone 时，可参考[小火箭节点](https://www.shadowrocket.blog/xiaohuojian-jiedian/)的导入说明，按自己的客户端选择对应入口。

### 手头设备多，先数同时连接的台数

| 服务商 | 套餐样例 | 使用边界 |
| --- | --- | --- |
| [尔湾云](https://aff.kitdude.com/erwan?utm_source=github.com%2Fshadyalarm%2Fkexue-shangwang&utm_content=article_inline) | ¥39.99/月，200GB | 3 台，标称 140Mbps，适合电脑、手机和平板 |
| [可可云](https://aff.kitdude.com/keke?utm_source=github.com%2Fshadyalarm%2Fkexue-shangwang&utm_content=article_inline) | ¥40/月，300GB | 4 台，IEPL 档，资料注明不支持退款 |
| [扬帆云](https://aff.kitdude.com/yangfan?utm_source=github.com%2Fshadyalarm%2Fkexue-shangwang&utm_content=article_inline) | ¥49.99/月，700GB | 6 台，全 IEPL 档，用量较大时再考虑 |
| [DOVE](https://aff.kitdude.com/dove?utm_source=github.com%2Fshadyalarm%2Fkexue-shangwang&utm_content=article_inline) | ¥39.99/月，300GB | 2 台，1Gbps 共享带宽，多设备用户要留意上限 |

路由器后面接了多台设备时，具体如何计数取决于服务条款。不要直接把整个家庭算成一台。

### 用量变化大，比较额度什么时候清零

- **[边缘节点 Edge](https://aff.kitdude.com/bianyuan?utm_source=github.com%2Fshadyalarm%2Fkexue-shangwang&utm_content=article_inline)** 的 ¥15/月档含 50GB，按 1 倍率计费，适合先观察一个月的日常消耗。
- **[光年梯](https://aff.kitdude.com/guangnian?utm_source=github.com%2Fshadyalarm%2Fkexue-shangwang&utm_content=article_inline)** 的 ¥18/月档含 110GB，不限客户端，适合在多台个人设备间轮换使用。
- **[寰宇云](https://aff.kitdude.com/huanyu?utm_source=github.com%2Fshadyalarm%2Fkexue-shangwang&utm_content=article_inline)** 的 ¥158/次方案提供 1TB 总量，不按月重置，适合间歇使用。长期余额仍有服务中断的风险。

## 怎样确认配置真的生效？

先在关闭代理时访问一个常用网页，记下能否打开。开启后，用同一个浏览器重复访问，同时查看客户端的连接记录。再打开一个预期直连的应用，检查两者是否各走预定路线。

如果网页正常、应用却超时，先查应用是否使用系统代理。只有一条线路异常时，再参考 [clash节点](https://www.clashdoor.com/clash-jiedian/)的选择方法换线复测。地区、宽带、时段和负载都可能改变结果，先短期试用，保留一份可恢复的配置。
