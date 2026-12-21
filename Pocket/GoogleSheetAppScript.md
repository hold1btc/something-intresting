
const CONFIG = {
  sheetName: 'Daily Data',
  timezone: 'Asia/Shanghai',
  volumeUrl: 'https://api.pocketpad.io/market/pocket/volume',
  listingsUrl: 'https://api.pocketpad.io/market/pocket/listings?status=active&sort=price_asc&limit=16'
};

// 第一次运行：初始化表格和每日定时任务
function setup() {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  ss.setSpreadsheetTimeZone(CONFIG.timezone);

  let sheet = ss.getSheetByName(CONFIG.sheetName);
  if (!sheet) {
    sheet = ss.insertSheet(CONFIG.sheetName);
  }

  const headers = [
    'Date', 'Time', 'Owners', 'Listed',
    'Floor Price (ETH)', '24h Volume (ETH)',
    'Total Volume (ETH)', 'Sales 24h',
    'Max Listing (ETH)', 'As Of', 'Window Start'
  ];

  sheet.getRange(1, 1, 1, headers.length).setValues([headers]);
  sheet.setFrozenRows(1);

  // 避免重复创建定时任务
  ScriptApp.getProjectTriggers().forEach(trigger => {
    if (trigger.getHandlerFunction() === 'collectData') {
      ScriptApp.deleteTrigger(trigger);
    }
  });

  ScriptApp.newTrigger('collectData')
    .timeBased()
    .everyDays(1)
    .atHour(8)
    .inTimezone(CONFIG.timezone)
    .create();

  Logger.log('初始化完成，已设置每日早上8点采集。');
}

// 获取 API 数据
function fetchJson(url) {
  const response = UrlFetchApp.fetch(url, {
    method: 'get',
    headers: { 'Accept': 'application/json' },
    muteHttpExceptions: true
  });

  const status = response.getResponseCode();
  if (status !== 200) {
    throw new Error('API 请求失败：HTTP ' + status +
      '，内容：' + response.getContentText().slice(0, 500));
  }

  return JSON.parse(response.getContentText());
}

// Wei 转 ETH
function weiToEth(value) {
  return Number(value) / 1e18;
}

// 每日采集
function collectData() {
  const volume = fetchJson(CONFIG.volumeUrl);
  const listings = fetchJson(CONFIG.listingsUrl);

  const now = new Date();
  const date = Utilities.formatDate(now, CONFIG.timezone, 'yyyy-MM-dd');
  const time = Utilities.formatDate(now, CONFIG.timezone, 'HH:mm:ss');

  const row = [
    date,
    time,
    volume.owners,
    listings.total,
    weiToEth(listings.facets.price.minWei),
    weiToEth(volume.volume24hWei),
    weiToEth(volume.volumeWei),
    volume.sales24h,
    weiToEth(listings.facets.price.maxWei),
    volume.asOf,
    volume.windowStart
  ];

  const sheet = SpreadsheetApp.getActiveSpreadsheet()
    .getSheetByName(CONFIG.sheetName);

  if (!sheet) {
    throw new Error('找不到数据表，请先运行 setup()');
  }

  sheet.appendRow(row);

  Logger.log('采集成功：' + JSON.stringify(row));
}


function createDashboard() {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  const data = ss.getSheetByName('Daily Data');

  if (!data || data.getLastRow() < 2) {
    throw new Error('Daily Data 中没有有效数据');
  }

  let dash = ss.getSheetByName('Dashboard');
  if (!dash) dash = ss.insertSheet('Dashboard');

  // 清理旧内容和图表
  dash.clear();
  dash.getCharts().forEach(chart => dash.removeChart(chart));

  // 标题
  dash.getRange('A1:H1').merge()
    .setValue('POCKET NFT MARKET DASHBOARD')
    .setFontSize(18).setFontWeight('bold');

  dash.getRange('A2:H2').merge()
    .setValue('PocketPad Market | Daily Market Monitor')
    .setFontColor('#666666');

  // 核心指标
  const cards = [
    {label: 'Owners', cell: 'A5', col: 'C'},
    {label: 'Listed', cell: 'C5', col: 'D'},
    {label: 'Floor Price (ETH)', cell: 'E5', col: 'E'},
    {label: '24h Volume (ETH)', cell: 'G5', col: 'F'}
  ];

  const labels = ['A4:B4', 'C4:D4', 'E4:F4', 'G4:H4'];

cards.forEach((item, i) => {
  dash.getRange(labels[i]).merge().setValue(item.label);
  dash.getRange(item.cell).setFormula(
    `=INDEX('Daily Data'!${item.col}:${item.col},COUNTA('Daily Data'!${item.col}:${item.col}))`
  );
});

  // 辅助指标
  const extraCards = [
    {label: 'Total Volume (ETH)', range: 'A7:B7', cell: 'A8', col: 'G'},
    {label: 'Sales 24h', range: 'C7:D7', cell: 'C8', col: 'H'},
    {label: 'Max Listing (ETH)', range: 'E7:F7', cell: 'E8', col: 'I'}
  ];

 extraCards.forEach(item => {
  dash.getRange(item.range).merge().setValue(item.label);
  dash.getRange(item.cell).setFormula(
    `=INDEX('Daily Data'!${item.col}:${item.col},COUNTA('Daily Data'!${item.col}:${item.col}))`
  );
});

  // 上架率
  dash.getRange('G7:H7').merge().setValue('Listing Rate');
  dash.getRange('G8').setFormula(
  '=IFERROR(INDEX(\'Daily Data\'!D:D,COUNTA(\'Daily Data\'!D:D))/2500,0)'
);
  dash.getRange('G8').setNumberFormat('0.00%');

  // 最新更新时间
  dash.getRange('A10:H10').merge().setValue('Last Updated');
  dash.getRange('A11:H11').merge().setFormula(
  '=TEXT(INDEX(\'Daily Data\'!A:A,COUNTA(\'Daily Data\'!A:A)),"yyyy-mm-dd")&" "&TEXT(INDEX(\'Daily Data\'!B:B,COUNTA(\'Daily Data\'!B:B)),"hh:mm:ss")'
);

  // 数字格式
  dash.getRange('E5').setNumberFormat('0.0000');
  dash.getRange('G5').setNumberFormat('0.0000');
  dash.getRange('A8').setNumberFormat('0.0000');
  dash.getRange('E8').setNumberFormat('0.0000');

  // 卡片样式
  ['A4:B4','C4:D4','E4:F4','G4:H4',
   'A7:B7','C7:D7','E7:F7','G7:H7',
   'A10:H10'].forEach(r => {
    dash.getRange(r)
      .setBackground('#E8EEF7')
      .setFontWeight('bold');
  });

  ['A5:B5','C5:D5','E5:F5','G5:H5',
   'A8:B8','C8:D8','E8:F8','G8:H8',
   'A11:H11'].forEach(r => {
    dash.getRange(r)
      .setBackground('#F5F7FA')
      .setVerticalAlignment('middle');
  });

  ['A5','C5','E5','G5'].forEach(cell => {
    dash.getRange(cell).setFontSize(20).setFontWeight('bold');
  });

  // 趋势图：使用整列数据范围，后续新增记录自动纳入
  const dateRange = data.getRange('A:A');

  function addTrendChart(title, column, row, col) {
    const valueRange = data.getRange(column + ':' + column);

    const chart = dash.newChart()
      .setChartType(Charts.ChartType.LINE)
      .addRange(dateRange)
      .addRange(valueRange)
      .setNumHeaders(1)
      .setOption('title', title)
      .setOption('legend', {position: 'none'})
      .setOption('width', 600)
      .setOption('height', 320)
      .setPosition(row, col, 0, 0)
      .build();

    dash.insertChart(chart);
  }

  addTrendChart('Owners Trend', 'C', 13, 1);
  addTrendChart('Listed Trend', 'D', 13, 5);
  addTrendChart('Floor Price Trend (ETH)', 'E', 30, 1);
  addTrendChart('24h Volume Trend (ETH)', 'F', 30, 5);

  // 页面布局
  dash.setColumnWidths(1, 8, 120);
  dash.setFrozenRows(2);

  Logger.log('Dashboard V2 创建成功');
}

