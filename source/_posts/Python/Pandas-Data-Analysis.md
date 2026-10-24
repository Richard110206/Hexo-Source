---
title: 'Pandas: Data Analysis'
date: 2025-09-13 13:01:56
tags: [Python, Pandas]
index_img: https://github.com/Richard110206/Blog-image/blob/main/cover/Pandas.png?raw=true
category: Python
category_bar: true
description: The document introduces the fundamental methods of data analysis using the pandas library, covering key operations such as reading Excel files and processing data within them.
---

{%note info%}
{%fold into @ 什么是 pip？ %}
`pip` 是 Python 的包管理工具，全称是 **P**ython **I**nstalls **P**ackages，所有人都可以下载或上传自己开发的库到 PyPI 上。Pandas 的安装命令如下：
```bash
pip install pandas
```
{%endfold%}
{%endnote%}

{%note info%}
下文所有代码示例默认都已执行 `import pandas as pd`，为了简洁不再重复写出。
{%endnote%}

### 一、Series 对象

`Series` 是 Pandas 中**存储多种类型的一维数组**，由两部分组成：

- **data**：实际的数据值（可以是 int / float / str / object 等）
- **index**：与数据等长的索引（标签）

可以把它理解成「**带标签的列**」，是构成 DataFrame 的基本单元。

#### 1.1 默认索引（数字 0 起）

不指定 `index` 时，Pandas 会自动生成从 0 开始的整数索引：

```python
s1 = pd.Series([1, 2, 3, 4, 5])
print(s1)
```
```
0    1
1    2
2    3
3    4
4    5
dtype: int64
```
此时只能用**位置**（如 `s1[0]`、`s1[1:3]`）进行索引。

#### 1.2 自定义索引（标签）

通过 `index` 参数指定任意标签：

```python
s2 = pd.Series([1, 2, 3, 4, 5], index=['a', 'b', 'c', 'd', 'e'])
print(s2)
```
```
a    1
b    2
c    3
d    4
e    5
dtype: int64
```
此时既可以用**位置**（`s2[0]`），也可以用**标签**（`s2['a']`）进行索引——后者可读性更强。

#### 1.3 切片索引

两种索引方式都支持切片：

```python
# 标签切片（注意：闭区间，含右端点）
print(s2['a':'d'])
```
```
a    1
b    2
c    3
d    4
dtype: int64
```

#### 1.4 单独取出数据 / 索引

```python
print(s2.index)   # Index(['a', 'b', 'c', 'd', 'e'], dtype='object')
print(s2.values)  # [1 2 3 4 5]   ← NumPy 数组，可继续做向量化运算
```

{%note info%}
**Series 适合什么场景？**

- 表示**单列**数据（如全班成绩、一组温度读数）
- 作为 DataFrame 的列被取出时，会自动变成 Series（`df['年龄']` 返回 Series）
- 标签索引让代码自带「字段名」，比纯 NumPy 数组更易读
{%endnote%}

### 二、DataFrame 对象

`DataFrame` 是 Pandas 中**二维的表格型数据结构**，可以理解成「带行列标签的 Excel 表」。它的核心参数有三个：

```python
pd.DataFrame(data, index=None, columns=None)
# data: 数据主体；index: 行索引；columns: 列名
```

#### 2.1 用嵌套列表创建（按行构造）

每一行是一条记录，适合**行与行之间结构一致**的场景：

```python
data = [
    [110, 135, 125],   # 同学 1 的语文/数学/英语
    [115, 140, 130],   # 同学 2
    [120, 145, 135],   # 同学 3
]
df = pd.DataFrame(data=data, columns=['语文', '数学', '英语'])
print(df)
```
```
    语文   数学   英语
0  110  135  125
1  115  140  130
2  120  145  135
```

#### 2.2 用字典创建（按列构造）

每一列对应一个 key，value 是该列所有行的值——这是实际工作中**最常用**的方式：

```python
df = pd.DataFrame({
    '语文': [110, 115, 120],
    '数学': [135, 140, 145],
    '英语': [125, 130, 135],
    '班级': '24-3班',   # 标量会自动广播到每一行
})
print(df)
```
```
    语文   数学   英语     班级
0  110  135  125  24-3班
1  115  140  130  24-3班
2  120  145  135  24-3班
```

{%note info%}
**两种构造方式如何选？**

| 场景 | 推荐方式 |
|:--|:--|
| 数据是从 JSON / API / 字典里来的 | 字典构造（直接传 `data=dict`） |
| 数据是从手动列举、CSV 解析、矩阵运算来的 | 嵌套列表构造（按行写入更自然） |
| 想给某列赋同一个值（如全局的「班级」） | 字典构造的**标量广播**特性最方便 |

实际项目中 90% 的 DataFrame 都是从 `read_excel` / `read_csv` 直接读出来的，**手动构造**主要用于构造测试数据或小样本。
{%endnote%}

### 三、导入外部数据

#### 3.1 读取 `.xls` / `.xlsx` 文件

```python
pd.read_excel(file_path, sheet_name=0)
```

`sheet_name` 是最常用的参数：

| 取值 | 含义 |
|:--|:--|
| `0`（默认） | 读取第一个工作表 |
| `1` | 读取第二个工作表 |
| `'sheet名'` | 读取**指定名称**的工作表 |
| `None` | 读取**所有工作表**，返回 dict |
| `[1, 2, 'Sheet4']` | 读取**多个工作表** |

```python
df = pd.read_excel('附件.xlsx', '男胎检测数据')
print(df.head())  # 默认前 5 行
print(df.tail())  # 默认后 5 行
print(df.shape)   # (1082, 31)  —— 行数、列数
```
```
   序号  孕妇代码  年龄     身高    体重  ... 被过滤掉读段数的比例 染色体的非整倍体 怀孕次数  生产次数 胎儿是否健康
0   1  A001  31  160.0  72.0  ...   0.027484      NaN    1     0      是
1   2  A001  31  160.0  73.0  ...   0.019617      NaN    1     0      是
2   3  A001  31  160.0  73.0  ...   0.022312      NaN    1     0      是
3   4  A001  31  160.0  74.0  ...   0.023280      NaN    1     0      是
4   5  A002  32  149.0  74.0  ...   0.024212      NaN    2     1      否
```

#### 3.2 指定行 / 列索引

```python
# 把第 4 列（年龄）作为行索引
df = pd.read_excel('附件.xlsx', '男胎检测数据', index_col=3)

# 文件没有表头：不让 Pandas 把第一行当列名
df = pd.read_excel('附件.xlsx', '男胎检测数据', header=None)
```

#### 3.3 只导入部分列（`usecols`）

`usecols` 支持三种写法：**列下标、Excel 区间、列名**：

```python
# 只导入第 2 列（孕妇代码）
df = pd.read_excel('附件.xlsx', '男胎检测数据', usecols=[1])

# 导入第 2~4 列
df = pd.read_excel('附件.xlsx', '男胎检测数据', usecols=[1, 2, 3])

# 用 Excel 列字母区间：A 到 C 列
df = pd.read_excel('附件.xlsx', '男胎检测数据', usecols='A:C')

# 用列名指定（推荐！列的顺序变化也不会出错）
df = pd.read_excel('附件.xlsx', '男胎检测数据', usecols=['孕妇代码', '年龄'])
```

{%note info%}
**生产环境推荐用列名指定 `usecols`**

Excel 模板经常会增删列，如果用下标（`usecols=[1]`）或字母区间（`'A:C'`），上游加了一列你的代码就 silent 失败。用列名 `usecols=['孕妇代码', '年龄']`，**只要列名不变，代码就稳定**。
{%endnote%}

#### 3.4 其他常用读取函数

| 函数 | 适用文件 |
|:--|:--|
| `pd.read_csv()` | `.csv` / `.tsv` 等纯文本表格 |
| `pd.read_excel()` | `.xls` / `.xlsx` |
| `pd.read_json()` | `.json`（API 返回的常见格式） |
| `pd.read_html()` | 直接从网页 `<table>` 抓表格 |
| `pd.read_sql()` | 从数据库 SQL 查询读入 |
| `pd.read_parquet()` | 大数据场景，比 CSV 快且省空间 |

### 四、数据清洗

真实数据永远是脏的——缺失值、重复行、异常值是数据分析师每天都要面对的三大顽疾。Pandas 提供了一套系统的方法来处理它们。

#### （一）缺失值处理

##### 4.1.1 查找缺失值
```python
import pandas as pd
df=pd.read_excel('附件.xlsx','男胎检测数据')
print(df.info())
```
{%fold into @查看运行结果%}
```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 1082 entries, 0 to 1081
Data columns (total 31 columns):
 #   Column        Non-Null Count  Dtype  
---  ------        --------------  -----  
 0   序号            1082 non-null   int64  
 1   孕妇代码          1082 non-null   object 
 2   年龄            1082 non-null   int64  
 3   身高            1082 non-null   float64
 4   体重            1082 non-null   float64
 5   末次月经          1070 non-null   object 
 6   IVF妊娠         1082 non-null   object 
 7   检测日期          1082 non-null   object 
 8   检测抽血次数        1082 non-null   int64  
 9   检测孕周          1082 non-null   object 
 10  孕妇BMI         1082 non-null   float64
 11  原始读段数         1082 non-null   int64  
 12  在参考基因组上比对的比例  1082 non-null   float64
 13  重复读段的比例       1082 non-null   float64
 14  唯一比对的读段数      1082 non-null   int64  
 15  GC含量          1082 non-null   float64
 16  13号染色体的Z值     1082 non-null   float64
 17  18号染色体的Z值     1082 non-null   float64
 18  21号染色体的Z值     1082 non-null   float64
 19  X染色体的Z值       1082 non-null   float64
 20  Y染色体的Z值       1082 non-null   float64
 21  Y染色体浓度        1082 non-null   float64
 22  X染色体浓度        1082 non-null   float64
 23  13号染色体的GC含量   1082 non-null   float64
 24  18号染色体的GC含量   1082 non-null   float64
 25  21号染色体的GC含量   1082 non-null   float64
 26  被过滤掉读段数的比例    1082 non-null   float64
 27  染色体的非整倍体      126 non-null    object 
 28  怀孕次数          1082 non-null   object 
 29  生产次数          1082 non-null   int64  
 30  胎儿是否健康        1082 non-null   object 
dtypes: float64(17), int64(6), object(8)
memory usage: 262.2+ KB
None
```
缺失值一般用 **NaN**（Not a Number）表示。例如本数据集大部分列的非空数量为 1082，但「染色体的非整倍体」列只有 126 个非空值，说明这一列存在大量缺失。
{%endfold%}

##### 4.1.2 用 `isnull()` 定位缺失值

```python
print(df.isnull())         # 整表布尔矩阵
print(df.isnull().sum())   # 每列缺失数（最常用）
```

{%fold into @查看 df.isnull() 运行结果%}
```
         序号   孕妇代码     年龄     身高  ...  染色体的非整倍体   怀孕次数   生产次数  胎儿是否健康
0     False  False  False  False  ...      True  False  False   False
1     False  False  False  False  ...      True  False  False   False
2     False  False  False  False  ...      True  False  False   False
3     False  False  False  False  ...      True  False  False   False
4     False  False  False  False  ...      True  False  False   False
...     ...    ...    ...    ...  ...       ...    ...    ...     ...
1077  False  False  False  False  ...     False  False  False   False
1078  False  False  False  False  ...     False  False  False   False
1079  False  False  False  False  ...      True  False  False   False
1080  False  False  False  False  ...      True  False  False   False
1081  False  False  False  False  ...      True  False  False   False
```
{%endfold%}

##### 4.1.3 删除缺失值：`dropna()`

默认删除**含有任意缺失值的整行**：

```python
df.dropna(inplace=True)             # 直接修改原 df
df.dropna(subset=['年龄', '体重'])    # 只看指定列是否有缺失
df.dropna(how='all')                # 仅当整行全为 NaN 才删
df.dropna(thresh=30)                # 至少要有 30 个非空值才保留
```

{%fold into @查看运行结果%}
未删除前：
```
[1082 rows x 31 columns]
```
删除后（默认行为）：
```
[126 rows x 31 columns]
```
{%endfold%}

{%note info%}
**慎用 `dropna()` 一刀切**

本例直接 `dropna()` 把 1082 行砍到 126 行，丢失了 88% 的数据，**几乎一定是错的**。正确做法通常是：
- 对**关键列**（如标签 `胎儿是否健康`）用 `dropna(subset=[...])` 删
- 对**非关键列**（如某些次要指标）用 `fillna()` 填补
- 对**整列大部分都缺失的列**（如本例的「染色体的非整倍体」），考虑直接 `drop(axis=1)` 删列
{%endnote%}

##### 4.1.4 填充缺失值：`fillna()`

```python
# 用常数填充
df['体重'].fillna(0, inplace=True)

# 用统计量填充（最常用）
df['体重'].fillna(df['体重'].mean(), inplace=True)     # 均值
df['年龄'].fillna(df['年龄'].median(), inplace=True)   # 中位数（对异常值更鲁棒）

# 用前后值填充（适合时间序列）
df['体重'].fillna(method='ffill', inplace=True)  # 用前一行填
df['体重'].fillna(method='bfill', inplace=True)  # 用后一行填

# 分组填充：用「同年龄段」的均值填，比全局均值更合理
df['体重'] = df.groupby('年龄段')['体重'].transform(
    lambda x: x.fillna(x.mean())
)
```

{%note info%}
**填充策略怎么选？**

| 场景 | 推荐策略 |
|:--|:--|
| 数值列，分布接近正态 | 用 **均值** |
| 数值列，有离群点 | 用 **中位数**（鲁棒） |
| 分类 / 字符串列 | 用 **众数**（`mode()`）或固定值如 `'未知'` |
| 时间序列 | `ffill` / `bfill`（前后值更接近真实） |
| 缺失本身有含义（如「未检测」） | 填 `'未检测'` 当作独立类别 |

**永远不要**用全局均值填充所有缺失——会扭曲数据分布。分组填充（`groupby + transform`）几乎总是更好的选择。
{%endnote%}

#### （二）重复值处理

##### 4.2.1 判断重复值：`duplicated()`

`duplicated()` 返回一个布尔 Series，标记每行是否为「重复行」（**重复出现的第二行及以后**返回 True，第一次出现返回 False）。

```python
# 全列判断：所有列的值完全相同才算重复
df.duplicated()

# 指定列判断：只看「年龄」列是否重复
df.duplicated('年龄')

# 多列组合判断
df.duplicated(['孕妇代码', '年龄'])
```

{%fold into @查看运行结果%}
默认情况（全列判断）：
```
0       False
1       False
2       False
3       False
4       False
         ...
1081    False
Length: 1082, dtype: bool
```
按「年龄」列判断：
```
0       False
1        True
2        True
3        True
4       False
         ...
```
{%endfold%}

##### 4.2.2 删除重复值：`drop_duplicates()`

```python
# 按指定列去重，默认保留第一次出现的行
df = df.drop_duplicates('孕妇代码')

# keep 参数：保留最后一行 / 全部删除
df = df.drop_duplicates('孕妇代码', keep='last')   # 保留最后一行
df = df.drop_duplicates('孕妇代码', keep=False)    # 只要重复就全删
```

| `keep` 取值 | 行为 |
|:--|:--|
| `'first'`（默认） | 保留第一次出现的行 |
| `'last'` | 保留最后一次出现的行 |
| `False` | 重复的行**全部删除**（用于找唯一值） |
{%fold into @查看运行结果%}
默认情况，**无参数**：
```
        序号  孕妇代码  年龄     身高     体重  ... 被过滤掉读段数的比例 染色体的非整倍体 怀孕次数  生产次数 胎儿是否健康
0        1  A001  31  160.0  72.00  ...   0.027484      NaN    1     0      是
1        2  A001  31  160.0  73.00  ...   0.019617      NaN    1     0      是
2        3  A001  31  160.0  73.00  ...   0.022312      NaN    1     0      是
3        4  A001  31  160.0  74.00  ...   0.023280      NaN    1     0      是
4        5  A002  32  149.0  74.00  ...   0.024212      NaN    2     1      否
...    ...   ...  ..    ...    ...  ...        ...      ...  ...   ...    ...
1077  1078  A266  30  159.0  83.35  ...   0.017951      T18    1     0      是
1078  1079  A267  28  155.0  73.76  ...   0.022549      T21    1     0      是
1079  1080  A267  28  155.0  74.06  ...   0.021330      NaN    1     0      是
1080  1081  A267  28  155.0  74.74  ...   0.022013      NaN    1     0      是
1081  1082  A267  28  155.0  75.85  ...   0.016906      NaN    1     0      是

[1082 rows x 31 columns]
```
**含参数**
```
        序号  孕妇代码  年龄     身高     体重  ... 被过滤掉读段数的比例 染色体的非整倍体 怀孕次数  生产次数 胎儿是否健康
0        1  A001  31  160.0  72.00  ...   0.027484      NaN    1     0      是
4        5  A002  32  149.0  74.00  ...   0.024212      NaN    2     1      否
9       10  A003  35  160.0  78.70  ...   0.021138      T21   ≥3     1      是
15      16  A004  26  158.0  71.50  ...   0.021022      NaN   ≥3     1      是
19      20  A005  30  150.0  67.40  ...   0.025210      NaN   ≥3     1      是
...    ...   ...  ..    ...    ...  ...        ...      ...  ...   ...    ...
1062  1063  A263  30  157.0  72.34  ...   0.024222      T21    1     0      是
1066  1067  A264  30  171.0  94.95  ...   0.024366      NaN    1     0      是
1070  1071  A265  32  168.0  95.17  ...   0.025949      NaN    1     0      是
1074  1075  A266  30  159.0  81.24  ...   0.025132   T13T18    1     0      是
1078  1079  A267  28  155.0  73.76  ...   0.022549      T21    1     0      是

[267 rows x 31 columns]
```
{%endfold%}

#### （三）异常值处理

##### 4.3.1 箱型图法识别异常值
箱型线法是基于数据的**四分位数**构建 “箱体” 和 “须”，通过设定合理范围识别异常值，超过**设定的上限或下限**都可以被认定为异常值，具有**不依赖数据分布**、**对极端值鲁棒**的特点。
```python
import pandas as pd
# 读取数据
df = pd.read_excel('附件.xlsx', '男胎检测数据')
# 1. 计算Q1、Q3、IQR和上下限（同步骤1）
Q1 = df['体重'].quantile(0.25) # 下四分位数
Q3 = df['体重'].quantile(0.75) # 上四分位数
IQR = Q3 - Q1 # 四分位距
lower_bound = Q1 - 1.5 * IQR # 下异常值下限
upper_bound = Q3 + 1.5 * IQR # 上异常值上限
# 2. 筛选异常值（低于下限 或 高于上限）
outliers_lower = df[df['体重'] < lower_bound]  # 下异常值
outliers_upper = df[df['体重'] > upper_bound]  # 上异常值
all_outliers = pd.concat([outliers_lower, outliers_upper])  # 所有异常值
```
##### 4.3.2 删除异常值
```python
import pandas as pd

df = pd.read_excel('附件.xlsx', '男胎检测数据')
Q1 = df['体重'].quantile(0.25)
Q3 = df['体重'].quantile(0.75)
IQR = Q3 - Q1
lower_bound = Q1 - 1.5 * IQR
upper_bound = Q3 + 1.5 * IQR

# 筛选正常数据（排除异常值）
df_cleaned = df[(df['体重'] >= lower_bound) & (df['体重'] <= upper_bound)]
```
##### 4.3.3 填充异常值
```python
import pandas as pd
df = pd.read_excel('附件.xlsx', '男胎检测数据')
Q1 = df['体重'].quantile(0.25)
Q3 = df['体重'].quantile(0.75)
IQR = Q3 - Q1
lower_bound = Q1 - 1.5 * IQR
upper_bound = Q3 + 1.5 * IQR
# 计算填充值（用体重列的中位数）
weight_median = df['体重'].median()
# 用中位数填充下异常值（体重 < 下限）
df.loc[df['体重'] < lower_bound, '体重'] = weight_median
# 用中位数填充上异常值（体重 > 上限）
df.loc[df['体重'] > upper_bound, '体重'] = weight_median
```
##### 4.3.4 盖帽处理（Winsorize）
```python
import pandas as pd
df = pd.read_excel('附件.xlsx', '男胎检测数据')
Q1 = df['体重'].quantile(0.25)
Q3 = df['体重'].quantile(0.75)
IQR = Q3 - Q1
lower_bound = Q1 - 1.5 * IQR
upper_bound = Q3 + 1.5 * IQR
# 下异常值替换为下限
df.loc[df['体重'] < lower_bound, '体重'] = lower_bound
# 上异常值替换为上限
df.loc[df['体重'] > upper_bound, '体重'] = upper_bound
```

### 五、数据筛选与排序

清洗完数据后，最常做的两件事就是**按条件查行**和**按字段排序**。

#### loc 与 iloc：两种取行 / 取列的方式

```python
import pandas as pd
df = pd.read_excel('附件.xlsx', '男胎检测数据')

# loc：按「标签」索引 —— 列名、行索引名、布尔条件
df.loc[:, '年龄']                  # 取单列
df.loc[0:5, ['年龄', '身高', '体重']]  # 取前 6 行的指定列
df.loc[df['年龄'] > 35]            # 按条件筛选行

# iloc：按「位置」索引 —— 纯整数下标，左闭右开
df.iloc[0:5]            # 前 5 行（不含第 5 行）
df.iloc[:, 1:4]         # 第 2~4 列
df.iloc[-1]             # 最后一行
```

{%note info%}
**`loc` vs `iloc` 最容易踩的坑**

- `loc` 的切片是**闭区间**：`df.loc[0:5]` 含第 5 行
- `iloc` 的切片是**左闭右开**：`df.iloc[0:5]` 不含第 5 行（和 Python 列表一致）

记忆口诀：**「标签闭合，位置开」**。如果你重置过索引（`df.reset_index(drop=True)`），两者在整数下标上的行为差异就只剩切片区间了。
{%endnote%}

#### 条件筛选

```python
# 单条件：年龄大于 35 岁的孕妇
df[df['年龄'] > 35]

# 多条件：必须用 & | ~，每个条件都要套括号
df[(df['年龄'] > 35) & (df['体重'] < 60)]
df[(df['班级'] == '24-3班') | (df['班级'] == '24-4班')]

# 字符串包含
df[df['孕妇代码'].str.startswith('A00')]

# isin：枚举匹配
df[df['年龄'].isin([28, 30, 32])]

# query()：更接近 SQL 的写法，可读性更好
df.query("年龄 > 35 and 体重 < 60")
```

#### 取出特定列

```python
# 取一列，返回 Series
ages = df['年龄']

# 取多列，返回 DataFrame
subset = df[['年龄', '身高', '体重']]

# 取列 + 筛选行，一条链搞定
df.loc[df['年龄'] > 35, ['孕妇代码', '年龄', '体重']]
```

#### 排序

```python
# 按值排序：年龄从小到大
df.sort_values('年龄')

# 多列排序 + 降序
df.sort_values(['班级', '年龄'], ascending=[True, False])
# 班级升序，同班级内年龄降序

# 按索引排序
df.sort_index()

# 排序后顺手取前 N 名
df.nlargest(10, '体重')   # 体重最大的 10 行
df.nsmallest(10, '年龄')  # 年龄最小的 10 行
```

### 六、分组聚合与数据透视

这是 Pandas 最强大的功能，也是日常数据分析用得最多的部分。

#### groupby：分组聚合

经典 **split-apply-combine** 范式：先把数据按某列分组（split），对每组施加运算（apply），再把结果合并（combine）。

```python
# 按孕妇代码分组，算每组平均年龄
df.groupby('孕妇代码')['年龄'].mean()

# 按是否健康分组，统计每组的平均体重、身高
df.groupby('胎儿是否健康')[['体重', '身高']].mean()

# 多列分组：按「班级 + 是否健康」双维度
df.groupby(['班级', '胎儿是否健康'])['年龄'].mean()
```

#### agg：一次算多个统计量

```python
# 对不同列用不同聚合函数
df.groupby('胎儿是否健康').agg({
    '年龄': ['mean', 'median', 'std'],
    '体重': ['min', 'max'],
    '孕妇代码': 'count'
})
```

#### 聚合函数速查

| 函数 | 含义 | 适用类型 |
|:--|:--|:--|
| `count()` | 非 NaN 数量 | 任意 |
| `nunique()` | 唯一值数量 | 任意 |
| `sum()` / `mean()` / `median()` | 求和 / 均值 / 中位数 | 数值 |
| `min()` / `max()` | 最小 / 最大 | 数值、字符串 |
| `std()` / `var()` | 标准差 / 方差 | 数值 |
| `first()` / `last()` | 第一条 / 最后一条 | 任意 |
| `apply(func)` | 自定义函数 | 任意 |

#### pivot_table：数据透视表

如果 `groupby` 写起来嵌套太深，`pivot_table` 是更直观的二维表格版本（用过 Excel 透视表的话零学习成本）：

```python
# 行：胎儿是否健康；列：班级；值：平均年龄
pd.pivot_table(
    df,
    values='年龄',
    index='胎儿是否健康',
    columns='班级',
    aggfunc='mean',
    fill_value=0        # 空值填 0
)

# 多个聚合函数
pd.pivot_table(
    df,
    values=['年龄', '体重'],
    index='胎儿是否健康',
    aggfunc=['mean', 'count']
)
```

### 七、数据合并

真实项目里数据往往分散在多张表，合并是必修课。

#### concat：物理拼接

把多张表**纵向**或**横向**拼起来，类似 SQL 的 `UNION`：

```python
import pandas as pd

# 假设我们有三年数据
df_2023 = pd.read_excel('data.xlsx', '2023')
df_2024 = pd.read_excel('data.xlsx', '2024')
df_2025 = pd.read_excel('data.xlsx', '2025')

# 纵向拼接（行拼接），ignore_index 重新生成连续行号
df_all = pd.concat([df_2023, df_2024, df_2025], ignore_index=True)

# 横向拼接（列拼接）
df_wide = pd.concat([df_basic, df_extra], axis=1)
```

#### merge：按关键列连接

类似 SQL 的 `JOIN`，根据某列把两张表按行对齐：

```python
# 孕妇基本信息表 + 检测结果表，按「孕妇代码」连接
df_merged = pd.merge(
    df_info,         # 左表
    df_result,       # 右表
    on='孕妇代码',    # 连接键
    how='inner'      # 连接方式
)
```

| `how` 参数 | SQL 对应 | 行为 |
|:--:|:--:|:--|
| `inner` | `INNER JOIN` | 只保留两表都有的键 |
| `left` | `LEFT JOIN` | 保留左表全部，右表无则填 NaN |
| `right` | `RIGHT JOIN` | 保留右表全部 |
| `outer` | `FULL OUTER JOIN` | 两表键的并集 |

{%note info%}
**何时用 concat，何时用 merge？**

- **`concat`**：两张表结构**相同**（列名一样或行索引一样），只是想堆叠起来 → 像把多块乐高拼成一根长条
- **`merge`**：两张表结构**不同**，需要按某个键（如 ID）对应起来 → 像用「孕妇代码」把基本信息和检测结果粘在一起

简记：**「同构堆叠用 concat，异构关联用 merge」**。
{%endnote%}

### 八、数据导出

读进来、洗完、算完，最后一步是**写出去**：

```python
# 导出 Excel
df.to_excel('result.xlsx', index=False, sheet_name='清洗结果')

# 导出 CSV（推荐用于程序间交换）
df.to_csv('result.csv', index=False, encoding='utf-8-sig')
# utf-8-sig 带 BOM，避免 Excel 打开中文乱码

# 导出到多个 Sheet
with pd.ExcelWriter('report.xlsx') as writer:
    df_raw.to_excel(writer, sheet_name='原始数据', index=False)
    df_clean.to_excel(writer, sheet_name='清洗后', index=False)
    df_summary.to_excel(writer, sheet_name='统计汇总', index=False)
```

{%note info%}
**`index=False` 是好习惯**

DataFrame 默认会把行索引（0, 1, 2, ...）也写进文件，导出 Excel / CSV 时几乎总要加上 `index=False`，否则第一列会出现一列无意义的序号，后面读回来还要再处理一次。
{%endnote%}

### 九、实战案例：端到端数据分析

把前面所有内容串起来，模拟一个真实任务：**统计各年龄段孕妇的胎儿健康率，并找出高风险人群**。

```python
import pandas as pd

# 1. 读取数据
df = pd.read_excel('附件.xlsx', '男胎检测数据')

# 2. 初步探查
print(df.shape)         # (1082, 31)
print(df.info())        # 看缺失值和类型
print(df.describe())    # 数值列的统计摘要

# 3. 列筛选：只保留分析需要的列
cols = ['孕妇代码', '年龄', '身高', '体重', '孕妇BMI', '胎儿是否健康']
df = df[cols]

# 4. 缺失值处理
df = df.dropna(subset=['胎儿是否健康'])   # 标签缺失直接丢
df['体重'] = df['体重'].fillna(df['体重'].median())  # 体重用中位数填

# 5. 异常值处理（体重）
Q1, Q3 = df['体重'].quantile([0.25, 0.75])
IQR = Q3 - Q1
df = df[(df['体重'] >= Q1 - 1.5*IQR) & (df['体重'] <= Q3 + 1.5*IQR)]

# 6. 特征工程：新增「年龄段」列
df['年龄段'] = pd.cut(
    df['年龄'],
    bins=[0, 25, 30, 35, 100],
    labels=['≤25', '26-30', '31-35', '>35']
)

# 7. 把「胎儿是否健康」转成 0/1 方便计算
df['健康'] = (df['胎儿是否健康'] == '是').astype(int)

# 8. 分组聚合：各年龄段健康率
result = df.groupby('年龄段', observed=True).agg(
    样本数=('健康', 'count'),
    健康率=('健康', 'mean'),
    平均BMI=('孕妇BMI', 'mean'),
).reset_index()
result['健康率'] = (result['健康率'] * 100).round(2).astype(str) + '%'
print(result)

# 9. 找高风险人群（年龄 > 35 且 BMI > 28）
high_risk = df.query("年龄 > 35 and 孕妇BMI > 28")
print(f"高风险样本数：{len(high_risk)}")

# 10. 导出结果
with pd.ExcelWriter('健康分析报告.xlsx') as writer:
    df.to_excel(writer, sheet_name='清洗后数据', index=False)
    result.to_excel(writer, sheet_name='年龄段汇总', index=False)
    high_risk.to_excel(writer, sheet_name='高风险名单', index=False)
```

{%note info%}
**这个案例用到了哪些技巧？**

| 步骤 | 涉及知识点 |
|:--|:--|
| 1-2 | `read_excel` / `info` / `describe` |
| 3 | 列筛选 |
| 4 | `dropna` / `fillna` |
| 5 | 箱型图法去异常值 |
| 6 | `pd.cut` 连续值离散化（**特征工程常用招**） |
| 7 | 布尔转 0/1，方便后续 `mean` 直接得健康率 |
| 8 | `groupby` + `agg` + 多列聚合 |
| 9 | `query` 链式表达复杂条件 |
| 10 | `ExcelWriter` 多 Sheet 导出 |

实战中 90% 的 Pandas 工作就是这些操作的排列组合。
{%endnote%}

### 十、常用技巧速查

```python
# 拷贝：避免 SettingWithCopyWarning 警告
df_clean = df[df['年龄'] > 30].copy()   # 别忘了 .copy()

# 类型转换
df['年龄'] = df['年龄'].astype(int)
df['检测日期'] = pd.to_datetime(df['检测日期'])

# apply：对每行 / 每列施加自定义函数
df['BMI 分类'] = df['孕妇BMI'].apply(
    lambda x: '偏瘦' if x < 18.5 else '正常' if x < 24 else '偏胖'
)

# map：单列值映射
df['是否健康'] = df['胎儿是否健康'].map({'是': 1, '否': 0})

# 逐行 apply：axis=1
df['风险等级'] = df.apply(
    lambda row: '高' if row['年龄'] > 35 and row['孕妇BMI'] > 28 else '低',
    axis=1
)

# 链式调用：可读性 ↑↑
(df
    .query("年龄 > 30")
    .groupby('班级')['体重']
    .mean()
    .sort_values(ascending=False)
    .head(5)
)

# 查看每列缺失数
df.isnull().sum()

# 查看重复行数
df.duplicated().sum()

# 内存占用
df.memory_usage(deep=True)
```

{%note info%}
**新手最常见的 5 个坑**

1. **`SettingWithCopyWarning`**：切片后直接赋值会报警告 → 用 `.copy()` 显式拷贝，或用 `.loc[]` 赋值
2. **`iloc` 当 `loc` 用**：索引被重置过后很容易搞混 → 牢记「位置用 iloc，标签用 loc」
3. **忘记 `inplace=True` / 不接收返回值**：很多方法默认返回新对象，不修改原对象 → 要么接 `df = df.dropna()`，要么 `df.dropna(inplace=True)`
4. **groupby 后忘了重置索引**：`reset_index()` 把分组列从索引变回普通列，后续才能继续筛选
5. **`pd.cut` 分箱后 `groupby` 出现空组**：加上 `observed=True` 避免显示空分组
{%endnote%}

### 总结

| 任务类型 | 首选方法 |
|:--|:--|
| 取行 / 取列 | `loc`（标签）/ `iloc`（位置） |
| 条件筛选 | `df[df['col'] > x]` 或 `df.query()` |
| 排序 | `sort_values` / `nlargest` |
| 分组统计 | `groupby + agg` |
| 二维透视 | `pivot_table` |
| 表格拼接 | `concat`（同构）/ `merge`（异构） |
| 导出 | `to_excel(index=False)` / `to_csv` |
