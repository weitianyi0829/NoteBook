### 文件二：数据字典导出脚本 (`show_pools.py`)

**用途**：读取本地的 Parquet 文件，将所有可用的宽基指数、申万行业及概念板块名称导出为 Excel 表格，方便写策略时复制确切名称，避免拼写错误。

Python

```
import pandas as pd

# 1. 读取本地映射表
universe_path = 'data_center/universe_2025-12-05.parquet'
df_mapping = pd.read_parquet(universe_path)

pool_types = {
    'index': '主要宽基指数',
    'sw_l1': '申万一级行业',
    'sw_l2': '申万二级行业',
    'sw_l3': '申万三级行业',
    'concept': '概念板块'
}

excel_dict = {}

# 2. 遍历提取并去重
for p_type, display_name in pool_types.items():
    name_list = list(df_mapping[df_mapping['pool_type'] == p_type]['pool_name'].dropna().unique())
    print(f"=== {display_name} (共 {len(name_list)} 个) ===")
    print(name_list[:10], "...\n") # 控制台仅打印前10个预览
    excel_dict[display_name] = pd.Series(name_list)

# 3. 导出为 Excel 文件
df_export = pd.DataFrame(excel_dict)
export_path = 'data_center/板块名称对照表.xlsx'
df_export.to_excel(export_path, index=False)
print(f"✅ 完整列表已导出至: {export_path}")
```