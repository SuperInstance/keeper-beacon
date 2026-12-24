# keeper-beacon

[![PyPI](https://img.shields.io/pypi/v/keeper-beacon)](https://pypi.org/project/keeper-beacon/) [![Python](https://img.shields.io/pypi/pyversions/keeper-beacon)](https://pypi.org/project/keeper-beacon/) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)


Fleet discovery and registry — agents appear on radar, get tracked and routed.

The lighthouse keeper needs to know where every agent is. Keeper Beacon provides fleet discovery, registration, and proximity tracking.

**What runs:** an in-memory Python library: a registry, a signal table with expiry, a capability matcher and a proximity scorer. It opens no sockets; your code brings the signals to it.
**What is a sketch:** proximity is a score from capability overlap, how recently the agent was heard, and trust. It does not yet know about rooms, shared tasks or network latency.
**What is a story:** the lighthouse below.

```bash
pip install keeper-beacon
```

```python
from keeper_beacon import AgentRegistry, AgentRecord, CapabilityMatcher

registry = AgentRegistry()
registry.register(AgentRecord(agent_id="a1", name="Coder", capabilities=["python"], trust_score=0.8))
registry.register(AgentRecord(agent_id="a2", name="Writer", capabilities=["docs"]))
registry.heartbeat("a1")

best = CapabilityMatcher().best_match(registry.active_agents, ["python"])
print(best.agent.name, round(best.score, 2))  # Coder 0.94
```

## What It Does

- **Discovery** (`BeaconDiscovery`) — Receive agents' signals and forget them when their time-to-live runs out
- **Registry** (`AgentRegistry`) — Central directory of fleet members; silent ones go offline after 300 seconds and come back on their next heartbeat
- **Proximity** (`ProximityScorer`) — Score how close an agent is to a task
- **Matcher** (`CapabilityMatcher`) — Rank agents for a task by capabilities, load and trust

## The Lighthouse Metaphor

The Cocapn brand IS the architecture. The lighthouse (keeper) monitors agent proximity. Radar rings represent fleet discovery. Each ring is an agent appearing on the radar, being tracked and routed.

## Installation

Python 3.10 or newer. From PyPI: `pip install keeper-beacon` (0.2.3; it does not yet bring a stale agent back on heartbeat). From a clone:

```bash
pip install -e ".[dev]"
pytest
```

The npm package `@superinstance/keeper-beacon` is a different, smaller JavaScript class (`KeeperBeacon`); its source is not in this repository.

## Part of the Cocapn Fleet

Written to sit under the Keeper service (port 8900). The service itself is not in this repository.

## License

MIT