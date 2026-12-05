<div align="center">

# 🖥️ NetQueue

### Internet café queue & PC assignment control center

*A dark-themed Java Swing dashboard that manages walk-in queues, assigns terminals, and syncs live availability to a customer-facing website — built on hand-written data structures, with no `java.util` collections.*

![Java](https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/UI-Swing-4C7DC2?style=for-the-badge)
![FlatLaf](https://img.shields.io/badge/Theme-FlatLaf%20Dark-1C1D20?style=for-the-badge)
![DSA](https://img.shields.io/badge/Focus-Data%20Structures%20%26%20Algorithms-5DAA84?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-In%20Development-CA9D4C?style=for-the-badge)

[Features](#-features) · [Screenshots](#-screenshots) · [Architecture](#-architecture) · [Data Structures](#-data-structures--algorithms) · [Getting Started](#-getting-started) · [Web Sync](#-website-integration) · [Roadmap](#-limitations--roadmap)

</div>

---

## 📖 Overview

Internet cafés lose customers when people walk in, wait, and find out every PC is taken. **NetQueue** gives the operator a single *Control Center* to:

- queue customers (Standard or VIP) in first-come, first-served order,
- assign them to the right type of terminal,
- time every session automatically, and
- publish live station availability and accept reservations through a companion website, so customers can check *before* making the trip.

Every core structure the app relies on — queue, stack, dynamic array, hash table, binary search tree, and graph — is **implemented from scratch** in [`QueueModel.java`](src/main/java/QueueModel.java). The GUI in [`NetQueue.java`](src/main/java/NetQueue.java) is a real-world showcase of how each one earns its place.

---

## ✨ Features

### 🎛️ Operator Dashboard
| Feature | Description |
|---|---|
| **Customer intake** | Add a customer with name, type (Standard / VIP), and session length (1 minute – 24 hours). Duplicate waiting names are rejected. |
| **FIFO waiting list** | Live list with a highlighted **NEXT** customer. Click any entry to remove it (with confirmation). |
| **Auto-Allocate Next** | One click assigns the head of the queue to the first free, online, *compatible* terminal. |
| **Manual assign** | Select a terminal on the Zone Monitor or Node Map and press *Assign Next Customer*. |
| **Undo** | Roll back the most recent allocation; the customer returns to the queue and the PC is freed. |
| **Session timers** | Each occupied PC counts down in real time and releases itself automatically when time is up. |
| **Station controls** | Double-click a PC to set it *Online* / *Maintenance* (with a reason), *Remove to Queue*, or *Transfer* the remaining time to another compatible PC. |
| **Admin log** | Timestamped activity log of every queue and allocation event. |

### 🗺️ Zone Monitor & Node Map
- **VIP Zone** (4 stations) and **Standard Zone** (8 stations) shown as live status cards: *Available*, *In Use*, *Maintenance*.
- A compact **Node Map** gives a bird's-eye view of all 12 terminals; click a node to select it.
- Selecting a node runs graph algorithms over the station network and reports distance, reachable nodes, traversal size, and path length in the status bar.

### 📊 Live Metrics
- Open / in-use / offline counters, active-station ratio, served count, peak load, throughput.
- Real **CPU**, **memory** and **network-interface** readouts of the host machine.

### 🌐 Website Integration
- Pushes a station snapshot to a web API every **15 seconds** and on every dashboard change.
- Pulls customer **reservations** from the website, and lets the operator *Add to Queue*, *Assign Now* (only inside the booked time window), or *Remove* them.
- Writes reservation lifecycle updates back: `queued` → `assigned` → `completed`.

---

## 📸 Screenshots

> Add your screenshots to a `docs/` folder and update the paths below.

| Control Center | Reservations | Station Controls |
|:---:|:---:|:---:|
| ![Dashboard](docs/dashboard.png) | ![Reservations](docs/reservations.png) | ![Station menu](docs/station-menu.png) |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph UI["NetQueue.java · Swing + FlatLaf"]
        A[Header & actions] --- B[Left rail<br/>intake · waiting · summary]
        B --- C[Zone Monitor<br/>station cards]
        C --- D[Right rail<br/>node map · system · today]
    end

    subgraph Model["QueueModel.java · custom data structures"]
        Q[LinkedQueue]:::ds
        S[Stack]:::ds
        H[HashTable]:::ds
        T[BinarySearchTree]:::ds
        G[Graph]:::ds
        V[DynamicArray]:::ds
    end

    UI <--> Model
    UI -- "HTTPS + Bearer token" --> W[(NetQueue Web API)]
    W -- reservations --> UI
    W --> P[Customer website]

    classDef ds fill:#243a33,stroke:#5DAA84,color:#e8e8e5;
```

### Request flow: allocating a customer

```mermaid
sequenceDiagram
    actor Op as Operator
    participant UI as NetQueue
    participant Q as LinkedQueue
    participant St as Station search
    participant H as Stack (history)
    participant Web as Web API

    Op->>UI: Auto-Allocate Next
    UI->>Q: peek()
    UI->>St: find first Available + matching zone
    St-->>UI: StationSlot (or none)
    UI->>Q: dequeue()
    UI->>UI: assign(customer) + start countdown
    UI->>H: push(Allocation)
    UI->>Web: POST station snapshot / booking status
```

---

## 🧠 Data Structures & Algorithms

All structures live in [`QueueModel.java`](src/main/java/QueueModel.java) as generic, dependency-free classes.

| Structure | Where it is used in NetQueue | Key operations | Complexity |
|---|---|---|---|
| **`LinkedQueue<T>`** | Waiting customers (strict FIFO) | `enqueue` · `dequeue` · `peek` · `snapshot` | O(1) · O(1) · O(1) · O(n) |
| **`Stack<T>`** | Allocation history powering **Undo** | `push` · `pop` | O(1) |
| **`DynamicArray<T>`** | Station catalog, free-station scan, activity log, reservation lists | `add` · `get` · `remove` | amortized O(1) · O(1) · O(n) |
| **`HashTable<K,V>`** | Terminal lookup by ID, node-map lookup, customer→reservation index | `put` · `get` · `containsKey` · `remove` | average O(1) |
| **`BinarySearchTree<T>`** | Fast duplicate-name check for waiting customers | `insert` · `contains` · `remove` · `inOrder` | average O(log n), worst O(n) |
| **`Graph<V>`** | Station network (`CONTROL` hub → every terminal) | BFS · DFS · backtracking · shortest path | O(V+E) · O(V+E) · O(V+E) · O(V²) |

<details>
<summary><b>Implementation notes</b> (click to expand)</summary>

- **`HashTable`** uses separate chaining, a default capacity of 16, doubles its bucket array when the load factor would exceed **0.75**, and spreads hashes with `hash ^= hash >>> 16`.
- **`DynamicArray`** starts at capacity 4 and doubles when full; `remove` shifts elements with `System.arraycopy`.
- **`BinarySearchTree`** is an unbalanced BST with recursive insert/search and in-order successor deletion.
- **`Graph`** supports directed and undirected edges with non-negative finite weights. Shortest path is **Dijkstra** with a linear scan for the closest unvisited vertex (no priority queue), which is adequate for a 13-vertex network.
- **Terminal assignment** is a **linear search** over the station list for the first slot that is free, online, and zone-compatible.
- **`Customer`** is a Java `record` that validates input on construction: a non-blank name, type normalized to `VIP` or `Standard`, and a duration between 60 seconds and 24 hours.

</details>

---

## 🚀 Getting Started

### Prerequisites

- **JDK 17 or newer** (the code uses records, switch expressions, and `java.net.http`)
- **[Apache Maven](https://maven.apache.org/)** 3.8+ — it downloads [FlatLaf](https://www.formdev.com/flatlaf/) automatically via `pom.xml`

### Project layout

```text
NetQueue/
├── src/
│   ├── main/java/
│   │   ├── NetQueue.java            # Swing UI, session logic, web sync
│   │   └── QueueModel.java          # Custom data structures (queue, stack, hash table, BST, graph, ...)
│   └── test/java/
│       └── QueueModelTest.java      # Unit tests for the data structures
├── COMPLETE_SOURCE_CODE_DOCUMENTATION.*      # Full code documentation (update filename)
├── INSTALLATION_AND_EXECUTION_INSTRUCTIONS.* # Detailed setup guide (update filename)
├── pom.xml                          # Maven build + dependencies
├── .gitignore
└── README.md
```

### Build, test & run

```bash
# 1. Clone
git clone https://github.com/Jingexz01/NetQueue.git
cd NetQueue

# 2. Compile
mvn compile

# 3. Run the unit tests
mvn test

# 4. Launch the app
mvn exec:java -Dexec.mainClass=NetQueue
```

> If `exec:java` is not configured in your `pom.xml`, use the full plugin coordinates:
> `mvn org.codehaus.mojo:exec-maven-plugin:3.1.0:java -Dexec.mainClass=NetQueue`

**Prefer an IDE?** Open the folder in IntelliJ IDEA, VS Code (Extension Pack for Java), or Eclipse as a Maven project and run the `main` method in `NetQueue`.

> 💡 The desktop app runs fully offline. Without a push token it simply disables web sync and shows a notice in the status bar.

---

## 🌐 Website Integration

NetQueue talks to a small REST backend so customers can see availability and book a time slot.

### Configuration

Set the token as an environment variable before launching:

```bash
# macOS / Linux
export NETQUEUE_PUSH_TOKEN="your-secret-token"

# Windows PowerShell
$env:NETQUEUE_PUSH_TOKEN = "your-secret-token"
```

The API base URL is the `WEB_API_URL` constant at the top of `NetQueue.java`; change it to point at your own deployment.

### Endpoints used

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/stations/update` | Push all station states and the current queue length (expects `204`) |
| `GET` | `/api/bookings/java` | Fetch upcoming reservations |
| `POST` | `/api/bookings/{id}/status` | Set a reservation to `queued`, `assigned`, or `completed` |
| `DELETE` | `/api/bookings/{id}` | Remove a reservation |

All requests carry `Authorization: Bearer <NETQUEUE_PUSH_TOKEN>`.

<details>
<summary><b>Example snapshot payload</b></summary>

```json
{
  "stations": [
    { "id": "VIP-01", "zone": "VIP",      "status": "Available",   "detail": "No active session" },
    { "id": "VIP-03", "zone": "VIP",      "status": "Maintenance", "detail": "System Update" },
    { "id": "STD-02", "zone": "Standard", "status": "In Use",      "detail": "Session in progress" }
  ],
  "queueLength": 3
}
```

</details>

---

## 🧭 Usage Guide

1. **Add a customer** in the *New Customer* card: name, Standard or VIP, and minutes.
2. Press **Auto-Allocate Next** (top right) to seat the head of the queue, or click a free station and choose **Assign Next Customer**.
3. **Double-click** an occupied or idle station for its control menu (maintenance, transfer, return to queue).
4. Use **Undo** to reverse the last allocation.
5. Open **Reservations** (bottom right) to pull website bookings into the queue or seat them when their slot begins.
6. Open **Logs** to review the session's activity history.

| Zone | Stations | Notes |
|---|---|---|
| 💎 VIP | `VIP-01` … `VIP-04` | `VIP-03` starts in maintenance |
| 🖥️ Standard | `STD-01` … `STD-08` | `STD-04` starts in maintenance |

VIP customers only receive VIP terminals, and Standard customers only receive Standard terminals.

---

## ⚠️ Limitations & Roadmap

**Current limitations**
- All state is **in-memory**; closing the app clears the queue and logs.
- The queue is **strict FIFO per head-of-line**: if the first customer's zone has no free PC, auto-allocate waits rather than skipping ahead.
- Average wait is a **simple estimate** (queue length × 3 min), not a measured value.
- The BST is **not self-balancing**, so degenerate input can reduce lookups toward O(n).
- Reservation JSON is parsed with lightweight regex, which is fine for the current flat API shape but not a general JSON parser.

**Ideas**
- [ ] Persist queue, sessions, and logs between runs
- [ ] Priority handling (VIP skip-ahead with fairness rules)
- [ ] Self-balancing tree (AVL / red-black) and a heap-based Dijkstra
- [ ] Configurable station layout instead of a hard-coded list
- [ ] Measured average wait and a true hourly throughput figure
- [ ] Broader test coverage, including the Swing session and reservation logic

---

## 🎓 Academic Context

NetQueue was developed as a group project for **CIT10333P – Data Structures and Algorithms**. Its purpose is to apply core structures and algorithms to a practical problem rather than treat them as isolated exercises.

---

## 👥 Team

| Name | Role |
|---|---|
| Carl Timothy Ligutom | Project Lead & Developer |
| Nicole Beringa | Member |
| AJ Terencio | Member |

---

## 📄 License

Apache 2.0

<div align="center">

**Built with ☕ Java, a lot of linked nodes, and zero `java.util.LinkedList`.**

</div>