
### Prerequisites
*   **Node.js**: v18 or higher
*   **Docker**: Desktop version (for full stack mode)
*   **Git**: For cloning the repository
### Installation
1.  **Clone the Repository**
    ```bash
    git clone [https://github.com/Kshitijpalsinghtomar/cross-cloud-orchestrator.git](https://github.com/Kshitijpalsinghtomar/cross-cloud-orchestrator.git)
    cd cross-cloud-orchestrator
    ```
2.  **Install Dependencies**
    ```bash
    npm install
    ```
3.  **Build the Project**
    ```bash
    npm run build
    ```
### Running the System
#### Mode A: Interactive CLI (Fastest)
Use our CLI tool to explore the system without spinning up Docker.
```bash
# Link the CLI command
npm link 
# Check status
cc-orch status
# Run a failover simulation
npm run example:failover
```
#### Mode B: Full Docker Stack (Recommended)
Spin up the Dashboard, API, and all polyglot microservices.
```bash
npm run docker:build
npm run docker:up
```
Visit the **Dashboard** at `http://localhost:5173`.
Login with: `admin@cross-cloud.io` / `password`.