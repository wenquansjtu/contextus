![Homebrew Formula Version](https://img.shields.io/homebrew/v/contextus?style=flat-square&color=green)
![PyPI - Version](https://img.shields.io/pypi/v/contextus?style=flat-square&color=green)
![GitHub Release](https://img.shields.io/github/v/release/pathintegral-institute/contextus.sh?style=flat-square&color=green)
![GitHub License](https://img.shields.io/github/license/pathintegral-institute/contextus.sh?style=flat-square&color=orange)
![GitHub contributors](https://img.shields.io/github/contributors/pathintegral-institute/contextus.sh?style=flat-square&color=blue)
![PyPI - Downloads](https://img.shields.io/pypi/dm/contextus?style=flat-square&color=yellow)
![GitHub commit activity](https://img.shields.io/github/commit-activity/m/pathintegral-institute/contextus.sh?style=flat-square&color=red)

[English](README.md) | 简体中文

![contextus.sh](https://socialify.git.ci/pathintegral-institute/contextus.sh/image?custom_description=MCP%E5%91%BD%E4%BB%A4%E8%A1%8C%E7%AE%A1%E5%AE%B6%E3%80%82%E4%B8%80%E7%AB%99%E5%BC%8F%E8%A7%A3%E5%86%B3MCP%E6%9C%8D%E5%8A%A1%E7%9A%84%E6%90%9C%E7%B4%A2%EF%BC%8C%E5%AE%89%E8%A3%85%EF%BC%8C%E9%85%8D%E7%BD%AE%E3%80%82%E8%B7%AF%E7%94%B1%EF%BC%8C%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6%EF%BC%8C%E8%BF%9C%E7%A8%8B%E5%85%B1%E4%BA%AB%EF%BC%8C%E8%AE%BF%E9%97%AE%E7%9B%91%E6%8E%A7%E7%AD%89%E3%80%82&description=1&font=Inter&forks=1&issues=1&language=1&name=1&owner=1&pattern=Floating%20Cogs&pulls=1&stargazers=1&theme=Auto)

```
开源。永远免费。
由 Path Integral Institute 用 ❤️ 构建
```

# 🌟 Contextus - 模型上下文协议管理器

Contextus 是一个开源服务和 CLI 包管理工具，用于管理 MCP 服务器。它简化了跨各种支持的客户端管理服务器配置，允许将服务器分组到配置文件中，通过注册表帮助发现新服务器，并包含一个强大的路由器，可以在单个端点后面聚合多个 MCP 服务器并共享会话。

![Contextus 演示](.github/readme/demo.gif)

## 🤝 社区贡献

> 💡 **发展 MCP 生态系统！** 我们欢迎对我们的 [MCP 注册表](mcp-registry/README.md) 做出贡献。添加您自己的服务器，改进文档，或建议功能。开源因社区参与而蓬勃发展！

## 🚀 快速安装

### 推荐：

```bash
curl -sSL https://contextus.sh/install | bash
```

或选择[其他安装方法](#-其他安装方法)，如 `brew`、`pipx`、`uv` 等。

## 🔎 概述

Contextus 简化了模型上下文协议服务器及其在不同应用程序（客户端）中的配置的安装、配置和管理。主要功能包括：

- ✨ 轻松为支持的客户端添加和删除 MCP 服务器配置。
- 📋 使用配置文件进行集中管理：将服务器配置分组在一起，并轻松地将它们添加/删除到客户端。
- 🔍 通过中央注册表发现可用的 MCP 服务器。
- 🔌 Contextus 路由器，用于在单个端点后面聚合多个 MCP 服务器并共享会话。
- 💻 用于所有管理任务的命令行界面 (CLI)。

有关更多功能（如共享服务器会话和 Contextus 路由器）的信息，请参阅[高级功能](docs/advanced_features.md)。

## 🖥️ 支持的 MCP 客户端

Contextus 将支持为以下客户端管理 MCP 服务器：

- 🤖 Claude Desktop (Anthropic)
- ⌨️ Cursor
- 🏄 Windsurf
- 🧩 Vscode
- 📝 Cline
- ➡️ Continue
- 🦢 Goose
- 🔥 5ire
- 🦘 Roo Code
- ✨ 更多客户端即将推出...

## 🔥 命令行界面 (CLI)

Contextus 提供了一个使用 Python 的 Click 框架构建的综合 CLI。命令通常在当前**活动客户端**上操作。您可以使用 `contextus client` 查看/设置活动客户端。许多命令还支持范围修饰符，如 `@CLIENT_NAME/SERVER_NAME` 或 `%PROFILE_NAME/SERVER_NAME`，以直接针对特定客户端或配置文件。

以下是可用的命令，按功能分组：

### ℹ️ 常规

```bash
contextus --help          # 显示帮助信息和可用命令
contextus --version       # 显示 Contextus 的当前版本
```

### 🖥️ 客户端管理 (`client`)

```bash
contextus client ls        # 列出所有支持的 MCP 客户端，检测已安装的客户端，并显示活动客户端
contextus client edit      # 在外部编辑器中打开活动客户端的 MCP 配置文件
```

### 🌐 服务器管理 (`server`)

这些命令在活动客户端上操作，除非提供特定范围（`@CLIENT` 或 `%PROFILE`）。

```bash
# 🔍 搜索和添加
contextus search [QUERY]       # 在 MCP 注册表中搜索可用服务器
contextus add SERVER_URL       # 添加 MCP 服务器配置（从 URL 或注册表名称）
contextus add SERVER_URL --alias ALIAS # 使用自定义别名添加

# 🛠️ 添加自定义服务器
contextus import stdio SERVER_NAME --command COMMAND --args ARGS --env ENV # 向客户端添加 stdio MCP 服务器
contextus import remote SERVER_NAME --url URL # 向客户端添加远程 MCP 服务器
contextus import interact # 通过交互式配置添加服务器

# 📋 列出和删除
contextus ls                   # 列出活动客户端/配置文件的服务器配置
contextus rm SERVER_NAME       # 删除服务器配置

# 🔄 修改和组织
contextus cp SOURCE TARGET     # 复制服务器配置（例如，@client1/serverA %profileB）
contextus mv SOURCE TARGET     # 移动服务器配置（例如，%profileA/serverX @client2）

# 📦 暂存（临时禁用/启用）
contextus stash SERVER_NAME    # 临时禁用/存储服务器配置
contextus pop [SERVER_NAME]    # 恢复最后暂存的服务器，或按名称恢复特定服务器
```

### 📂 配置文件管理 (`profile`)

配置文件是服务器配置的命名集合。它们允许您轻松地在不同的 MCP 服务器集合之间切换。例如，您可能有一个 `work` 配置文件和一个 `personal` 配置文件，每个都包含不同的服务器。或者您可能有一个 `production` 配置文件和一个 `development` 配置文件，每个都包含相同服务器的不同配置。

当前*活动*配置文件的服务器通常由 Contextus 路由器等功能使用。使用 `contextus target set %profile_name` 设置活动配置文件。

```bash
# 🔄 配置文件生命周期
contextus profile ls              # 列出所有可用的 Contextus 配置文件
contextus profile add PROFILE_NAME  # 添加一个新的空配置文件
contextus profile rm PROFILE_NAME   # 删除配置文件（不删除其中的服务器）
contextus profile rename OLD_NAME NEW_NAME # 重命名配置文件
contextus add %profile_name    # 将配置文件添加到活动客户端
```

### 🔌 路由器管理 (`router`)

Contextus 路由器作为后台守护进程运行，充当稳定的端点（例如，`http://localhost:6276`），根据当前**活动配置文件**智能地将传入的 MCP 请求路由到适当的服务器。

这允许您更改底层服务器（通过使用 `contextus target set %profile_name` 切换配置文件），而无需重新配置客户端应用程序。它们始终可以指向 Contextus 路由器的地址。

路由器还维护与 MCP 服务器的持久连接，使多个客户端能够共享这些服务器会话。这消除了为每个客户端启动单独服务器实例的需要，显著减少了资源使用和启动时间。在[高级功能](docs/advanced_features.md)中了解更多关于这些高级功能的信息。

有关路由器实现和命名空间的更多技术细节，请参阅 [`docs/router_tech_design.md`](docs/router_tech_design.md)。

路由器可以通过 `contextus router share` 在公共网络中共享。请注意，共享链接将暴露给公众，确保生成的密钥是安全的，并且只与受信任的用户共享。有关其工作原理的更多详细信息，请参阅 [Contextus 路由器共享](docs/router_share.md)。

```bash
contextus router status                # 检查路由器守护进程是否正在运行
contextus router on                    # 启动 MCP 路由器守护进程
contextus router off                   # 停止 MCP 路由器守护进程
contextus router set --host HOST --port PORT --address ADDRESS  # 设置 MCP 路由器守护进程的主机端口和远程共享地址
contextus router share                 # 将路由器共享给公众
contextus router unshare               # 取消共享路由器
```

### 🛠️ 实用程序 (`util`)

```bash
contextus config clear-cache          # 清除 Contextus 的注册表缓存。缓存默认每 1 小时刷新一次。
contextus inspector                   # 启动 Contextus 检查器 UI 来检查服务器配置
```

### 📚 注册表

MCP 注册表是可使用 Contextus 安装的可用 MCP 服务器的中央存储库。注册表位于 [contextus.sh/registry](https://contextus.sh/registry)。

## 🗺️ 路线图

- [x] 登陆页面设置 (`contextus.sh`)
- [x] 核心 CLI 基础 (Click)
- [x] 客户端检测和管理 (`contextus client`)
- [x] 基本服务器管理 (`contextus add`、`contextus ls`、`contextus rm`)
- [x] 注册表集成 (`contextus search`，按名称添加)
- [x] 路由器功能 (`contextus router`)
- [x] MCP 配置文件 (`contextus profile`)
- [x] 服务器复制/移动 (`contextus cp`、`contextus mv`)
- [x] 服务器暂存 (`contextus stash`、`contextus pop`)
- [x] 路由器远程共享 (`contextus router share`) 远程访问本地路由器和 mcp 服务器
- [ ] Contextus 路由器的 MCP 服务器访问监控（仅本地，绝对没有数据离开本地机器）
- [ ] 通过 STDIO 的 Contextus 路由器（具有配置文件和监控的相同强大功能集，但单客户端/租户）
- [ ] Contextus 路由器的 MCP 服务器（实验性，允许 MCP 客户端动态切换配置文件，从注册表建议新的 MCP 服务器等）
- [ ] 额外的客户端支持


## 📦 其他安装方法

### 🍺 Homebrew

```bash
brew install contextus
```

### 📦 pipx（推荐用于 Python 工具）

```bash
pipx install contextus
```

### 🪄 uv tool

```bash
uv tool install contextus
```

## 更多安装方法

### 🐍 pip

```bash
pip install contextus
```

### 🧰 X-CMD

如果您是 [x-cmd](https://x-cmd.com) 的用户，您可以运行：

```sh
x install contextus.sh
```


## 👨‍💻 开发

此存储库包含 MCP 管理器的 CLI 和服务组件，使用 Python 和 Click 构建，遵循现代包开发实践。

### 📋 开发要求

- 🐍 Python 3.10+
- 🚀 uv（用于虚拟环境和依赖管理）
- 🖱️ Click 框架用于 CLI
- ✨ Rich 用于增强控制台输出
- 🌐 Requests 用于 API 交互

### 📁 项目结构

项目遵循现代基于 src 的布局：

```
contextus.sh/
├── src/             # 源包目录
│   └── contextus/        # 主包代码
├── tests/           # 测试目录
├── test_cli.py      # 开发 CLI 运行器
├── pyproject.toml   # 项目配置
├── pages/           # 网站内容
│   └── registry/    # 注册表网站
├── mcp-registry/    # MCP 注册表数据
└── README.md        # 文档
```

### 🚀 开发设置

1. 克隆存储库
   ```
   git clone https://github.com/pathintegral-institute/contextus.sh.git
   cd contextus.sh
   ```

2. 使用 uv 设置虚拟环境
   ```
   uv venv --seed
   source .venv/bin/activate  # 在 Unix/Mac 上
   ```

3. 以开发模式安装依赖项
   ```
   uv pip install -e .
   ```

4. 在开发期间直接运行 CLI
   ```
   # 使用已安装的包
   contextus --help

   # 或使用开发脚本
   ./test_cli.py --help
   ```

5. 运行测试
   ```
   pytest tests/
   ```

### ✅ 最佳实践

- 📁 使用基于 src 的目录结构以防止导入混乱
- 🔧 使用 `uv pip install -e .` 进行可编辑安装开发
- 🧩 在 `src/contextus/commands/` 目录中保持命令模块化
- 🧪 在 `tests/` 目录中为新功能添加测试
- 💻 使用 `test_cli.py` 脚本进行快速开发测试


### 🔢 版本管理

MCP 使用单一真实来源模式进行版本管理，以确保所有组件之间的一致性。

#### 🏷️ 版本结构

- 📍 规范版本在项目根目录的 `version.py` 中定义
- 📥 `src/contextus/__init__.py` 导入此版本
- 📄 `pyproject.toml` 使用动态版本控制从 `version.py` 读取
- 🏷️ Git 标签使用相同的版本号创建，前缀为 'v'（例如，v1.0.0）

#### 🔄 更新版本

发布新版本时：

1. 使用提供的版本升级脚本
   ```
   ./bump_version.sh NEW_VERSION
   # 示例：./bump_version.sh 1.1.0
   ```

2. 推送更改和标签
   ```
   git push && git push --tags
   ```

3. 创建与新版本匹配的 GitHub 发布

此过程确保版本在所有地方都是一致的：代码、包元数据和 git 标签。
PyPI 发布由 CI/CD 管道处理，并将在合并到主分支时自动触发。

## 📜 许可证

MIT


## Star 历史

[![Star History Chart](https://api.star-history.com/svg?repos=pathintegral-institute/contextus.sh&type=Date)](https://www.star-history.com/#pathintegral-institute/contextus.sh&Date)