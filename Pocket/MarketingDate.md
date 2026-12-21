# 如何收集整理 Pocket Market 上的数据

问问ai看怎么办吧？

做一个 Pocket NFT Market Tracker 的 google sheet来进行追踪 

## 12-21 初始功能如下

[Pocket Market Tracker](GoogleSheetAppScript.sg)

### 1. 自动数据采集

- 每天早上8点自动采集 PocketPad Market 数据。
- 通过 API 获取市场数据。

### 2. Google Sheets 数据存储

每日记录以下指标：
- Owners：持有者数量
- Listed：上架数量
- Floor Price：地板价
- 24h Volume：24小时交易额
- Total Volume：累计交易额
- Sales 24h：24小时成交笔数
- Max Listing：最高挂牌价
- Listing Rate：上架率
- 同时记录采集日期、时间及交易额统计窗口。

### 3. Dashboard 数据仪表盘
- 展示最新市场数据。
- 自动读取最新一条采集记录。
- 展示上架率。
- 展示最后更新时间。

### 4. 历史趋势图表

目前有四张趋势图：
- Owners Trend：持有者数量趋势
- Listed Trend：上架数量趋势
- Floor Price Trend：地板价趋势
- 24h Volume Trend：24小时交易额趋势
- 随着每日数据增加，图表自动纳入新记录。

### 5. 当前使用方式
- 每天自动采集，无需手动操作。
- 打开 Google Sheets 即可查看 Dashboard。
- 原始数据保存在 Daily Data 工作表。
- Dashboard 负责展示最新数据和历史趋势。
