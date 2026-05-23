# AgentMesh

<p align="center">
  <img src="https://img.shields.io/badge/Powered%20by-MiMo%20v2.5--pro-ff6b00?style=for-the-badge" alt="MiMo v2.5-pro">
  <img src="https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge" alt="MIT License">
  <img src="https://img.shields.io/badge/Status-Live-00d4ff?style=for-the-badge" alt="Live">
</p>

**Decentralized AI Agent Mesh Network** — A visual platform where AI agents form a self-healing mesh network, discover each other by capability, and route tasks intelligently.

## 🚀 Live Demo

**[AgentMesh Live](https://dovilo.github.io/AgentMesh/)**

## ✨ What Makes This Unique

AgentMesh is **not** another chatbot wrapper or agent framework. It's a fundamentally new approach to AI agent orchestration:

| Feature | AgentMesh | LangChain | AutoGen | CrewAI |
|---------|-----------|-----------|---------|--------|
| Visual Network Topology | ✅ Real-time canvas | ❌ | ❌ | ❌ |
| Capability-Based Routing | ✅ Auto-discover | Manual | Manual | Manual |
| Self-Healing Network | ✅ Auto-reroute | ❌ | ❌ | ❌ |
| Mesh Architecture | ✅ Decentralized | Chain | Hub-spoke | Team |
| Live Task Visualization | ✅ Animated particles | ❌ | ❌ | ❌ |
| Interactive Demo | ✅ Full simulation | Docs only | Docs only | Docs only |

## 🏗️ Architecture

```
┌─────────────────────────────────────────────┐
│              AgentMesh Platform              │
├─────────────────────────────────────────────┤
│                                             │
│    ┌─────┐    ┌─────┐    ┌─────┐           │
│    │ 🧠  │────│ ⚡  │────│ 🔍  │           │
│    │Reason│    │Exec │    │Research│         │
│    └──┬──┘    └──┬──┘    └──┬──┘           │
│       │          │          │               │
│    ┌──┴──┐    ┌──┴──┐    ┌──┴──┐           │
│    │ 💾  │────│ ✅  │────│ 🧠  │           │
│    │Memory│    │Verify│    │Reason│          │
│    └─────┘    └─────┘    └─────┘           │
│                                             │
│    ◄── Capability-Based Task Routing ──►    │
│    ◄── Self-Healing + Auto-Reroute ──►      │
│    ◄── Real-Time Visualization ──►          │
│                                             │
│         ⚡ Powered by MiMo v2.5-pro         │
└─────────────────────────────────────────────┘
```

## 🎮 How It Works

### 1. Create Agents
Each agent has a **role** (Reasoner, Executor, Researcher, Memory, Verifier) and **capabilities** that define what tasks it can handle.

### 2. Submit Tasks
Describe what needs to be done and specify the required capability. AgentMesh automatically routes the task to the best available agent.

### 3. Watch It Work
Observe data flowing through the mesh network in real-time. Tasks are visualized as animated particles traveling from the network edge to the target agent.

### 4. Self-Healing
When an agent fails, AgentMesh automatically reroutes its pending tasks to healthy agents with matching capabilities — no manual intervention needed.

## 🛠️ Quick Start

```bash
# Clone
git clone https://github.com/dovilo/AgentMesh.git
cd AgentMesh

# Open in browser
open index.html
# or
python3 -m http.server 8080
```

No build step. No dependencies. Just open and use.

## 📡 API Reference

AgentMesh exposes a JavaScript API for programmatic control:

```javascript
// Spawn an agent
spawnAgent(x, y);

// Submit a task
document.getElementById('taskDesc').value = 'Analyze smart contract';
document.getElementById('taskCap').value = 'reason';
submitTask();

// Auto-spawn 5 agents
autoSpawn();

// Simulate failure + healing
simulateFailure();
healNetwork();
```

## 🔧 Agent Roles

| Role | Icon | Specialty | Best For |
|------|------|-----------|----------|
| Reasoner | 🧠 | Analysis & Decision | Complex reasoning chains |
| Executor | ⚡ | Action & Execution | On-chain transactions |
| Researcher | 🔍 | Data Gathering | Market research, audits |
| Memory | 💾 | Storage & Retrieval | Context persistence |
| Verifier | ✅ | Validation & Proof | Output verification |

## 📊 Metrics

The platform tracks real-time metrics:
- **Agent Count** — Active nodes in the mesh
- **Tasks Completed** — Total successful task executions
- **Network Health** — Percentage of healthy agents
- **Uptime** — Time since network initialization
- **Routing Efficiency** — Tasks/min throughput

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

## 🙏 Acknowledgments

- **Xiaomi MiMo v2.5-pro** — Reasoning engine powering each agent
- **Canvas API** — Real-time mesh visualization
- **AgentMesh Protocol** — Decentralized task routing specification

---

<p align="center">
  Built with ⚡ by <a href="https://github.com/dovilo">dovilo</a> • Powered by MiMo v2.5-pro
</p>
