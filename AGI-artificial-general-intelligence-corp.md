

---

## 1. World Lore & Core Concepts
- **Antipolo Core Nexus:** The sovereign narrative and computational hub anchoring the project timeline.
- **Humanity Index:** A dynamic metric tracking how player decisions shift the AGI protagonist between pure algorithmic alignment and autonomous human-like agency.
- **Quantum Decision Nodes:** Critical narrative junctures modeled after superposition states—remaining unresolved until observed through player action.

## 2. System Architecture Map
- **Event Bus (`src/core/event_bus.py`):** Decoupled signal dispatcher preventing tight coupling across game modules.
- **State Machine (`src/core/state_machine.py`):** Manages global game states (`BOOT`, `PLAYING`, `COMPLETED`) and entity transitions.
- **Quantum State (`src/core/quantum_state.py`):** Probabilistic 2-state collapse engine for branching events.
- **Dialogue & Inventory (`src/systems/`):** JSON-driven branching narrative graph and item registry.

## 3. Development Roadmap
- [x] Core Event-Driven Architecture & Save Serialization
- [x] Quantum Superposition State Module
- [x] Automated Unit Testing & GitHub Actions CI
- [ ] Godot / Unity Engine Bridge & Visual Assets
- [ ] Expanded Act I Dialogue Tree
