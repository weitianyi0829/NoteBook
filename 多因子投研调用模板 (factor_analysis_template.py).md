### 文件三：多因子投研调用模板 (`factor_analysis_template.py`)

**用途**：展示如何结合本地股票池映射与 `xtdata` 行情接口，完成“板块筛选 -> 行情下载 -> 因子计算”的闭环。

Python

```
import pandas as pd
from xtquant import xtdata

# 1. 读取本地映射表
universe_path = 'data_center/universe_2025-12-05.parquet'
df_mapping = pd.read_parquet(universe_path)

# 2. 灵活组合筛选条件 (以沪深300中的电子股为例)
# 注意：申万一级行业名称通常带有罗马数字后缀，如 '电子I'
hs300_mask = (df_mapping['pool_type'] == 'index') & (df_mapping['pool_name'] == '沪深300')
elec_mask = (df_mapping['pool_type'] == 'sw_l1') & (df_mapping['pool_name'] == '电子I')

hs300_stocks = set(df_mapping[hs300_mask]['stock_code'])
elec_stocks = set(df_mapping[elec_mask]['stock_code'])

# 求交集获取最终股票池
target_pool = list(hs300_stocks & elec_stocks)
print(f"筛选目标股票池共: {len(target_pool)} 只")

# 3. 调用 xtdata 获取量价数据并计算因子
if len(target_pool) > 0:
    start_date = '20250101'
    end_date = '20251205'

    # 确保持地有数据缓存
    for stock in target_pool:
        xtdata.download_history_data(stock, period='1d', start_time=start_date, end_time=end_date)

    # 提取面板数据
    market_data = xtdata.get_market_data(
        field_list=['close', 'volume'], 
        stock_list=target_pool, 
        period='1d', 
        start_time=start_date, 
        end_time=end_date
    )

    # 计算 20 日动量因子示例
    if not market_data['close'].empty:
        close_prices = market_data['close']
        momentum_20d = close_prices / close_prices.shift(20) - 1
        
        print("\n20日动量因子最新截面计算结果：")
        print(momentum_20d.iloc[:, -1].dropna().sort_values(ascending=False).head())
```

### 关键备忘录 (Checklist)

- **环境依赖**：需要确保安装 `pandas`, `jqdatasdk`, `pyarrow`, `openpyxl` (导出 Excel 用), `xtquant`。
- **行业名称陷阱**：在使用精确匹配进行筛选前，务必查阅 `板块名称对照表.xlsx`。聚宽的申万一级通常带有 `I`（如 `通信I`），二级带有 `II`（如 `半导体II`）。遇到不确定的名称，推荐使用 `df_mapping['pool_name'].str.contains('关键字', na=False)` 进行模糊匹配。