### High-Level Design
The system is composed of a core **TypeScript Engine** supported by specialized microservices in other languages.
#### The "Meta" Layer
The orchestrator sits *above* cloud providers. It does not replace AWS Lambda or Google Cloud Functions; it invokes them.
```mermaid
graph TD
    User-->|Submit Workflow| API[API Gateway]
    API-->Engine[Workflow Engine]
    
    Engine-->|Attempt 1| AWS[AWS Adapter]
    Engine-->|Attempt 2| GCP[GCP Adapter]
    
    AWS--x|Failure| AWS_Cloud(AWS Lambda)
    GCP-->|Success| GCP_Cloud(Google Cloud Functions)
```
#### Microservices Ecosystem
*   **Core Engine (TypeScript)**: State machine and execution logic.
*   **Analytics (Python)**: Processes execution logs to find trends.
*   **Resource Monitor (Go)**: Tracks CPU/Memory usage of the host.
*   **Health Checker (Rust)**: Performs high-concurrency ping checks.
*   **Notifications (C#)**: Enterprise-grade alerting via Email/SMS.