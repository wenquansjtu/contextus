![Homebrew Formula Version](https://img.shields.io/homebrew/v/contextus?style=flat-square&color=green)
![PyPI - Version](https://img.shields.io/pypi/v/contextus?style=flat-square&color=green)
![GitHub Release](https://img.shields.io/github/v/release/pathintegral-institute/contextus.sh?style=flat-square&color=green)
![GitHub License](https://img.shields.io/github/license/pathintegral-institute/contextus.sh?style=flat-square&color=orange)
![GitHub contributors](https://img.shields.io/github/contributors/pathintegral-institute/contextus.sh?style=flat-square&color=blue)
![PyPI - Downloads](https://img.shields.io/pypi/dm/contextus?style=flat-square&color=yellow)
![GitHub commit activity](https://img.shields.io/github/commit-activity/m/pathintegral-institute/contextus.sh?style=flat-square&color=red)

English | [简体中文](README.zh-CN.md)

<div align="center">

![contextus.sh](https://socialify.git.ci/pathintegral-institute/contextus.sh/image?custom_description=One+CLI+tool+for+all+your+local+MCP+Needs.+Search%2C+add%2C+configure+MCP+servers.+Router%2C+profile%2C+remote+sharing%2C+access+monitoring+etc.&description=1&font=Inter&forks=1&issues=1&language=1&name=1&owner=1&pattern=Floating%20Cogs&pulls=1&stargazers=1&theme=Auto)

</div>

---

# 🌟 Contextus - Model Context Protocol Manager

Contextus is an open source service and a CLI package management tool for MCP servers. It simplifies managing server configurations across various supported clients, allows grouping servers into profiles, provides server discovery via registry, and features a powerful router for integrating multiple MCP servers behind a single endpoint.

![Demo of Contextus in action](.github/readme/demo.gif)

## 🚀 Quick Start

### One-Line Install

```bash
curl -sSL https://contextus.sh/install | bash
```

## ✨ Features

Contextus simplifies the installation, configuration, and management of Model Context Protocol servers and their configurations across different applications (clients). Key features include:

- 🔍 **Server Discovery**: Search and install MCP servers from the registry
- ⚙️ **Configuration Management**: Automatically configure servers for different clients
- 📁 **Profile Management**: Group servers into profiles for different use cases
- 🔌 Contextus Router for aggregating multiple MCP servers behind a single endpoint with shared sessions.
- 🌐 **Remote Sharing**: Share your router publicly for remote access

See [Advanced Features](docs/advanced_features.md) for more capabilities like shared server sessions and the Contextus Router.

## 🎯 Supported Clients

Contextus will support managing MCP servers for the following clients:

| Client | Status | Notes |
|--------|--------|-------|
| Claude Desktop | ✅ | Full support |
| Cursor | ✅ | Full support |
| Windsurf | ✅ | Full support |
| Zed | ✅ | Full support |
| VSCode | ✅ | Full support |
| Goose | ✅ | Full support |
| Trae | ✅ | Full support |

## 📖 Usage

Contextus provides a comprehensive CLI built with Python's Click framework. Commands generally operate on the currently **active client**. You can view/set the active client using `contextus client`. Many commands also support scope modifiers like `@CLIENT_NAME/SERVER_NAME` or `%PROFILE_NAME/SERVER_NAME` to target specific clients or profiles directly.

### General Commands

```bash
contextus --help          # Display help information and available commands
contextus --version       # Display the current version of Contextus
```

### Client Management

```bash
contextus client ls        # List all supported MCP clients, detect installed ones, and show active client
contextus client edit      # Open the active client's MCP configuration file in an external editor
```

### Server Management

#### Search and Add Servers

```bash
contextus search [QUERY]       # Search the MCP Registry for available servers
contextus add SERVER_URL       # Add an MCP server configuration (from URL or registry name)
contextus add SERVER_URL --alias ALIAS # Add with a custom alias
```

```bash
contextus import stdio SERVER_NAME --command COMMAND --args ARGS --env ENV # Add a stdio MCP server to a client
contextus import remote SERVER_NAME --url URL # Add a remote MCP server to a client
contextus import interact # Add a server by configuring it interactively
```

```bash
contextus ls                   # List server configurations for the active client/profile
contextus rm SERVER_NAME       # Remove a server configuration
```

```bash
contextus cp SOURCE TARGET     # Copy a server config (e.g., @client1/serverA %profileB)
contextus mv SOURCE TARGET     # Move a server config (e.g., %profileA/serverX @client2)
```

```bash
contextus stash SERVER_NAME    # Temporarily disable/store a server configuration aside
contextus pop [SERVER_NAME]    # Restore the last stashed server, or a specific one by name
```

### Profile Management

Profiles allow you to group servers together and switch between different sets of servers easily.

The currently *active* profile's servers are typically used by features like the Contextus Router. Use `contextus target set %profile_name` to set the active profile.

```bash
contextus profile ls              # List all available Contextus profiles
contextus profile add PROFILE_NAME  # Add a new, empty profile
contextus profile rm PROFILE_NAME   # Remove a profile (does not delete servers within it)
contextus profile rename OLD_NAME NEW_NAME # Rename a profile
contextus add %profile_name    # Add a profile to the active client
```

### Router Management

The Contextus Router runs as a background daemon process, acting as a stable endpoint (e.g., `http://localhost:6276`) that intelligently routes incoming MCP requests to the appropriate server based on the current active profile.

This allows you to change the underlying servers (by switching profiles with `contextus target set %profile_name`) without reconfiguring your client applications. They can always point to the Contextus Router's address.

#### Router Sharing

The Router can be shared in public network by `contextus router share`. Be aware that the share link will be exposed to the public, make sure the generated secret is secure and only share to trusted users. See [Contextus Router Share](docs/router_share.md) for more details about how it works.

```bash
contextus router status                # Check if the router daemon is running
contextus router on                    # Start the MCP router daemon
contextus router off                   # Stop the MCP router daemon
contextus router set --host HOST --port PORT --address ADDRESS  # Set the MCP router daemon's host port and the remote share address
contextus router share                 # Share the router to public
contextus router unshare               # Unshare the router
```

### Other Commands

```bash
contextus config clear-cache          # Clear Contextus's registry cache. Cache defaults to refresh every 1 hour.
contextus inspector                   # Launch the Contextus Inspector UI to examine server configs
```

## 🗂️ Registry

The MCP Registry is a central repository of available MCP servers that can be installed using Contextus. The registry is available at [contextus.sh/registry](https://contextus.sh/registry).

## 🗺️ Roadmap

- [x] Landing page setup (`contextus.sh`)
- [x] Registry setup
- [x] Client detection and management (`contextus client`)
- [x] Basic server management (`contextus add`, `contextus ls`, `contextus rm`)
- [x] Registry integration (`contextus search`, adding by name)
- [x] Router functionality (`contextus router`)
- [x] MCP Profiles (`contextus profile`)
- [x] Server copying/moving (`contextus cp`, `contextus mv`)
- [x] Server stashing (`contextus stash`, `contextus pop`)
- [x] Router remote share (`contextus router share`) remotely access local router and mcp servers
- [ ] MCP Server Access Monitoring for Contextus Router (local only, absolutely no data leaving local machine)
- [ ] Contextus Router over STDIO (same powerful feature set with profile and monitoring, but single client/tenant)
- [ ] MCP Server for Contextus Router (experimental, allow MCP clients to dynamically switch between profiles, suggest new MCP servers from registry, etc.)

## 📦 Installation

### Homebrew (macOS/Linux)

```bash
brew install contextus
```

### pipx (Recommended)

```bash
pipx install contextus
```

### uv

```bash
uv tool install contextus
```

### pip

```bash
pip install contextus
```

### x

```bash
x install contextus.sh
```

## 🛠️ Development

### Project Structure

```
contextus.sh/
├── src/
│   └── contextus/        # Main package code
│       ├── commands/     # CLI command implementations
│       ├── clients/      # Client-specific integrations
│       ├── models/       # Data models
│       └── utils/        # Utility functions
├── tests/               # Test suite
├── docs/                # Documentation
└── pages/               # Website source
```

### Setup

```bash
git clone https://github.com/pathintegral-institute/contextus.sh.git
cd contextus.sh
```

### Development Environment

We use `uv` for dependency management. Install it first:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Then set up the development environment:

```bash
./dev.sh
```

### Testing

```bash
contextus --help
```

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

### Development Guidelines

- 🧩 Keep commands modular in the `src/contextus/commands/` directory
- 📝 Add tests for new functionality
- 📚 Update documentation for user-facing changes

### Release Process

We use semantic-release for automated versioning and releases:

- 📝 Version is automatically determined from commit messages
- 📥 `src/contextus/__init__.py` imports this version
- 🏷️ Tags and releases are created automatically on merge to main

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🌟 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=pathintegral-institute/contextus.sh&type=Date)](https://www.star-history.com/#pathintegral-institute/contextus.sh&Date)