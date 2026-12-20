# ByteVirt 购买教程：五步下单流程、支付宝怎么付款、套餐怎么选？（附全机房价格表与开机自检命令）

ByteVirt 的下单在 WHMCS 系统里完成，结算页可以直接选支付宝扫码，最便宜的入门款是美国洛杉矶 VPS-512-US，$6/半年，1 核 512MB 内存；日本和新加坡的 512MB 款都是 $16.88/年。从注册账号到拿到 root 密码一共五步，付款后通常几分钟内自动开通，少数订单需要人工审核会慢一些。

这篇购买教程按你实际点击的顺序来写：账号怎么注册、机房和套餐怎么挑、优惠码在哪一步填、支付宝付款有哪些风控点、开机后十分钟该做什么。所有价格以官网实时显示为准，库存变动时价格也会跟着变。

## 先给结论：大部分人买这两款就够

> - 练手、静态博客、跑个小脚本：美国 VPS-512-US，$6/半年，折合约 $1/月
> - 想要亚洲低延迟：东京标准款 VPS-512-JP，$16.88/年，联通用户优先
> - 移动宽带有国内优化需求：东京 Premium（IIJ 线路），VPS-512-Premium-JP $2.50/月、半年付 $16.88
> - 需要原生住宅 IP：香港 ISP 款，$5.5/月起
> - 纯 IPv6、轻量代理：NAT 系列，$7.70/年起

👉 [进 ByteVirt 商店按机房挑套餐](https://bytevirt.com/aff.php?aff=2324)

买之前可以先在官网的 Looking Glass 测试节点上 ping 一下目标机房。ByteVirt 几乎每个机房都配了 LG 入口，这是下单前唯一能自己验证延迟和路由的地方，别跳过。

## 全套餐价格表（按机房分组）

价格和库存都会浮动，下表是整理时的公开报价，付款前以结算页数字为准。所有套餐均为 KVM 虚拟化，含 3 个快照和 1 个备份位。

### 美国洛杉矶 / 盐湖城标准款（VPS-US-KVM）

| 套餐 | 配置 | 流量 / 带宽 | 价格 | 购买 |
| --- | --- | --- | --- | --- |
| VPS-512-US | 1 核 / 512MB / 5GB SSD | 1.5TB @500Mbps | $6/半年 | [查看 VPS-512-US 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-US | 1 核 / 1GB / 10GB SSD | 2.5TB @500Mbps | $6/季起 | [查看 VPS-1024-US 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-US | 2 核 / 2GB / 20GB SSD | 5TB @500Mbps | $8/月起 | [查看 VPS-2048-US 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-US | 2 核 / 4GB / 40GB SSD | 15TB @800Mbps | $100/年起 | [查看 VPS-4096-US 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-8192-US | 4 核 / 8GB / 80GB SSD | 15TB @800Mbps | $210/年起 | [查看 VPS-8192-US 当前价格](https://bytevirt.com/aff.php?aff=2324) |

### 日本东京标准款（VPS-JP-KVM）

| 套餐 | 配置 | 流量 / 带宽 | 价格 | 购买 |
| --- | --- | --- | --- | --- |
| VPS-512-JP | 1 核 / 512MB / 8GB NVMe | 500GB @500Mbps | $16.88/年 | [查看 VPS-512-JP 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-JP | 1 核 / 1GB / 10GB NVMe | 750GB @500Mbps | $22/年 | [查看 VPS-1024-JP 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-JP | 2 核 / 2GB / 15GB NVMe | 1TB @500Mbps | $8/季起 | [查看 VPS-2048-JP 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2560-JP | 2 核 / 2.5GB / 20GB NVMe | 1.5TB @500Mbps | $3.5/月起 | [查看 VPS-2560-JP 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-JP | 2 核 / 4GB / 40GB NVMe | 2TB @500Mbps | $6/月起 | [查看 VPS-4096-JP 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-8192-JP | 4 核 / 8GB / 60GB NVMe | 2.5TB @800Mbps | $12/月起 | [查看 VPS-8192-JP 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-16384-JP | 8 核 / 16GB / 120GB NVMe | 5TB @1Gbps | 月付，页面查价 | [查看 VPS-16384-JP 当前价格](https://bytevirt.com/aff.php?aff=2324) |

东京标准款分 DC1 和 DC3 两个上游，DC3 走 DMIT 的 NTT 线路，对联通 9929 家宽用户特别友好，上海过去延迟能到 38ms 左右。同一个套餐名落到哪个 DC，结算页和开通邮件里会写明。

### 日本东京 Premium 优化款（IIJ 线路）

| 套餐 | 配置 | 流量 / 带宽 | 价格 | 购买 |
| --- | --- | --- | --- | --- |
| VPS-512-Premium-JP | 1 核 / 512MB / 15GB NVMe | 500GB @500Mbps | $2.50/月，半年付 $16.88 | [查看 512M Premium 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-Premium-JP | 1 核 / 1GB / 30GB NVMe | 1TB @800Mbps | $15/季起 | [查看 1GB Premium 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-Premium-JP | 2 核 / 2GB / 50GB NVMe | 1.5TB @1Gbps | $25/季起 | [查看 2GB Premium 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-Premium-JP | 2 核 / 4GB / 50GB NVMe | 2TB @1Gbps | $31/季起 | [查看 4GB Premium 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-8192-Premium-JP | 4 核 / 8GB / 50GB NVMe | 5TB @1Gbps | $25/月起 | [查看 8GB Premium 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-16384-Premium-JP | 8 核 / 16GB / 100GB NVMe | 10TB @1Gbps | $50/月起 | [查看 16GB Premium 当前价格](https://bytevirt.com/aff.php?aff=2324) |

IIJ 线路在第三方测评里被提到移动单线程下载能跑到 667Mbps，评价是"CN2 GIA 之下的优选"。如果你只要一台国内能用的日本机器，又不想付 CN2 GIA 的价，这一档是甜区。

### 新加坡标准款（VPS-SG-KVM）

| 套餐 | 配置 | 流量 / 带宽 | 价格 | 购买 |
| --- | --- | --- | --- | --- |
| VPS-512-SG | 1 核 / 512MB / 8GB NVMe | 500GB @500Mbps | $16.88/年 | [查看 VPS-512-SG 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-SG | 1 核 / 1GB / 10GB NVMe | 750GB @500Mbps | $22/年 | [查看 VPS-1024-SG 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-SG | 2 核 / 2GB / 20GB SSD | 1TB @500Mbps | $8/季起 | [查看 VPS-2048-SG 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2560-SG | 2 核 / 2.5GB / 20GB NVMe | 1.5TB @500Mbps | $3.5/月起 | [查看 VPS-2560-SG 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-SG | 2 核 / 4GB / 40GB NVMe | 2TB @500Mbps | $5/月起 | [查看 VPS-4096-SG 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2C4G80G-SG | 2 核 / 4GB / 80GB | 2TB/月 | $9/月 | [查看 2C4G80G 新加坡当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-8192-SG | 4 核 / 8GB / 60GB NVMe | 2.5TB @800Mbps | $12/月起 | [查看 VPS-8192-SG 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-16384-SG | 8 核 / 16GB / 120GB NVMe | 5TB @1Gbps | $30/月起 | [查看 VPS-16384-SG 当前价格](https://bytevirt.com/aff.php?aff=2324) |

新加坡标准款不是原生 IP，但 V4/V6 解锁表现不错，定位落在新加坡，移动线路直连体验较好。

### 洛杉矶优化线路：Premium / Elite / Signature / CN2 GIA

| 套餐 | 配置 | 流量 / 带宽 | 价格 | 购买 |
| --- | --- | --- | --- | --- |
| VPS-1024-KVM-Premium-LA | 1 核 / 1GB / 20GB | 2TB/月 @500Mbps | $4/月 | [查看 LA Premium 1G 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-Premium-LA | 2 核 / 2GB / 20GB | 4TB/月 @800Mbps | $8/月 | [查看 LA Premium 2G 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-Elite-LA | 1 核 / 1GB / 20GB | 1TB/月 | $8/月 | [查看 LA Elite 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-Signature-LA | 2 核 / 2GB / 20GB | 2TB/月 @800Mbps | $8/月 | [查看 LA Signature 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-512-KVM-CN2 GIA-LA | 1 核 / 512MB / 15GB | 500GB @100Mbps | $5.5/月（年付 $66） | [查看 512M CN2 GIA 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-KVM-CN2 GIA-LA | 1 核 / 1GB / 20GB | 1TB @300Mbps | $12/月，季付 $30 | [查看 1G CN2 GIA 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-KVM-CN2 GIA-LA | 2 核 / 2GB / 40GB | 2TB @500Mbps | $24/月，季付 $60 | [查看 2G CN2 GIA 当前价格](https://bytevirt.com/aff.php?aff=2324) |

Elite 走 9929 + CMI2 双优化，CN2 GIA 走三网 CN2 GIA 回程，两者定位不同：前者三网兼顾，后者电信体验最好。CN2 GIA 系列的具体在售档位和库存变动较快，下单页实际显示为准。

### 香港 Lite 与香港 ISP 家宽

| 套餐 | 配置 | 流量 / 带宽 | 价格 | 购买 |
| --- | --- | --- | --- | --- |
| VPS-512-Lite-HK | 1 核 / 512MB / 5GB | 1.5TB @500Mbps | $12/年 | [查看 512M 香港 Lite 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-Lite-HK | 1 核 / 1GB / 10GB | 2.5TB @500Mbps | $6/季起 | [查看 1G 香港 Lite 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-Lite-HK | 2 核 / 2GB / 20GB | 5TB @500Mbps | $2.5/月起 | [查看 2G 香港 Lite 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-Lite-HK | 2 核 / 4GB / 40GB | 15TB @800Mbps | $10/月起 | [查看 4G 香港 Lite 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4C8G-Lite-HK | 4 核 / 8GB / 60GB | 20TB @1Gbps | $20/月起 | [查看 4C8G 香港 Lite 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-512-ISP-HK | 1 核 / 512MB / 15GB | 500GB @500Mbps | $5.5/月 | [查看 512M 香港 ISP 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-ISP-HK | 1 核 / 1GB / 20GB | 1TB @500Mbps | $8/月 | [查看 1G 香港 ISP 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-ISP-HK | 2 核 / 2GB / 40GB | 2TB @500Mbps | $15/月 | [查看 2G 香港 ISP 当前价格](https://bytevirt.com/aff.php?aff=2324) |

香港 ISP 系列常有循环 8 折活动，折后 512M 约 $4.4/月、1G 约 $6.4/月、2G 约 $12/月。循环折扣的意思是续费同样按折后价走，不是只便宜首单，这一点对长期持有很关键。

### 台湾 Lite、土耳其、NAT

| 套餐 | 配置 | 流量 / 带宽 | 价格 | 购买 |
| --- | --- | --- | --- | --- |
| VPS-512-Lite-TW | 1 核 EPYC / 512MB / 10GB NVMe | 1TB @500Mbps | $11/半年 | [查看 512M 台湾 Lite 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-Lite-TW | 1 核 EPYC / 1GB / 10GB NVMe | 2TB @800Mbps | $9/季起 | [查看 1G 台湾 Lite 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-Lite-TW | 2 核 EPYC / 2GB / 20GB NVMe | 20TB @1Gbps | $25/月起 | [查看 2G 台湾 Lite 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-512-TR | 1 核 / 512MB / 6GB SSD | 750GB @500Mbps | $14/年 | [查看土耳其 512M 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-1024-TR | 1 核 / 1GB / 12GB SSD | 1.5TB @500Mbps | $20/年起 | [查看土耳其 1G 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-2048-TR | 2 核 / 2GB / 24GB SSD | 3TB @600Mbps | 页面查价 | [查看土耳其 2G 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| VPS-4096-TR | 4 核 / 4GB / 50GB SSD | 20TB @600Mbps | 页面查价 | [查看土耳其 4G 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| NAT-512-LXC | 1 核 / 512MB | 550GB @500Mbps，20 个 NAT 端口 | $7.70/年 | [查看 NAT-LXC 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| NAT-512-KVM | 1 核 / 512MB | 550GB @500Mbps，20 个 NAT 端口 | $8.80/年 | [查看 NAT-KVM 当前价格](https://bytevirt.com/aff.php?aff=2324) |
| NAT-WARP-KVM | 1 核 / 512MB | 550GB @500Mbps，20 个 NAT 端口 | $8.80/年 | [查看 NAT-WARP 当前价格](https://bytevirt.com/aff.php?aff=2324) |

德国法兰克福只有 NAT 款，最低 $4/年，适合有特定地区 IP 需求的人，国内访问延迟较高，普通用途基本用不上。

## 五步买完：从注册到付款

**第一步：注册账号。** 站内右上角进注册入口，填常用邮箱、设密码，完成邮箱验证。收不到验证邮件先翻垃圾箱。姓名和地址填真实的，地址要和你付款用的卡或支付宝地区对得上，这是 WHMCS 的风控逻辑，对不上会被判成欺诈订单。后台支持多语言，默认英文，可以在页面切换成中文。

**第二步：选套餐和机房。** 按机房分类浏览，看到目标套餐点 Order Now。这一步最容易犯的错是只看价格不看线路：同样是"东京"，标准款和 Premium 走的是完全不同的上游。

**第三步：选计费周期。** 月付、季付、半年付、年付价格依次递减，年付通常最划算。第一次买建议先用短周期试，确认延迟和稳定性符合预期再转年付。

**第四步：结算页填优惠码。** 在 Promotional Code 输入框填入活动码，点 Validate Code 验证，折扣生效后金额才会变。优惠码按产品系列发放，用错系列会提示无效，特价套餐通常不参与。ByteVirt 的码大多是循环折扣，续费同享，具体字符以官网活动页和结算页验证结果为准。

**第五步：选支付宝扫码付款。** 支付方式里选 Alipay，扫码完成。付款成功后不要重复提交订单，也不要关掉支付页面，等结果返回再操作。

## 付款环节最容易出问题的三个地方

1. **开着代理或 VPN 下单。** 这是砍单最常见的原因，付款前先把代理关掉。
2. **重复提交订单。** 支付页面卡住就刷新重下，很容易生成两笔待付订单，多扣一笔还得找客服退。
3. **地址与支付方式地区不一致。** 注册地址、账单地址、支付宝或信用卡归属地尽量统一。

付款完成后，常规套餐通常几分钟内自动开通，遇到人工审核会稍慢。没收到邮件先查垃圾箱，再凭订单号联系客服。

## 开通后十分钟：确认、改密、测路由

开通邮件里会有 IP、登录用户名、初始密码和面板入口。管理面板是 VirtFusion 或 SolusVM，负责开关机、重装系统、看流量；下单和账单在 WHMCS 里，两者不是一回事，别在账单后台找重装按钮。

第一件事是登录面板确认机器状态正常，然后改掉初始密码，能配密钥就配密钥。第二件事是验证回程路由，装个 nexttrace 跑一遍：

bash
curl -sL https://nxtrace.org/nt | bash && nexttrace --fast-trace


看结果里的回程是不是和你买的产品线对得上，普通款走 AS4837、CN2 GIA 走 9929 / CN2、IIJ 走 NTT，对不上就开工单问。第三件事是从国内 ping 一下延迟，和你下单前在 Looking Glass 上看到的数据对比，差距太大也值得问一句。

## 按用途选套餐的决策规则

- **纯练手、静态博客、跑机器人**：美国 VPS-512-US，$6/半年，1 核 512MB 跑静态站和学习环境够用，别为用不上的配置加钱。
- **国内访问、联通宽带**：东京标准款 VPS-512-JP，$16.88/年，优先 DC3 的 NTT 线路。
- **移动宽带、要国内优化**：东京 Premium（IIJ），VPS-512-Premium-JP $2.50/月；预算再高一点直接上 1GB 档。
- **电信、对回国质量要求高**：洛杉矶 CN2 GIA，512M 档 $5.5/月起，比同配置普通款贵，但晚高峰表现差距明显。
- **需要原生住宅 IP 解锁流媒体**：香港或日本 ISP 家宽款，香港 512M $5.5/月。
- **跑中等负载、多个服务共存**：2 核 4GB 档，美国 VPS-4096-US $100/年起，新加坡 VPS-4096-SG $5/月起。
- **纯 IPv6、轻量代理、只想要个便宜入口**：NAT 系列，$7.70/年起。

## 四个容易被忽略的限制

**超流量政策因产品线不同。** 普通 KVM 超流量后端口限速到 1Mbps，不停机、不额外收费，慢但还能连；CN2 GIA 套餐超流量直接暂停服务，要充值流量包才恢复。买 CN2 GIA 之前先估算月流量，这是前排教程里最常被一笔带过、实际最容易踩的差异。

**NAT 系列不能当独立 IP 用。** IPv4 是共享的，只有 20 个 NAT 端口可用，开不了 80/443 建站，定位是 IPv6 服务和轻量代理。冲着"年付几美元"下单却想建站的人，最后一定后悔。

**Lite 款的 IP 归属和名字不一致。** 香港 Lite 的 V4 是美国原生 IP、V6 才是香港原生 IP；台湾 Lite 用的 AMD EPYC 性能不错，但不是台湾原生 IP。需要本地原生 IP，得选 ISP 或 Premium 系列。

**部分套餐不退款。** 普通套餐支持不满意退款，工单处理速度还行；带随机配置属性的特别款明确不退款，部分大流量套餐在产品页标注 No refund eligible。下单前把产品页的退款说明读一遍，别只看价格。另外价格随库存浮动，条款写明报价只对新订单有效，看到合适的价别拖太久。

👉 [按上面的规则选好套餐后在这里下单](https://bytevirt.com/aff.php?aff=2324)

## 常见问题

**月付还是年付？** 第一次买选月付或季付，用一个月验证线路和稳定性，确认没问题再转年付。已经验证过的套餐，年付加循环折扣码的长期成本最低。

**可以换机房吗？** 取决于套餐类型，下单前先看清说明。需要换的话联系客服确认是否支持、是否收费。

**付款失败怎么办？** 先确认余额充足、卡信息无误，关掉代理重试；多次失败换一种付款方式，或者开工单确认订单状态。别重复下单，容易变成多笔扣款。

**忘记密码怎么办？** 登录页用找回密码功能，重置链接会发到注册邮箱。邮箱是找回账号的唯一凭据，别用临时邮箱注册。

**能装 Windows 吗？** KVM 支持自定义 ISO，可以挂载 Windows 镜像自己装，但 512MB 和 1GB 内存的档位跑 Windows 会很卡，至少 2GB 起步。

**优惠码续费还有效吗？** ByteVirt 的官方活动码大多是循环折扣，续费按同一折扣走。具体以你下单时结算页的验证结果和账单显示为准，活动结束后新下单可能失效。

## 最后怎么定

只需要一台便宜机器练手或放静态站，选美国 VPS-512-US，$6/半年，别多想。需要国内访问质量、又是联通宽带，东京标准款 $16.88/年或东京 Premium $2.50/月，按预算挑。需要原生 IP，香港 ISP 款 $5.5/月起。纯 IPv6 需求，NAT 系列 $7.70/年。

下单前最后确认两件事：机房线路是否对应你的运营商，以及这个套餐的续费价和退款条款。这两项确认完，剩下的就是扫码付款和开机自检了。

👉 [去 ByteVirt 核对当前价格和库存](https://bytevirt.com/aff.php?aff=2324)
