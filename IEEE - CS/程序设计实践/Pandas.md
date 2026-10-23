

这份 **Pandas** 讲义的核心知识点整理如下，针对重点和常考/易错点进行了提炼，方便你快速通关：

## 一、 核心数据结构

|**数据结构**|**维度**|**特点**|**常用初始化**|
|---|---|---|---|
|**`Series`**|一维|带标签（索引 `index`）的同构数组。|`pd.Series(data, index=index)`，`data` 可为列表、字典、标量或 ndarray。|
|**`DataFrame`**|二维|带行列标签的大型异构表格（类似 SQL 表/Excel）。|`pd.DataFrame(data, index=..., columns=...)`，支持字典、列表、ndarray、Series 组合。|

> 💡 **多级索引 (MultiIndex)**：Pandas 支持高维标签嵌套，字典作为输入时可以通过嵌套元组直接初始化多级索引 DataFrame。


注意这里面重要的是标签索引而不是位置。


## 二、 索引与数据选择（重难点与避坑）

### 1. 三种索引方式的区别

|**方式**|**核心机制**|**切片区间规则**|**找不到标签时的表现**|
|---|---|---|---|
|**`.loc[]`**|**基于标签（Label-based）**|**闭区间**（包含起点和终点，如 `'a':'f'`）|抛出 `KeyError`|
|**`.iloc[]`**|**基于位置（Integer-position）**|**左闭右开**（标准 Python 语义，如 `1:7`）|索引超出范围抛出 `IndexError`|
|**`[]`**|直接选择列或进行行切片|—|—|

### 2. 讲义经典练习坑点解析

#### 练习一：交换 A、B 两列的值

- ❌ **错误写法**：`df[['B', 'A']] = df[['A', 'B']]`
    
    > **原因**：Pandas 具有自动标签对齐机制。赋值时它会自动按列名匹配，导致最终值并没有实现交换。
    
- ✅ **正确写法**：
    
    Python
    
    ```
    df.loc[:, ['B', 'A']] = df[['A', 'B']].values[cite: 2]
    ```
    
    > **技巧**：使用 `.values` 将右侧转为没有标签的纯 NumPy 数组，打断 Pandas 的自动列名匹配对齐。
    

#### 练习二：查找指定区域

求矩阵中第 **1-2 列**（列位置 1, 2）、**2-4 行**（行位置 2, 3, 4）的子集：

- **按位置 (`.iloc`)**：`df1.iloc[2:5, 1:3]`
    
- **按标签 (`.loc`)**：需要根据实际行/列标签取值（例如 `df1.loc[4:8, [2, 4]]`）。
    

## 三、 数据合并与连接 (Merge & Join)

|**函数**|**使用场景**|**核心参数**|
|---|---|---|
|**`pd.concat()`**|**轴向堆叠/拼接**（沿行或列方向直接拼接）。|`axis=0`（上下堆叠）/ `axis=1`（左右拼接）；<br><br>  <br><br>`join='outer'/'inner'`；<br><br>  <br><br>`keys=[...]`（创建多层级索引）。|
|**`pd.merge()`**|**SQL 风格的键值关联**（主键 Join）。|`on=['key1', 'key2']`；<br><br>  <br><br>`how='inner'/'left'/'right'/'outer'`。|
|**`df.join()`**|基于**索引 (Index)** 的快捷合并。|以左表为主体进行快速拼接。|

## 四、 缺失值处理 (Missing Data)

1. **缺失值表示**：Pandas 统一用 `NaN` (Not a Number) 表示缺失数据。
    
2. **判断与检查**：
    
    - 使用 `pd.isna(df)` 或 `df.isna()` 检测非空/缺失。
        
    - ⚠️ **特别提醒**：`np.nan == np.nan` 的评估结果为 **`False`**，千万不能用 `==` 来判断缺失值！
        
3. **缺失值填充**：
    
    - `df.fillna(value)`：用标量或特定数据填充缺失值。
        

## 五、 分组操作 (GroupBy)

分组遵循经典的 **“拆分 - 应用 - 组合 (Split-Apply-Combine)”** 范式：

1. **拆分 (Split)**：根据某些标准将数据集按 key 拆分为若干组。
    
2. **应用 (Apply)**：
    
    - **聚合 (Aggregation)**：求和 `.sum()`、均值 `.mean()`、计数等汇总统计。
        
    - **转换 (Transformation)**：如组内标准化、组内填充 NA。
        
    - **过滤 (Filter)**：根据分组统计条件丢弃不符合条件的组。
        
3. **常用语法**：
    
    Python
    
    ```
    # 简单分组聚合
    df.groupby('B').sum()[cite: 2]
    
    # 自定义复杂分组函数
    def compute_metrics(x):
        return pd.Series({'b_sum': x['b'].sum(), 'c_mean': x['c'].mean()})[cite: 2]
    
    df.groupby('a').apply(compute_metrics)[cite: 2]
    ```
    

## 六、 数据读取与写入 (IO)

- **常用函数**：`pd.read_csv()` / `df.to_csv()`，`pd.read_excel()` / `df.to_excel()` 等。
    
- **`read_csv` 核心参数**：
    
    - `sep`：分隔符（如 `','`, `'\t'`）。
        
    - `header`：指定哪行为表头。
        
    - `index_col`：指定哪一列作为行索引。
        
    - `skiprows`：跳过开头的某些行。
        
    - `na_values`：指定哪些字符串值需要被视作 `NaN` 解析。


