

- 导入模块：import matplotlib.pyplot as plt
- 定义图像窗口：plt.figure()
- 画图：plt.plot(x, y)
- 定义坐标轴范围：plt.xlim()/plt.ylim()
- 定义坐标轴名称：plt.xlabel()/plt.ylabel()
- 定义坐标轴刻度及名称：plt.xticks()/plt.yticks()
- 设置图像边框颜色：ax = plt.gca() ax.spines[].set_color()
- 调整刻度位置：ax.xaxis.set_ticks_position()/ax.yaxis.set_ticks_position()
- 调整边框（坐标轴）位置：ax.spines[].set_position()


这份 **Matplotlib** 讲义的内容非常系统，涵盖了从基础画图、坐标轴精细控制，到多图布局与 3D 可视化的完整链路。

针对这份讲义，我为你整理了一份 **核心知识结构与关键代码 API 提炼**，帮助你快速掌握要点：

## 一、 基础绘图与坐标轴控制（Spines 机制）

### 1. 核心流程

1. **创建画布与绘制**：`plt.figure(figsize=(w, h))` $\rightarrow$ `plt.plot(x, y)`
    
2. **设置范围与标签**：`plt.xlim()` / `plt.ylim()`，`plt.xlabel()` / `plt.ylabel()`
    
3. **刻度与 LaTeX 渲染**：`plt.xticks()` / `plt.yticks()` 支持使用 `r'$...$'` 进行 MathText 渲染。
    

### 2. 十字坐标轴对齐（经典 GCA 操作）

讲义中的核心技巧是通过控制 **轴脊（Spines）** 将原点对齐到 $(0,0)$：

Python

```
ax = plt.gca()  # 获取当前坐标轴 (Get Current Axes)
ax.spines['top'].set_color('none')    # 隐藏顶边框
ax.spines['right'].set_color('none')  # 隐藏右边框
ax.spines['bottom'].set_position(('data', 0))  # 下边框移动到 y=0 位置
ax.spines['left'].set_position(('data', 0))    # 左边框移动到 x=0 位置
```

## 二、 图例与精准标注 (Legend & Annotations)

### 1. 图例句柄小坑点

- ❌ **错误**：`l1 = plt.plot(...); plt.legend(handles=[l1])`
    
- ✅ **正确**：`l1, = plt.plot(...)`
    
    > **注意**：`plt.plot()` 返回的是一个包含 `Line2D` 对象的**列表**，因此接收变量时必须加逗号 `,` 进行解包，才能作为 `handles` 传入 `plt.legend()`。
    

### 2. 标注函数对比

|**函数**|**使用场景**|**核心参数**|
|---|---|---|
|**`plt.annotate()`**|带箭头的点标注|`xy`（目标点）、`xytext`（文本位置）、`arrowprops=dict(...)`（箭头样式）。|
|**`plt.text()`**|任意位置文本写入 / 柱状图数据标签|`x, y, string`，`ha='center'`（水平对齐），`va='bottom'`（垂直对齐）。|

## 三、 5 大高频图表类型

|**图表类型**|**API 函数**|**关键参数/逻辑**|
|---|---|---|
|**散点图**|`plt.scatter(X, Y)`|`s`（点大小）、`c`（颜色映射映射数组）、`alpha`（透明度）。|
|**柱状图**|`plt.bar(X, Y)`|结合 `zip(X, Y)` 循环，配合 `plt.text()` 动态打上数值标签（如练习二）。|
|**等高线图**|`plt.contourf()` / `plt.contour()`|`contourf` 画填充颜色，`contour` 画等高线，`plt.clabel()` 添加数值标注。|
|**矩阵热力图**|`plt.imshow(a)`|`cmap`（颜色板，如 `'RdBu'`）、`origin='lower'`、`plt.colorbar()`。|
|**3D 曲面图**|`ax.plot_surface(X, Y, Z)`<br><br>[cite: 3]|需要先用 `np.meshgrid(x, y)` 生成网格[cite: 3]。|

## 四、 多图布局与高级组合

1. **均匀子图**：`plt.subplot(2, 2, 1)` 或简写 `plt.subplot(221)`。
    
2. **非均匀切分 (`GridSpec`)**：
    
    Python
    
    ```
    import matplotlib.gridspec as gridspec
    gs = gridspec.GridSpec(2, 2)[cite: 3]
    ax1 = plt.subplot(gs[0, 0])  # 第0行第0列[cite: 3]
    ax3 = plt.subplot(gs[1, :])  # 第1行全贯通（跨列）[cite: 3]
    ```
    
1. **图中图 (Inset Plot)**：`fig.add_axes([left, bottom, width, height])`，参数为 `0~1` 之间的相对比例坐标。
    
2. **双 Y 轴 (Dual Axis)**：`ax2 = ax1.twinx()`，实现共享 X 轴、独立的左右双 Y 轴。
    

## 五、 3D 作图与平面投影

1. **创建 3D 坐标系**：
    
    Python
    
    ```
    from mpl_toolkits.mplot3d import Axes3D[cite: 3]
    ax = Axes3D(fig)  # 或 fig.add_subplot(111, projection='3d')[cite: 3]
    ```
    
2. **等高线投影**：
    
    Python
    
    ```
    ax.contourf(X, Y, Z, zdir='z', offset=-1, cmap=...)  # 向 z=-1 平面做填充投影[cite: 3]
    ax.contourf(X, Y, Z, zdir='x', offset=-4, cmap=...)  # 向 x=-4 平面做填充投影[cite: 3]
    ```
    

你想先针对里面的某一个练习（比如 **练习二的豆瓣评分柱状图** 或 **练习四的 3D 投影**）动手写一遍代码，还是有哪一部分 API 的细节需要深入推演？














