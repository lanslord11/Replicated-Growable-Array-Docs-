# Distributed Text Synchronizer

This project is a multi-author text environment that enables concurrent document modifications. By leveraging **Conflict-free Replicated Data Types (CRDTs)**, the platform guarantees state convergence—meaning all connected clients will ultimately arrive at the exact same document state, completely bypassing the need for a central conflict-resolution server.

---

## 🌟 Core Capabilities

* **Simultaneous Co-Editing:** Watch changes from other connected peers propagate to your screen with near-zero latency.
* **Algorithmic Consistency:** Built on a ground-up implementation of a Replicated Growable Array (RGA). This eliminates the complexity of Operational Transformation (OT) while guaranteeing mathematical conflict resolution.
* **Asynchronous Resilience:** Network hiccups are easily swallowed. The engine manages out-of-sequence operations by queuing detached insertions and holding onto ghost-deletes (tombstones) until the network catches up.
* **Peer Awareness:** Track collaborator movements via remote cursor broadcasting and nametags.
* **Local-First Evaluation:** Because the mathematical operations are executed on the client device first, the architecture paves the way for seamless offline-mode extensions.
* **State Persistence:** Editing rooms and document histories are securely committed to a local SQLite database, allowing users to drop in and out of sessions over time.

---

## 🧩 System Design

The application is built across a modern, strongly-typed JavaScript ecosystem.

**The Tech Stack:**
* **Language:** TypeScript (End-to-End)
* **UI Framework:** React (bundled via Vite)
* **Text Engine:** Monaco Editor (delivering a rich, programmable typing surface)
* **Network Protocol:** WebSockets (using the ws library)
* **API / Host:** Node.js powered by Express
* **Persistence:** SQLite
* **Algorithm:** Bespoke RGA Sequence CRDT

**Data Flow:**
[ React UI + Monaco ] <---> [ Client CRDT Node ] <---> [ WS Client ]
                                                             |
                                                       (Network)
                                                             |
[ SQLite Database ] <---> [ Server Merge Logic ] <---> [ WS Server ]

---

## 📁 Repository Layout

The codebase is organized as an npm workspace-driven monorepo to easily share types and core logic.

* packages/crdt-core/: The math and data structures. Contains the RGA logic, character definitions (including tombstones), and the payload schemas for insertions/deletions. Agnostic to both client and server.
* packages/server/: The Node.js backend. Manages active editing rooms, broadcasts WebSocket events to peers, and commits states to SQLite.
* packages/client/: The Vite/React frontend application. Binds the Monaco editor instance to the local CRDT state and handles room routing.
* Makefile: Root-level automation for build and development scripts.

---

## 🚀 Development Guide

### Environment Requirements
* Node.js (Version 18 or higher)
* npm (Version 9 or higher)

### 1. Initialization
From the root of the repository, pull down all workspace dependencies:
make install

### 2. Booting the Environment
You can spin up the React frontend and the Node backend simultaneously using a single command:
make dev

* API & Sockets: Boots on http://localhost:3001
* Client App: Boots on http://localhost:5173

### 3. Simulating Multi-User Interaction
1. Navigate to http://localhost:5173 in your primary browser.
2. Generate a new session by selecting the designated "Create" button.
3. Copy the URL of your new editing room.
4. Open an incognito window (or a different browser) and paste the link.
5. Start typing. You will witness the text and cursors syncing flawlessly without collisions.

---

## ⚙️ Compilation & Testing

**Production Build:** To transpile the TypeScript and generate the optimized Vite bundles across the workspaces, run:
make build

**Quality Assurance:** The core algorithm is heavily validated using Jest. The test coverage proves the system's ability to handle chaotic scenarios, such as:
* Simultaneous insertions at the exact same index.
* Interleaved delete/insert commands.
* Parent-child sequence inversions.
* Premature deletions (tombstones arriving before the character exists).

Execute the suite via:
make test

---

## 🚑 Debugging Common Issues

* **Port Conflicts:** If the WebSocket connection drops immediately, verify that port 3001 is free and not locked by a background process.
* **Corrupted States / Fresh Start:** Document states are saved locally in a data.db file. To completely reset your database and clear out testing artifacts, utilize make clean (or manually delete the SQLite file) and restart your environment.