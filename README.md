# Crypto Multi-Timeframe Charts｜加密货币多周期趋势分析图表

[![Open Charts](https://img.shields.io/badge/Open-Charts-0ea5e9)](https://bestnumber.github.io/crypto-multi-timeframe-charts/)
[![GitHub Stars](https://img.shields.io/github/stars/BestNumber/crypto-multi-timeframe-charts?style=social)](https://github.com/BestNumber/crypto-multi-timeframe-charts/stargazers)

**[🚀 在线打开图表](https://bestnumber.github.io/crypto-multi-timeframe-charts/)** · **[📥 获取单文件 HTML](./index.html)** · **[English](#english)**

一个免安装、打开即用的单文件加密货币图表工具。输入币种后，只需滚动页面即可浏览不同技术指标和多个周期的趋势；**每个主要图表都支持独立的 X/Y 方向平移与缩放**，不必反复切换页面或重开软件。

> **无需安装，但需要联网。** 页面通过公共 CDN 加载 Chart.js 等依赖，并通过 Binance Futures 公共接口获取行情。它不是完全离线版，也不是交易所官方产品。

![加密货币多周期趋势分析图表总览](docs/images/overview.png)

## 为什么值得试

- **打开即用**：不需要 Node.js、Python、构建工具、数据库或安装程序；一个 HTML 文件就是完整页面。
- **滚动完成多图联动查看**：K 线、均线、RSI、布林带、枢轴点、斐波那契、成交量分布等集中在一个长页面中，滚动鼠标即可比较不同周期与指标。
- **核心亮点：独立 XY 平移和缩放**：在每个主要图表的绘图区拖动可调整时间（X）与价格/指标值（Y）的观察范围，滚轮可缩放；查看局部形态时不会被固定坐标轴限制。
- **每个图表独立控制**：周期、指标设置与缩放状态可按图表调整，并可通过“重置/重置缩放”恢复视图。
- **多周期分析**：适合同时观察短线结构与更高周期趋势，减少在多个窗口之间来回切换。
- **波动率排行**：按区间波动率浏览 USDT 永续合约，点击排行中的币种可填入并查询。
- **9 套界面主题**：可按光线和个人偏好切换；同时提供触屏拖动、双指缩放等交互（具体表现因浏览器和设备而异）。
- **单文件便于保存和分享**：无需部署后端；既可本地打开，也可直接使用 GitHub Pages 在线版。

## 立即使用

### 方式一：在线打开（最简单）

访问 **<https://bestnumber.github.io/crypto-multi-timeframe-charts/>**，等待行情加载后即可使用。

### 方式二：下载到本地

1. 打开仓库中的 **[index.html](./index.html)** 文件页。
2. 点击 GitHub 文件工具栏的 **Download raw file（下载原始文件）**。
3. 保存后，用最新版 Microsoft Edge、Google Chrome 或 Firefox 打开该 HTML 文件。
4. 保持网络连接，等待公共行情数据加载。

也可以下载保留版本号的原文件 `加密货币分析图表 _V0.1.html`。`index.html` 与该文件内容相同，主要用于在线访问；本地使用不需要启动 Web 服务器。

## 基本操作

| 想做什么 | 操作方法 |
| --- | --- |
| 查询币种 | 在左上角“币种代码”中输入 `BTC`、`ETH` 等代码并查询；页面主要使用对应的 USDT 永续合约行情。 |
| 浏览多个指标 | 直接滚动页面，不需要逐张打开图片或切换软件窗口。 |
| 查看不同周期 | 使用各图表附近的周期下拉框；不同模块提供的周期可能不同。 |
| 平移图表 | 在图表绘图区按住鼠标左键拖动，调整 X/Y 观察范围；触屏设备可尝试单指拖动。 |
| 缩放图表 | 将鼠标放在绘图区并使用滚轮；触屏设备可尝试双指缩放。 |
| 恢复视图 | 点击对应图表的“重置”或“重置缩放”。 |
| 调整指标 | 打开各模块的设置按钮，按需切换指标、参数或显示项。 |
| 更换主题 | 在页眉选择主题按钮。 |

> 如果页面无法滚动，请先把指针移到图表外的空白区域；图表区域内的滚轮和拖动会优先用于该图表的缩放和平移。

## 图表预览

### K 线与多周期结构

![K线图与技术指标](docs/images/candlestick-chart.png)

### 顾比复合均线（Guppy MMA）

![顾比复合均线多周期趋势](docs/images/guppy-mma.png)

### 动态成交量分布（Volume Profile）

![动态成交量分布](docs/images/dynamic-volume-profile.png)

### 可视化 RSI

![可视化 RSI 指标](docs/images/visual-rsi.png)

### 枢轴点（Pivot Points）

![枢轴点支撑阻力分析](docs/images/pivot-points.png)

### 日内 4H 斐波那契

![日内4H斐波那契分析](docs/images/intraday-4h-fibonacci.png)

### 布林带（Bollinger Bands）

![布林带指标](docs/images/bollinger-bands.png)

### 每日百分比

![每日百分比变化](docs/images/daily-percentage.png)

### 波动率查询与排行

![加密货币波动率查询排行](docs/images/volatility-screener.png)

## 数据、依赖与限制

- **行情来源**：主要来自 Binance Futures 公共接口，包括 K 线、24 小时行情、资金费率及相关公共数据；无需在页面填写 API Key。
- **前端依赖**：Chart.js 4.4.1、Luxon、chartjs-adapter-luxon、chartjs-plugin-zoom、chartjs-chart-financial，经 jsDelivr CDN 加载。
- **网络要求**：首次打开和刷新行情均需要联网。公共 API/CDN 的可用性、跨域访问及地区网络限制可能导致部分图表空白或加载缓慢，这不属于本地安装问题。
- **用途**：这是行情可视化与技术分析工具，不提供下单或资产管理功能。指标计算和公共接口数据可能存在延迟或误差，请在重要决策前核对原始数据。
- **页眉 Star 数**：通过 GitHub 公共 API 获取并缓存约 30 分钟；接口不可用时会显示已有缓存或初始值，不影响图表主体。

## 打赏与联系 / Donations & Contact

如果这个项目对你有帮助，欢迎自愿打赏支持；也可以通过 Telegram 交流使用问题或改进建议：

- **Telegram 联系方式**：[@BestNumber999](https://t.me/BestNumber999)
- **打赏网络**：Tron（TRC20）
- **打赏地址**：

```text
TCwXmKRjkPfefmaxqzhVeHTVP64JaB4r7L
```

![Tron TRC20 打赏二维码](docs/images/donation-tron-trc20.png)

> 打赏完全自愿。转账前请确认使用 **Tron（TRC20）** 网络并核对地址；加密资产转账通常不可逆，请勿通过其他网络向该地址转账。
>
> Optional donations via Tron (TRC20). Contact the author on Telegram: [@BestNumber999](https://t.me/BestNumber999).

## 推广关系披露 / Affiliate Disclosure

页面包含易币（EasyCoin）邀请链接。**如果访问者通过该链接注册并产生符合平台规则的交易，项目作者可能获得返佣。** 是否注册或交易完全由访问者自行决定；具体资格、费率和返佣规则以平台最新说明为准。推广链接不会改变图表工具的功能。

The page contains an EasyCoin referral link. The project author may earn a commission if visitors register through that link and generate qualifying trades. Registration and trading are entirely optional; refer to the platform's current terms for eligibility and commission rules.

## 风险提示

本项目仅供信息展示、学习和研究，**不构成投资建议、收益承诺或对任何交易平台的安全保证**。加密资产价格波动较大，请独立判断并自行承担风险。

## English

### Single-file crypto charts with independent XY pan & zoom

A browser-based cryptocurrency multi-timeframe dashboard with no installation or build step. Open `index.html` in a modern browser, enter a symbol such as `BTC` or `ETH`, then scroll through candlesticks, Guppy MMA, RSI, Bollinger Bands, pivot points, Fibonacci levels, volume profile and more.

**Key features**

- One self-contained HTML page; no backend or installer.
- Scroll-based comparison of multiple indicators and timeframes.
- Independent X/Y panning and wheel zoom on each major chart, with reset controls.
- Per-chart interval and indicator settings.
- Volatility ranking for Binance USDT perpetual markets.
- Nine visual themes and touch-oriented interactions.

**Use it:** [Launch the online charts](https://bestnumber.github.io/crypto-multi-timeframe-charts/) or download [`index.html`](./index.html) using GitHub's **Download raw file** button, then open it locally.

**Internet access is required** for CDN libraries and public Binance Futures market data. Availability may vary by network or region. This project is not affiliated with Binance and does not place trades.

For research and education only; not financial advice. See the affiliate disclosure above.

---

如果这个项目对你有帮助，欢迎点一个 **[GitHub Star](https://github.com/BestNumber/crypto-multi-timeframe-charts/stargazers)**，或把在线地址分享给需要多周期图表的人。
