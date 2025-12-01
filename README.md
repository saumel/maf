# Microsoft Agent Framework - Learning Notebooks

Welcome! This repository contains Jupyter notebooks to help you learn the **Microsoft Agent Framework** (MAF).

## 📚 Tutorial Series

### [01-introduction-to-maf.ipynb](01-introduction-to-maf.ipynb)
**Introduction to Microsoft Agent Framework**
- What is MAF and why it exists
- Core concepts: Agents vs Workflows
- Installation and setup
- Prerequisites and environment configuration

### [02-basic-agents.ipynb](02-basic-agents.ipynb)
**Creating and Running Basic Agents**
- Create your first AI agent
- Configure agents with custom instructions
- Single queries vs streaming responses
- Multi-turn conversations with threads
- Different agent personalities
- Error handling

### [03-tools-and-mcp.ipynb](03-tools-and-mcp.ipynb)
**Tools and Model Context Protocol (MCP)**
- What are tools (function calling)?
- Create custom tools
- Use multiple tools in one agent
- Model Context Protocol (MCP) overview
- Connect to MCP servers (stdio and HTTP)
- Combine custom tools with MCP
- Best practices for tool design and security

### [04-workflows.ipynb](04-workflows.ipynb)
**Workflows - Multi-Agent Orchestration**
- Understanding workflows vs single agents
- Core concepts: executors, edges, graphs
- Sequential, conditional, and parallel patterns
- Human-in-the-loop workflows
- Checkpointing for long-running processes
- Multi-agent orchestration patterns
- Real-world workflow examples

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.10 or later**
- **Azure AI project** with a deployed model (e.g., `gpt-4o-mini`)
- **Azure CLI** installed and authenticated (`az login`)

### Environment Setup

1. **Install the Agent Framework**:
   ```bash
   pip install agent-framework azure-identity
   ```

2. **Set Environment Variables**:
   ```bash
   export AZURE_AI_PROJECT_ENDPOINT="https://your-project.api.azureml.ms"
   export AZURE_AI_MODEL_DEPLOYMENT_NAME="gpt-4o-mini"
   ```

3. **Authenticate with Azure**:
   ```bash
   az login
   ```

4. **Start with the first notebook**:
   Open `01-introduction-to-maf.ipynb` in Jupyter or VS Code

---

## 📖 Learning Path

Follow the notebooks in order for the best learning experience:

1. **Introduction** → Understand MAF concepts
2. **Basic Agents** → Build your first agents
3. **Tools & MCP** → Extend agent capabilities
4. **Workflows** → Orchestrate complex processes

Each notebook builds on the previous one, introducing new concepts progressively.

---

## 🔗 Additional Resources

- 📚 [Official Documentation](https://learn.microsoft.com/en-us/agent-framework/overview/agent-framework-overview)
- 💻 [GitHub Repository](https://github.com/microsoft/agent-framework)
- 🎓 [Quick Start Guide](https://learn.microsoft.com/en-us/agent-framework/tutorials/quick-start)
- 🔄 [Migration from Semantic Kernel](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-semantic-kernel/)
- 🔄 [Migration from AutoGen](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen/)
- 💡 [Python Samples](https://github.com/microsoft/agent-framework/tree/main/python/samples)
- 💡 [.NET Samples](https://github.com/microsoft/agent-framework/tree/main/dotnet/samples)

---

## 🎯 What You'll Learn

By completing these notebooks, you'll be able to:

- ✅ Understand the purpose and architecture of MAF
- ✅ Create AI agents with custom instructions
- ✅ Implement streaming and multi-turn conversations
- ✅ Add custom tools to extend agent capabilities
- ✅ Integrate MCP servers for external services
- ✅ Design and implement multi-agent workflows
- ✅ Apply best practices for production applications

---

## 🤝 Contributing

Found an issue or have a suggestion? Feel free to open an issue or submit a pull request!

---

## 📝 License

These notebooks are provided as educational resources for learning the Microsoft Agent Framework.

---

## 🙏 Acknowledgments

- Microsoft Agent Framework Team
- Semantic Kernel Team
- AutoGen Team

Happy Learning! 🚀
