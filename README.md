<a name="loon-tutorial"></a>

# Loon 使用教程：iPhone、iPad 导入节点订阅与规则分流

[查看 Eoht 原文](https://eoht.net/serve/antiwall/loon)

**Loon** 可以按域名、IP 等条件将请求交给指定的节点或策略组。已有分流规则时，可以只添加机场的节点订阅。第一次配置时，也可以直接使用服务商提供的 Loon 完整配置。

<a name="loon-get-subscription-url"></a>

## 获取订阅地址

登录机场用户中心，打开 **Loon** 对应的订阅入口。服务商给的是节点列表时，[添加节点订阅](#loon-add-node-subscription)；给的是带节点、策略组与规则的配置文件时，[导入完整配置](#loon-import-profile)。

✈️ **VPN机场套餐与价格比较** · [比较机场套餐](https://eoht.net/serve/airport/summary#vpn-airport-plan-comparison)

按价格、流量和套餐类型初筛，再进入详情核对线路、解锁与优惠。

<a name="loon-download"></a>

## Loon 客户端下载

<img src="https://i.eoht.net/logo/loon.webp" alt="" width="28"> **Loon** · [前往 App Store](https://apps.apple.com/us/app/loon/id1373567447)

iPhone、iPad 和 Apple TV 版，由 Loon Lab Limited 发布。

<img src="https://i.eoht.net/logo/loon.webp" alt="" width="28"> **Loon for Mac** · [查看 Mac 发行版](https://github.com/Loon0x00/Loon4Mac/releases)

Mac 独立测试版，激活需要测试码。

| 核对项   | 说明                                                                     |
| -------- | ------------------------------------------------------------------------ |
| 平台     | 下文以 iPhone 和 iPad 为例，App Store 也提供 Apple TV 版                 |
| 版本范围 | Mac 独立客户端目前处于邀请测试阶段，下载与激活按开发者说明操作           |
| 导入格式 | 节点订阅加入当前配置，完整配置可一并载入策略组和规则                     |
| 权限     | iPhone、iPad 首次连接需允许添加 VPN 配置，Mac 首次启动需允许系统网络扩展 |

使用 Mac 版时，先按开发者说明从 iOS 版申请测试码，再安装 Mac 版。[Loon 中文手册](https://nsloon.app/docs/intro/) · [Mac 测试说明](https://github.com/Loon0x00/Loon4Mac)

<a name="loon-app-store-purchase"></a>

### 外区 App Store 下载与购买

Loon 的 iPhone 和 iPad 版在中国大陆 App Store 暂未上架。用自己的美区等已上架地区的 Apple 账号登录 App Store，打开上方 Loon 页面，确认价格后购买并下载。

可在账号星球查看[外区 Apple 账号类型与价格](https://eoht.net/serve/sharing/acc#accountboy-apple-id-pricing)和[苹果礼品卡地区与面额](https://eoht.net/serve/sharing/acc#accountboy-itunes-gift-cards)。使用礼品卡时，选与账号商店同一国家或地区的卡，再兑换为账户余额。[Apple 礼品卡兑换说明](https://support.apple.com/zh-cn/108285)

<a name="loon-subscription-setup"></a>

## Loon 添加订阅教程

<a name="loon-add-node-subscription"></a>

### 添加节点订阅

1. 如果机场提供「导入 Loon」按钮，点击后在 Loon 内确认添加节点订阅。
2. 如果拿到的是普通订阅 URL，在 Loon 的订阅节点列表中新增订阅，填写名称和地址后保存。手动维护配置文件时，订阅应放在 `[Remote Proxy]` 段。
3. 更新这项订阅，打开节点列表，确认已出现服务商提供的节点。原有规则继续由当前配置管理。[官方订阅节点说明](https://nsloon.app/docs/Node/subscription/)

<a name="loon-import-profile"></a>

### 导入完整配置

先保存当前配置。在配置管理中添加服务商提供的 Loon 远程配置 URL，下载后将它设为当前配置。打开配置中的代理策略组，确认组内已有可选节点。

服务商的一键导入链接也区分资源类型。链接中的 `nodelist` 表示节点订阅，`sub` 表示完整远程配置。[Loon 导入链接说明](https://nsloon.app/docs/Scheme/)

<a name="loon-connection-check"></a>

## 启动代理与切换节点

1. 将运行模式设为 **分流**，打开规则使用的手动选择策略组，点选要使用的节点。
2. 返回仪表盘（Dashboard），打开右上角的连接开关。首次使用时按系统提示允许添加 VPN 配置。
3. 打开一个按当前规则应走代理的网站，返回 Loon 的请求记录（Requests），找到刚访问的域名，核对命中的规则、策略和最终节点。需要更换出口时，可在同一个手动策略组选择其他节点，再重新访问。[Loon 策略匹配说明](https://nsloon.app/docs/Policy/)

<img alt="Loon 仪表盘的连接开关和 Requests 请求记录入口" src="https://i.eoht.net/cdn-cgi/image/width=720,fit=scale-down,format=auto,onerror=redirect/docs/loon_ios_dashboard.webp" width="360">

<a name="loon-troubleshooting"></a>

## 订阅和分流排查

- **订阅更新后没有节点**。核对复制的地址是否完整、订阅是否有效，以及服务商返回的是 Loon 可读取的节点格式。
- **订阅已有节点，策略组却为空**。检查策略组引用的订阅名称。如果使用了节点筛选，核对筛选条件是否匹配本次导入的节点。
- **网站仍然直连或超时**。请求记录显示 `DIRECT` 时，检查该域名命中的规则。若记录已显示预期的代理节点，可换同组另一节点访问同一个网站，对比连接结果。
