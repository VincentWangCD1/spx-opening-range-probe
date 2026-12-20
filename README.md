# Opening Range Probe · ORP v7.40.0

**TradingView · Pine Script v6 · VincentWangCD**

[合一版源码](ORP.pine) · [下载主分支 ZIP](https://github.com/VincentWangCD1/spx-opening-range-probe/archive/refs/heads/main.zip) · [发布记录](https://github.com/VincentWangCD1/spx-opening-range-probe/releases) · [版本历史](CHANGELOG.md) · [验证说明](VALIDATION.md)

**每张图只需添加一次。** ORP 标出开盘区间、突破后的首次回踩、局部高低点试探与 MACD 背离。仪表盘把随行情更新的方向分和美东 10:30 固定的首小时方向分放在一起，便于回看盘中判断如何变化。

> **Quick start** · Add [ORP.pine](ORP.pine) once per chart. Auto mode selects SPX settings for SPX and SPY, with separate profiles for SOXX, QQQ and SOXL. Other tickers use SPX reference settings. Check the profile in the chart signature and recreate any alerts you want to migrate.

## 从 v7.39.0 升级

| 以前 | v7.40.0 |
| --- | --- |
| 通常同时添加 SPX、SOXX 两个脚本 | 一个实例即可随图表切换。根目录 [SOXX_ORP.pine](SOXX_ORP.pine) 保留旧下载地址，内容与 [ORP.pine](ORP.pine) 相同，**两份只装一份**。 |
| QQQ、SOXL 共用 SPX 参考门槛 | QQQ、SOXL 各自定标。原 SPX / SPY 与 SOXX 的默认门槛沿用。四组设置可独立修改。 |
| 高频开关分布在几个分组 | 输入首项是「仪表盘位置」，右上、右下、左上、左下依次排列。紧接着是早盘 TD / BD / Probe 和 O↑ / O↓。 |
| 双开导出可能出现两组同名指标列 | 单实例导出一组 ORP 列。保留 `ORRP720`、`event_id` 和 `J_*` 字段名。按列名读取，迁移前检查导入脚本是否写死了列号。 |

### 安装和核对

1. 打开一分钟标准蜡烛图。在 Pine 编辑器新建指标，复制 [ORP.pine](ORP.pine) 的完整源码，保存并添加到图表。原 TradingView 发布入口为 [SPX 主页面](https://cn.tradingview.com/script/UrfyJ48S/) 和 [SOXX 页面](https://cn.tradingview.com/script/y2ycfwhE/)，可从图上署名核对实际版本。
2. **保留旧布局用于对照。** 先记录旧版手调参数和提醒，隐藏原 SPX 与 SOXX 两个实例，避免标记和仪表盘重叠。若已经安装 v7.40.0 合一版，跳过重复添加。
3. 在「设置 → 输入 → 02 标的与仪表盘 → 参数选择」保留「自动识别」。切换图表，核对署名里的 `Version 7.40.0` 和参数组。悬停在常规盘仪表盘版本号上可查看参考源。
4. 在「01 常用 · 仪表盘与早盘信号」恢复需要的开关。早盘 TD / BD / Probe 和 O↑ / O↓ 默认都关闭。原有提醒需要另外迁移，见下方说明。

## 自动识别与参数

| 图表标的 | 署名参数组 | 首小时方向门槛 | 首小时 LOW / HOT 振幅 | 15:35 过去 15 分钟变动门槛 | 默认尾盘及次日价格参考 |
| --- | --- | ---: | ---: | ---: | --- |
| SPX | SPX | 0.15% | 0.50% / 0.60% | 0.15% | `BATS:SPY` |
| SPY | SPX | 0.15% | 0.50% / 0.60% | 0.15% | SPY 常规盘 |
| SOXX | SOXX | 0.25 × ATR20 | 1.05% / 1.65% | 0.30% | SOXX 常规盘 |
| QQQ | QQQ | 0.20 × ATR20 | 0.50% / 0.85% | 0.20% | QQQ 常规盘 |
| SOXL | SOXL | 0.25 × ATR20 | 3.30% / 5.00% | 1.00% | SOXL 常规盘 |

- **图表价格和参考源分开。** 开盘区间始终取当前图表。SPX 默认借用 SPY 做尾盘和次日参考。需要指定其他来源时，在「09 数据参考源」选 `Manual`。从 SOXX 版升级且原来手动指定了参考源时，请核对符号。旧 SOXX 版的手动框默认为 `NASDAQ:SOXX`，合一版共用的手动框默认为 `BATS:SPY`。SOXX 图用 `Auto` 时仍取自身常规盘。导出的 `J_ND_SPY_*` 保留兼容列名，实际参考源见收盘 JSON 的 `next_day_reference`。
- **手动固定参数。** 在「02 标的与仪表盘」选具体参数组，在第 10 至 13 组分别调整。首小时方向门槛只影响评分中的涨跌分项。ATR20 取此前已完成交易日的数据。LOW / HOT 的最终判断还受 VIX 等条件影响。
- **其他标的。** 按图表代码匹配。未单独定标的标的默认沿用 SPX 参考设置。手动选择与图表不匹配的参数时，仪表盘会显示「参考」。切换参数不会改变图表的交易时段或补齐缺失行情。

## 怎样读图

| 时间或标记 | 读法 |
| --- | --- |
| OR High / OR Low | 默认使用美东 09:30 起的前 30 分钟最高价与最低价。二者之差记作 1R，供区间扩展线使用。 |
| 早盘 TD / BD / Probe | 一分钟标准图可单独开启美东 09:30 至 09:59 的背离与试探。开关和对应的收盘提醒各自独立。 |
| O↑ / O↓ | 1 或 5 分钟图上的开盘延续观察。可选至少等待 5 或 10 分钟，还需满足背景、结构和 K 线数量条件。 |
| 实时方向 / 10:30 | 实时分随盘中行情变化。10:30 分是首小时快照，一分钟图在 10:29 那根 K 线确认收盘后读取。两格方向可以不同。 |
| BD / TD、B PROBE / T PROBE | 菱形表示底部或顶部 MACD 柱背离，三角形表示局部低点或高点试探。橙色表示与触发时的实时方向背景相反。尚未走完复核窗口的试探不计入强、弱、失。 |
| rC / rP、F CALL / F PUT | r 为突破、连续收在区间外并离开边界后的首次有效回踩。F 表示还通过了时段、方向、VWAP 和首小时波动筛选。 |
| E、尾盘与次日 | 观察扩张、尾盘结构和次日候选。标记描述当前满足的条件，脚本不会执行交易。 |

**周期与时段。** 支持 1、5、15、30、60 分钟标准蜡烛图。每个周期按自身 K 线确认，不能把一分钟信号直接套到其他周期。小时图用 30 分钟子 K 恢复 OR30，包含它的小时 K 收盘后才可用。默认按纽约时间计算，常规盘为 09:30 至 16:00。已列入脚本日历的半日市在默认时段下按 13:00 处理。缺少收盘 K 线或对应时段行情时，部分字段会留空。

## 提醒与日志

**先核对标的、周期和参数，再重建提醒。** [TradingView 的提醒机制](https://www.tradingview.com/pine-script-docs/concepts/alerts/)会保留创建时的脚本、输入、标的和周期。切换图表或隐藏旧指标不会自动迁移原提醒。核对新版提醒后，按需停用旧提醒以防重复通知。

| 需求 | 设置 |
| --- | --- |
| 单项条件 | 创建提醒时选择 ORP 对应的条件。合一版次日两项名称是 `ORP Next-Day CALL Candidate` 与 `ORP Next-Day PUT Candidate`。 |
| 动态事件 | 打开对应的脚本提醒开关，再创建「任何 `alert()` 函数调用」提醒。早盘绘图开关本身不会创建提醒。 |
| 收盘 JSON | 在「18 复盘导出 / Journal」启用「收盘发送 Journal JSON 备份」，另建「任何 `alert()` 函数调用」提醒。默认启用的「只发送收盘 Journal」会让其他动态提醒静默，独立条件提醒仍可工作。只在实时收盘发送，不补发历史。 |
| 历史 CSV | 保持 Journal 导出开关开启，导出图表数据。用 `J_EOD_FLAG` 核对收盘行，用 `J_Direction1030` 核对首小时冻结分。`Top Probe` 等绘图列记录标记纵坐标，核对触发请比时间与是否有值，价格另取 OHLC。 |

## 如果仍需双开

只在需要保留两套独立布局时，同时添加 [paired/ORP.pine](paired/ORP.pine) 和 [paired/SOXX_ORP.pine](paired/SOXX_ORP.pine)，两者都保留「双开分工」，并隐藏合一版。SOXX 图由 SOXX 版显示，其他图由 SPX 版显示。QQQ 与 SOXL 仍能自动选用对应预设。需要自定义四组阈值时，选合一版。

若只保留其中一个备选实例，把「运行方式」改为「单开自动」。两个实例无法获知对方的可见状态。需要回退到原默认双开版本时，使用 [v7.39.0 双开附件](https://github.com/VincentWangCD1/spx-opening-range-probe/releases/download/v7.39.0/ORP_v7.39.0_paired.zip)。

## 验证与限制

**新旧版同图对照。** 以 2026 年 12 月 18 日为截止日，对齐设置后，SPX 与 SOXX 一分钟图共 12,054 行、每组 50 个导出字段逐项一致。早盘专属 TD / BD / Probe 属于图形标签，CSV 未覆盖。

QQQ 与 SOXL 的独立门槛会改变信号频率。不同数据源的报价、成交量、时段和 VIX 缺值都可能影响评分。历史同向次数不能直接当作交易胜率。详细样本、已知差异和复核步骤见 [VALIDATION.md](VALIDATION.md)。

## Copyright and license

Copyright © 2026 VincentWangCD. 本仓库原创 Pine 源码及文档按 Mozilla Public License 2.0 提供。分发修改过的受许可源文件时，应保留许可声明，并按 MPL 2.0 提供相应源代码。内置《怪盗圣少女》头像的相关权利归原权利人，MPL 2.0 适用于项目原创代码和文档。公开分发时请确认所用头像的授权。完整条款见 [LICENSE](LICENSE)。
