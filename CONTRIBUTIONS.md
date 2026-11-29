# 贡献说明与 AI 使用范围

> 这份文件回答一个问题：这个项目里，哪些是我做的，哪些是 AI 辅助的。

## 项目定位

在交付 ArcGIS Pro 工程之前，先跑一遍只读体检：找出断掉的数据源、写死的绝对路径、未知或漂移的空间参考，并给出一份可存档的报告。

## 仓库里可复核的事实

- 提交：12 次，起点 2026-09-19；有 2 条提交信息明确提到 AI 工具
- 代码：`guardian_core.py` 845 行、ArcGIS 工具 `arcgis_project_audit.py` 119 行、复现脚本 210 行
- 测试：28 项全过（75 处断言），用 Fake 类模拟 arcpy 对象，覆盖策略门禁、路径判定、指纹去重等
- 真机验证：2026-11-29 在真实 ArcGIS Pro 3.6（ArcInfo 许可）上跑通，断源工程健康分 82 → 26，识别出 `BROKEN_LAYER` 与 `MISSING_DATA_SOURCE`，见 `docs/verification/2026-11-29-real-project-run.md`
- 演示材料：66 秒演示视频、三分钟演讲稿、Q&A 稿、改造前后对比报告

## 我负责的部分

**（以下为待确认项，请按实际情况修改；不实的地方宁可删掉，也不要留着）**

- 问题定义：从“工程交付后才发现断源”这个真实痛点出发，而不是先有工具再找场景
- 检查项取舍：决定查断源、绝对路径、空间参考三类，而不是把所有 arcpy 能力都包一遍
- 策略与门禁设计：允许根目录、`fail_on` 阈值、严格模式怎么用
- 验收与真机验证：亲自在真实工程上跑，并判断结果是否可信

## AI 辅助的部分

- 代码与测试初稿：由 Claude Code 生成，经人工审阅与调整
- 文档、演讲稿与演示脚本初稿：AI 起草，人工定稿
- 2026-11-29 维护与真机验证记录：许可证修正、真机跑通与记录撰写，由 AI 助手完成

## 怎么复核

```powershell
python -m unittest discover -s tests -v      # 28 项
python -m py_compile plugins/arcgis-pro-guardian/scripts/*.py

# 真机（需 ArcGIS Pro 自带 python）
& 'D:\ArcGIS Pro\bin\Python\envs\arcgispro-py3\python.exe' `
  plugins\arcgis-pro-guardian\scripts\arcgis_project_audit.py `
  --project <工程>.aprx --format json --output report.json --fail-on error
```

详细实验设计与结果见 `docs/verification/2026-11-29-real-project-run.md`。


---

**确认记录**：本文件由本人（Wang Han）于 2026-11-29 核对并确认；如后续情况有变，以仓库当前内容与提交历史为准。
