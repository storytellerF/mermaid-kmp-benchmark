# 开发指南

## 构建与验证

环境要求见 [README 的本地运行说明](README.md#本地运行)。以下命令分步准备并验证基准测试。在 Windows 下将 `./gradlew` 替换为 `.\gradlew.bat`。

```sh
python prepare.py
./gradlew :bench:installDist :bench:test --console=plain
python run_benchmarks.py --profile smoke --prepared
python -m unittest discover -s tests
```

如果 Gradle Wrapper 丢失执行权限，在 Unix 上运行 `chmod +x gradlew`。`--prepared` 跳过源码准备与检查，仅用于已由 `prepare.py` 验证过的检出，脚本仍会运行 `:bench:installDist` 和预检。

`prepare.py` 在 `.upstream/` 获取固定修订版本的稀疏检出，核验 HEAD，并拒绝存在受跟踪文件修改的检出。仅使用发布构件且不记录源码提交的库（当前为 CMP）不执行 Git 拉取；源码依赖拉取失败仍中止运行。更换源码版本时，显式更新 `libraries.lock.json`，再使用新的干净检出；不得通过修改下载的实现来提高分数。

## 架构

Native、lugf 和 diagram 三个 Kotlin 上游实现分别在独立、包含 JVM 目标的 KMP 模块中编译。CMP 使用固定的 Maven Central 构件 `io.github.swithun-liu:mermaid-core:0.1.21`，Gradle 选择其 JVM 发布物 `mermaid-core-jvm-0.1.21.jar`；Rust KMP 使用 `io.github.storytellerf:mermaidffi-kmp:0.0.1-alpha5`，源码检出仅记录来源，不重新构建。`:bench:verifyPublishedArtifacts` 在编译和 installDist 之前，根据 `libraries.lock.json` 核验实际解析得到的 CMP、Rust KMP JVM JAR 坐标、版本和 SHA-256；不匹配会中止构建。CMP 的预期 SHA-256 来自 Maven Central 的 [Gradle 发布元数据](https://repo.maven.apache.org/maven2/io/github/swithun-liu/mermaid-core-jvm/0.1.21/mermaid-core-jvm-0.1.21.module)，并与实际下载的 JAR 核对。CMP 不再依赖 GitHub 源码检出，也不重新编译其实现。

2026-11-11 将 CMP 从源码快照 `3eaad1a383e3542750b49e8870d9648b7dbdbac8` 改为发布物 0.1.21，原因是原 GitHub 仓库及固定提交无法公开访问。发布物未提供可核实的 Git 提交映射，不声称与旧快照等价。报告从本次运行的锁定元数据读取版本；不得把旧快照结果当作 0.1.21 的结果。

`bench` 管理 Kotlin 适配层和 Java JMH 入口；使用 Java 是为了 JMH 注解处理器，与并发无关。基准测试不使用自定义计时循环。源码资源加载和结构预检在 trial setup 中执行，不计入测量。引擎会复用；每次操作重新解析源码，测试工具不提供预生成场景或输出缓存。库自身的内部行为予以保留。

`diagram` 将 core 和 parser 源码合并，使适配层能够使用其词法分析器。Native 合并四个纯模块，补充必需的 clock actual 和上游生成的版本常量。本测试语料不使用该版本常量。有意不应用上游平台或构建插件，因此无需 Android SDK 或 Apple 工具链。源码保持不变。

源码模块依赖使用 Kotlin 2.3.21、serialization JSON 1.10.0 和 coroutines 1.11.0。这些是本基准测试的工具链选择，不代表上游发布版本的依赖。CMP 由发布元数据引入 kaml 0.104.0、datetime 0.7.1 等运行时依赖；共享依赖由当前 Gradle 依赖图解析。

## 语料与验证

三份 `.mmd` 文件从参考项目的 `test-data/` 原样复制。每次运行保存其 SHA-256，具体参考修订版本记录在 `test-data/provenance.json` 中。预期节点／边数量：简单图 4/3，复杂图 11/13；时序图参与者／消息数量为 3/8。Native 和 lugf 的 SVG 用例同时验证解析器结构。Rust KMP 只公开端到端 SVG 操作：setup 将 SVG 解析为 XML，要求包含图形元素和预期标签（忽略空白，使换行的 tspan 仍然有效），但无法检查 AST。计时操作调用公开 KMP 门面，包含 JNI、原生渲染和返回字符串转换。原生库加载不计入测量。CMP 只验证场景生成成功、输出非空且尺寸为正。Diagram 拒绝词法错误和 ERROR 诊断，并验证 IR 数量。每个 JMH fork 内的 setup 都会再次验证各测量单元。

验证范围有意保持有限：它不能证明标签保真度、子图几何、布局质量或像素一致性。SVG 样本会保留供审查。预检先重复调用，再改动源码，然后恢复原始源码；结构数量可以发现累积问题，但不能证明一般情况下的缓存失效行为。Rust KMP 还会根据修改后的输入，检查简单图中改动的节点标签。

## 测量与报告

标准配置使用 2 个 fork、5 次预热和 8 次测量，每次 1 秒；使用 1 个线程、512 MiB 初始堆、1 GiB 最大堆、JMH 1.37 及其 GC profiler。冒烟配置使用 1 个 fork、2 次预热和 3 次测量，每次 1 秒，结果应标为探索性数据。需要更可靠的比较时，应在空闲机器上使用一致的电源设置运行。

每个通过预检的测量单元使用独立的 JMH 进程、JSON 和日志，超时为 300 秒。报告展示预检和测量失败的诊断，汇总仅包含本次调用中成功完成的测量。每个测量阶段都有独立的结果矩阵和图表组。JMH 报告平均耗时及 99.9% 置信区间。原始 JSON 中的 JVM 分配指标不包含 Rust 原生堆分配。

在仓库根目录运行 `python generate_report.py` 可使用 `report-template.html` 重新生成 `report.html`。保留同一次运行的 `results/jmh.json`、`results/environment.json` 和 `results/preflight.json`，其中至少需要一条 JMH 测量结果。模板的视觉样式改编自 mermaid-rust-benchmark，图表使用 CDN 提供的 Chart.js 4。页面通过 CSS 的 `prefers-color-scheme` 跟随系统；图表从相同的 CSS 变量读取文字、网格和提示框颜色，在系统主题变化、页面重新显示及恢复可见时重绘，保留测量数据与图表语义颜色。`tests` 覆盖阶段分离、缺失测量值、安全渲染数据和失败行处理；`:bench:test` 覆盖 SVG 验证。

生成的 `report.html`、`results/`（含原始 JSON、环境记录、日志和 SVG 样本）、`_site/` 以及临时源码比较证据均被忽略。不得提交基准测试输出或机器专用的结果快照。只提交输入、元数据、代码和报告模板。CI 自行生成报告并通过 Pages 发布，不将产物提交回 Git。

## CI

[Pages 工作流](.github/workflows/deploy-pages.yml) 在 `main` 分支上涉及配置路径的推送和手动触发时执行标准基准测试，再由 `deploy` 作业自动部署。仅修改 `tests/**` 会运行验证，跳过完整测量和部署。Pages 包含用作 `index.html` 的报告、整个 `results/` 目录、`libraries.lock.json` 和 `discovery.json`。Pages 并发使用 `pages` 组，并启用 `cancel-in-progress`。在仓库设置中选择通过 GitHub Actions 启用 Pages。

[验证工作流](.github/workflows/verify-pr.yml) 在面向 `main` 的 PR 和每次 `main` 推送上以只读权限执行 Python 单元测试、JMH 冒烟流程（含构建和发布构件校验）及 JVM 测试。两个入口使用[同一份构建定义](.github/workflows/benchmark.yml)。只有 main 推送写入 Gradle 缓存，其他运行只读恢复。验证工作流跳过 Pages 产物上传和部署。不同硬件上的运行不能合并成同一个排名，本地和 CI 的测量各自记录其运行环境。

## 来源与许可

上游代码通过获取方式使用，而非随仓库内置，仍遵循各自的 MIT/Apache-2.0 许可证。参阅固定提交中的上游 LICENSE/NOTICE。语料来源为参考仓库；这里不表示对上游内容整体重新授权。

## 报告主题回归验证

可选的浏览器测试需要 Playwright Python 包和 Chromium；不具备 Playwright 时，普通单元测试会明确跳过浏览器用例：

```sh
python -m pip install playwright
python -m playwright install chromium
python -m unittest discover -s tests
```

测试优先使用已安装的 Google Chrome，否则使用 Playwright Chromium。覆盖首次 light/dark、打开期间双向切换、返回与重新加载、图表数据和语义颜色保持不变，以及 CDN 失败时仍可读取表格与诊断。测试通过 Chart.js 的 afterRender 等待初始绘制完成，在主题切换后核对原生 Canvas fillText 实际使用的标题颜色，避免仅检查 options 而漏报未重绘。文字对比度从实际元素 computed style 及逐层合成的有效背景计算，包含置信区间、缺失结果、徽章、链接 hover/focus 和诊断；页头检查实际渐变端点及透明元数据背景。辅助程序对不支持的背景类型明确失败，不将变量配色等同于实际元素配色。另有 pageshow 和恢复可见的合成事件隔离测试；这些测试不证明真实 bfcache 恢复。浏览器需要网络加载报告使用的 Chart.js CDN；网络受限时应如实报告未完成图表验证。主题测试夹具仅用于行为断言，不作为基准测量发布。真实视觉验证应从已有 JMH `results/` 重新生成报告，分别查看表格、图表、诊断和窄屏布局，不提交输出文件。
