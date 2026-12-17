# 财税管家社区版

这份独立的源码快照基于 [TencentCloud/Octop](https://github.com/TencentCloud/Octop)。它包含本地服务、管理界面和桌面端源码，供开发者自行构建、配置模型及编写专家技能。

## 范围

- 默认使用本地账号。社区版不提供托管账号、在线模型额度、企业专家库、客户资料、部署配置或商业安装包。
- 代码中的 `kxcz`、`octop` 和 `OCTOP_*` 是兼容命令、模块名与环境变量。请使用独立数据目录，避免连接其他安装实例。
- 模型调用由使用者配置的服务商提供。请先用模拟资料验证，不要在公开 Issue 或代码中提交密钥、账册和个人信息。
- 保留了模型重试、流式中断保护、重复工具结果压缩和限额查询的实现。限额查询需要独立部署的账号服务和专用凭证。可选的飞猪连接器需要自行设置 `OCTOP_FLIGGY_SIGNING_SECRET`。

## Windows 本地运行

准备 Python 3.12、uv、Node.js 22 和 npm。在仓库根目录打开 PowerShell，构建 Web 界面并运行服务。

```powershell
uv sync --frozen
npm.cmd ci --prefix dashboard
npm.cmd --prefix dashboard run build
$env:OCTOP_HOME = Join-Path $env:LOCALAPPDATA 'CaishuiCommunity\data'
$env:OCTOP_WORKSPACES_DIR = Join-Path $env:LOCALAPPDATA 'CaishuiCommunity\workspaces'
$env:OCTOP_BIND_HOST = '127.0.0.1'
uv run --frozen kxcz run --port 8098
```

访问 [本机工作台](http://127.0.0.1:8098)，按页面提示创建管理员并配置自己的模型。若首次启动要求验证，请从本机启动日志获取提示。仅供本机开发使用。停止服务可在当前终端按 Ctrl+C。

## 离线验证

```powershell
uv run --frozen pytest tests -q
uv run --frozen python scripts/windows/benchmark_subagent_parallel.py
```

上述脚本使用模拟子任务比较串行和并行调度。实际速度取决于模型、网络、输入长度和工具耗时。

## 许可与来源

保留上游 [MIT 许可证](LICENSE) 和随附组件的许可声明。此仓库单独维护，不包含原开发仓库的提交历史。
