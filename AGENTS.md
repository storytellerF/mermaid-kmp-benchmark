# 仓库工作指引

- 保持测量阶段的边界：解析、场景生成和端到端 SVG 生成绝不能放在同一个速度排名中。
- 在 libraries.lock.json 中固定不可变的上游修订版本。不要修改 `.upstream` 中的实现。
- 结构检查失败的项目不计入耗时，并保留诊断信息。
- 用户说明以 [README.md](README.md) 为准。构建、测量及报告实现见 [DEVELOPMENT.md](DEVELOPMENT.md)。
- report.html 由 report-template.html 和 generate_report.py 生成；测量值只能来自 JMH，不能使用编造的占位数据。
- 按[构建与验证](DEVELOPMENT.md#构建与验证)验证改动。构建变更运行 `:bench:installDist`，适配层变更运行预检和相关 JMH 冒烟测量单元，报告生成变更运行 `python -m unittest discover -s tests`。
- 不得提交 `report.html`、`results/`、`_site/` 或生成的比较证据。[CI](DEVELOPMENT.md#ci) 负责生成并发布 Pages 报告。
