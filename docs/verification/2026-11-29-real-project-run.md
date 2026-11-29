# 真机验证记录：用真实 ArcGIS Pro 工程跑一遍

日期：2026-11-29　执行人：Wang Han（wanghan7355608）

## 为什么要做这次验证

单元测试用 Fake 对象模拟 arcpy，能证明逻辑正确，但证明不了“这个东西在真 ArcGIS Pro 里能用”。这份记录是**在真实工程上跑出来的结果**，任何人都可以按下面的命令复现。

## 环境

| 项 | 值 |
|---|---|
| ArcGIS Pro | 3.6（3.6.59527），安装于 `D:\ArcGIS Pro\` |
| arcpy | 3.6，许可级别 **ArcInfo** |
| Python | `D:\ArcGIS Pro\bin\Python\envs\arcgispro-py3\python.exe`（3.13.7） |
| Guardian | 0.3.0（仓库当前 main） |
| 被测工程 | 本机真实的 `MyProject4.aprx`（3 图层：建筑物多面体 + 天地图矢量底图 ×2） |

## 实验设计

1. **基线**：直接审计原始工程，得到 Before 报告。
2. **制造故障**：把工程复制到临时目录，把它的 `MyProject4.gdb`（唯一本地数据源）改名，模拟“交付时数据源丢失”。
3. **复检**：对断源副本再审计一次，并用 Before 报告作为 baseline 做差分。
4. 原始工程全程只读，不修改（验证后 `MyProject4.gdb` 仍在，`.aprx` 修改时间仍是 2026-11-18）。

## 结果

| 指标 | Before（数据完好） | After（数据源缺失） | 变化 |
|---|---|---|---|
| 健康分 | **82** | **26** | **−56** |
| 等级 | B | **F** | 降 4 级 |
| 错误 | 0 | **2** | +2 |
| 警告 | 3 | 4 | +1 |
| 退出码 | 0 | **1**（`--fail-on error` 生效） | — |

**识别出的两类错误**（都指向同一图层「建筑物多面体」）：

- `BROKEN_LAYER`：ArcGIS Pro 自己报告该图层已损坏
- `MISSING_DATA_SOURCE`：arcpy 无法解析数据源路径

**差分输出**（`delta` 字段）：新增 4 条（含 2 条错误）、消解 1 条、未变 3 条、`health_score_change = -56`。

## 复现命令

```powershell
$proPy = 'D:\ArcGIS Pro\bin\Python\envs\arcgispro-py3\python.exe'
cd plugins\arcgis-pro-guardian\scripts

# 1) 基线
& $proPy arcgis_project_audit.py --project <你的工程>.aprx --format json --output before.json

# 2) 复制工程并断开数据源（示例：把 .gdb 改名）
# 3) 复检并与基线对比
& $proPy arcgis_project_audit.py --project <副本>.aprx --format json `
    --output after.json --baseline before.json --fail-on error

# 4) 出可读报告
& $proPy arcgis_project_audit.py --project <副本>.aprx --format html --output report.html
```

## 结论与边界

**能证明的**：工具在真实 ArcGIS Pro + 真实工程 + 真实 arcpy 上可运行；断源这类交付事故能被稳定识别；分数与等级随故障单调下降；`--fail-on` 退出码可用于 CI 拦截。

**不能证明的**：这次只测了 1 个工程、3 个图层、1 类故障（断源）。空间参考漂移、坐标系不一致、路径可移植性等检查项当前只有单元测试覆盖，没有真机样本。
