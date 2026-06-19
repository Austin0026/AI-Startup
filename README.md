# Startup Copilot 🚀 - AI Operating Plan Dashboard

Startup Copilot is an interactive, premium AI-driven dashboard that acts as an operating partner for early-stage founders. It validates ideas, runs SWOT analyses, models market sizes, generates 12-week MVP roadmaps, structures pitch decks, simulates unit economics, and provides customized technical resources.

---

## Key Features

### 1. Dynamic Onboarding & AI Analysis
- **Strategic Foundation**: Automatically constructs custom Value Propositions and Ideal Customer Personas (ICP).
- **Validation Checkpoints**: Suggests discovery actions to test market demand.
- **SWOT Analysis Matrix**: Maps Strengths, Weaknesses, Opportunities, and Threats based on the sector.
- **Market Sizing (TAM/SAM/SOM)**: Dynamically scales Addressable Market figures.

### 2. Pre-Existing Problem Detection & Improved Suggestions
- **Space Detection**: Scans the input problem statement to identify crowded/well-known spaces (such as SaaS Tax calculators, clinical documentation logs, ride-sharing, food delivery, or fitness trackers).
- **Tactical suggestions & Pivots**: Displays custom warning alerts and actionable differentiation vectors directly on the dashboard to help founders stand out from legacy systems.

### 3. Personalised Resource Hub & Custom Tech Stack
- **Personalised Developer Kit**: Recommends customized technology layers (Frontend, Backend, Database, APIs, Hosting) based on the startup's sector.
- **Boilerplate GitHub Integrations**: Links directly to related open-source boilerplate repository templates (e.g. Next.js SaaS kits or FHIR clinical servers) to clone and deploy instantly.
- **Executive One-Page Brief Exporter**: Features a dedicated PDF builder tool to print and download a clean strategy summary card.

### 4. Interactive MVP System Architecture
- **Interactive SVG canvas**: Renders custom microservices, database layers, and API connection flows dynamically in the Resource Hub.
- **Animated Data Flows**: Visualizes traffic pipelines with animated dashed lines.
- **Hover Inspection Details**: Focuses node sizes on hover and populates detailed system layer descriptions in a floating card.

### 5. Simulator & Competitor Mapping
- **Interactive Unit Economics**: Leverages sliders to model Customer Lifetime Value (LTV), Customer Acquisition Cost (CAC) ratios, and Projected ARR.
- **Competitor Positioning Matrix**: Supports adding features/competitors inline, editing playbooks, and adjusting threat levels.
- **Market Positioning Map**: Features a coordinates grid where users can click to reposition startup nodes or competitors.

### 6. 12-Week MVP Gantt Roadmap
- Renders track milestones (Tech, Growth, Admin) across a 12-week layout.
- Provides interactive task checklists that sync state in real time.

### 7. AI YC Coach (Paul Graham Bot)
- A conversational AI bot configured with YC startup advice, MVP scoping, and client acquisition playbooks.

---

## Technology Stack

- **Core**: HTML5, Vanilla JavaScript (ES6)
- **Styling**: Vanilla CSS3 (Custom theme tokens, glassmorphism, responsive grids, CSS animations)
- **Icons**: Lucide Icons
- **Server**: Node.js HTTP dev server (zero-dependency static server)
- **PDF Compilation**: Print-css sheets via browser print engines

---

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) installed on your machine.

### Installation & Run

1. Clone your repository:
   ```bash
   git clone https://github.com/230611-harshini/ai-startup.git
   cd ai-startup
   ```

2. Start the local dev server:
   ```bash
   node server.js
   ```

3. Open your browser and navigate to:
   ```
   http://localhost:3000
   ```

4. Bypassing the Auth Screen:
   - You can enter any mock email and password to sign in or register—it runs entirely client-side for rapid testing!
