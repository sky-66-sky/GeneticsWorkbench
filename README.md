# 遗传学计算与可视化工作台

一款面向遗传学课程的 Windows 离线工具。可以用它比较杂交方案、观察染色体分离、绘制系谱，或模拟小种群中等位基因频率的变化。

**[下载 Windows x64 便携版](https://github.com/sky-66-sky/GeneticsWorkbench/releases/latest)** · [全部版本](https://github.com/sky-66-sky/GeneticsWorkbench/releases) · [反馈问题](https://github.com/sky-66-sky/GeneticsWorkbench/issues)

## 下载与启动

1. 打开发行页，在 **Assets** 下选择文件名含有 `Windows-x64.zip` 的程序压缩包。需要校验时，一并下载后缀为 `.zip.sha256` 的文件。
2. 右键点击 ZIP，选择「全部解压」。保留解压目录中的 DLL 文件及子文件夹。
3. 双击 **GeneticsWorkbench.exe**。无需另装 Python 或配置开发环境。详细操作见同目录的 `使用说明.txt`，可用记事本打开。

> 本仓库仅提供软件发布说明。GitHub 自动生成的 **Source code (zip)** 和 **Source code (tar.gz)** 只包含仓库文档，不含工作台程序。

## 第一次使用

打开「杂交与连锁」，保留默认的 A、B、C 三个位点，点击「计算理论结果」。可以选中一行后代，点击「选中后代 → 系谱示例」，查看双亲和后代的基因型。此操作会替换当前系谱，已有数据请先保存。

如需留档，在「首页 / 项目」新建或打开项目。点击「保存本次分析」保存最近一次计算。要保留可复用的杂交方案或系谱，请在相应页面单独保存快照。

| 模块 | 可以做什么 |
| --- | --- |
| 首页 / 项目 | 管理项目、查看分析历史、恢复共享数据 |
| 杂交与连锁 | 计算后代概率、模拟杂交、设置多等位和性染色体连锁、分析三点测交 |
| 染色体行为 | 观察减数分裂中的染色体分离与交换 |
| 分子遗传 | 读取序列、查看反向互补链与翻译结果、比较序列差异 |
| 系谱 | 编辑家系、检查遗传模型、查看可行基因型和条件概率 |
| 群体遗传 | 统计基因型与等位基因频率、进行 HWE 检验、模拟遗传漂变 |

## 校验下载文件（可选）

将同一版本的 ZIP 和 SHA-256 文件放到一个空文件夹。在该文件夹内打开 PowerShell，复制以下命令运行。显示 `True` 表示下载文件与校验值一致。若显示 `False`，请检查版本或重新下载。

```powershell
$zip = Get-ChildItem -File -Filter '*Windows-x64.zip'
$expected = ((Get-Content -LiteralPath ($zip.FullName + '.sha256') -Raw).Trim() -split '\s+')[0]
(Get-FileHash -LiteralPath $zip.FullName -Algorithm SHA256).Hash -eq $expected
```

## 使用范围与第三方组件

工作台使用简化的遗传模型，供课程演示与学习使用，不能用于临床诊断。反馈问题时请说明版本、操作步骤和预期结果，避免上传真实个人或家系信息。

第三方依赖和许可正文见发行包中的 `第三方依赖.txt` 和 `licenses` 文件夹。工作台动态加载 Qt、PySide6 和 Shiboken6。相关 LGPL 组件可依许可条款修改、替换为兼容版本，并可为调试这些修改进行逆向工程。

对应版本的第三方源码可从 Qt 官方站点获取：[Qt 6.12.0](https://download.qt.io/archive/qt/6.12/6.12.0/)（选择 `single/` 或 `submodules/`）和 [PySide6 / Shiboken6 6.12.0](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.12.0-src/)。
