# 🧪ChemRace

A real-time, asynchronous competitive web application designed to gamify complex chemistry concepts—such as reaction kinetics, electron transfer, and molecular mechanics—through high-speed, competency-based problem-solving.

---

## Overview

Traditional chemistry revision relies heavily on static worksheets and passive memorization, creating friction when students need to practice multi-step analytical problems under time constraints. **ChemRace** bridges educational pedagogy with low-latency software engineering, transforming abstract chemical principles into a fast-paced, interactive race against the clock and peers.

* **Development Scope:** ~25 hours of full-stack architecture, UI/UX design, and state-synchronization engineering.
* **Core Focus:** Active recall, multi-step problem-solving under pressure, and visual reinforcement of abstract chemical structures.

---

## Key Features

### Real-Time Competitive Engine
* **Asynchronous & Live Matchmaking:** Supports instant head-to-head and multi-player sessions where player progress updates dynamically on a shared race track.
* **Time-Weighted Scoring:** Rewards both accuracy and speed, simulating the cognitive pacing required for competitive examinations.
* **Live State Synchronization:** Uses persistent bi-directional communication to broadcast question states, streak multipliers, and leaderboard shifts with minimal latency.

### Pedagogical & Quiz Architecture
* **Dynamic Question Bank:** Procedurally serves categorized prompts covering reaction kinetics, stoichiometry, redox/electron transfer, and coordination chemistry.
* **Competency-Based Progression:** Escalates question complexity dynamically based on consecutive correct answers, reinforcing multi-step reasoning rather than rote recall.
* **Interactive Visual Feedback:** Renders clean structural cues and immediate post-round analytical breakdowns so players can pinpoint conceptual bottlenecks right after a match.

### HUD-Inspired Minimalist Interface
* **Dark-Mode First Design:** High-contrast, distraction-free UI engineered for rapid visual scanning during timed rounds.
* **Responsive Telemetry:** Live progress bars, countdown timers, and streak indicators keep cognitive load focused strictly on problem-solving.

---

## Technical Architecture & Implementation

| Layer | Technologies | Implementation Details |
| :--- | :--- | :--- |
| **Frontend** | HTML5, CSS3, JavaScript | Modular client-side state machine handling countdown timers, input validation, DOM updates, and responsive race-track animations. |
| **Real-Time Transport** | WebSockets | Maintains persistent full-duplex connections between clients and the game server for sub-second score broadcasts and room state synchronization. |
| **Backend & Logic** | Python | Manages room lifecycle, anti-cheat server-side answer verification, dynamic question-pool shuffling, and time-delta score calculations. |

### How It Works Under the Hood
1. **Room Initialization:** Players join or create a session instance; the Python backend initializes an isolated state object containing a randomized, difficulty-balanced question queue.
2. **Event-Driven Game Loop:** When a round begins, the server emits a timestamped payload over WebSockets. Client-side JavaScript renders the prompt and starts a local visual timer while the server tracks authoritative timestamps.
3. **Server-Side Validation:** Upon submission, answers are validated on the backend to prevent client-side tampering. Points are computed using a decay function based on response latency and active streak bonuses.
4. **Broadcast & Reconciliation:** Updated positions are pushed immediately to all connected clients in the room, advancing player avatars along the race interface in real time.

---

## Getting Started

### Prerequisites
* Python 3.9+
* Modern web browser with WebSocket support

### Local Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/lion-leo-code/ChemRace
   cd ChemRace
