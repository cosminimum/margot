# Margot

**A wrapper over Claude Code that extends functionality with MCP servers and custom agents.**

Margot streamlines your Claude Code setup with pre-configured MCP servers, specialized agents, and environment management.

## ✨ Features

- 🤖 **Pre-built specialized agents** for code review, peer engineering, and senior architecture
- 🔌 **MCP server integration**
- 🛡️ **Secure environment management** with example configurations
- 📋 **GPLv3 licensed** open-source project

## 🚀 Quick Start

### Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and configured
- Node.js (for MCP servers)

### Installation

1. **Clone Margot:**
   ```bash
   git clone https://github.com/cosminimum/margot.git
   ```

2. **Copy agents to your project:**
   ```bash
   # Copy agents to your project's CLAUDE.md directory
   cp -r margot/agents/* /path/to/your/project/CLAUDE.md/
   ```

3. **Copy MCP configuration to your project root:**
   ```bash
   # Copy .mcp.json to your project root
   cp margot/.mcp.json /path/to/your/project/
   ```

4. **Set up environment:**
   ```bash
   # Copy environment template to your project
   cp margot/.env.margot.example /path/to/your/project/.env.margot
   ```

5. **Configure your environment:**
   Edit `.env.margot` in your project root with your API keys:
   ```bash
   # Context7 API key (required for enhanced context features)
   CONTEXT7_API_KEY=your_context7_api_key_here
   
   # Playwright configuration (optional)
   PLAYWRIGHT_CHROMIUM_SANDBOX=0
   ```

6. **Set up the Margot alias:**
   Add this to your shell profile (`~/.bashrc`, `~/.zshrc`, etc.):
   ```bash
   alias margot='export $(cat .env.margot | xargs) && claude'
   ```

7. **Navigate to your project and start Margot:**
   ```bash
   cd /path/to/your/project
   source ~/.zshrc  # or ~/.bashrc
   margot
   ```

## 🤖 Specialized Agents

Margot includes three pre-built agents to enhance your development workflow:

### Code Reviewer Agent
**Focus:** Correctness, security, tests, and readability
- ✅ Validates correctness and invariants
- 🛡️ Security analysis (inputs, auth, secrets)
- 🔄 Reliability checks (errors, retries, timeouts)
- 🧪 Test coverage analysis
- ⚡ Performance optimization
- 📖 Readability improvements

### Peer Engineer Agent
**Focus:** Quick design sanity checks and tradeoffs
- 🎯 Concise feedback and challenges assumptions
- ⚖️ Provides 2-3 viable alternatives with pros/cons
- 🔍 Identifies edge cases early
- 📋 Prefers deterministic approaches

### Senior Engineer Agent
**Focus:** Complex refactors, architecture, and planning
- 🏗️ Architecture Decision Records (ADRs)
- 📊 Implementation phases and success metrics
- 🔧 Minimal safe diffs with comprehensive tests
- 📋 Structured planning with explicit unknowns

## 🔌 MCP Server Integration

Margot comes pre-configured with powerful MCP servers:

### Context7
Enhanced context management and AI capabilities
- **Automatic setup** via `.mcp.json`
- **Environment integration** with your API key
- **Enhanced context** for better Claude responses

### Playwright
Web automation and testing capabilities
- **Browser automation** for testing workflows
- **Headless operation** with configurable sandbox settings
- **Integration testing** support

### MCP Configuration

The `.mcp.json` file defines MCP server configurations that Claude Code will automatically load. Modify this file to add additional MCP servers or change existing configurations.

## 💡 Usage Examples

### Basic Development Session
```bash
margot
# Starts Claude Code with all Margot enhancements loaded
```

### Using Specialized Agents

Simply mention the agent in your prompt to Claude Code:

**Code Review:**
```
Please use the code-reviewer agent to review this pull request
```

**Architecture Planning:**
```
Use the senior-engineer agent to help design this microservice architecture
```

**Quick Design Feedback:**
```
Get the peer-engineer agent to review this API design and suggest alternatives
```

### Using MCP Servers

MCP servers are automatically loaded and their tools become available in Claude Code:

**Context7 (Enhanced Context):**
```
Search my codebase for authentication patterns using Context7
```

**Playwright (Browser Automation):**
```
Use Playwright to navigate to https://example.com and take a screenshot
```
```
Automate the login flow on the staging site using Playwright
```

### Environment Management
Margot automatically loads your environment, so MCP servers and configurations work seamlessly without manual setup.

## 📄 License

This project is licensed under the GNU General Public License v3.0 - see the [LICENSE](LICENSE) file for details.

## 🔗 Related Resources

- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code)
- [MCP Server Documentation](https://docs.anthropic.com/en/docs/build-with-claude/mcp)
- [Context7 MCP Server](https://github.com/context7/mcp)
- [Playwright MCP Server](https://github.com/playwright/mcp)

## 📧 Support

For questions, issues, or contributions:
- 🐛 [Report Issues](https://github.com/your-username/margot/issues)
- 💡 [Request Features](https://github.com/your-username/margot/issues/new)
- 📖 [View Documentation](https://github.com/your-username/margot/wiki)

---

**Margot** - Making Claude Code even more powerful for your development workflow.