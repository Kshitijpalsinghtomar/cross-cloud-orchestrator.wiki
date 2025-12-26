
Base URL: `http://localhost:3000`
### Workflows
#### `POST /executions`
Submit a new workflow for execution.
**Body:**
```json
{
  "workflow": { ... }, 
  "input": { "userId": 123 }
}
```
#### `GET /executions`
List all past and current executions.
#### `GET /executions/:id`
Get full details and step-history of a specific execution.
### System
#### `GET /health`
Returns the status of all connected cloud providers.
#### `GET /dashboard/summary`
Aggregates health, analytics, and resource usage into a single view.
#### `POST /admin/chaos`
**Admin Only**. Toggle a simulated outage for testing.
```json
{
  "provider": "AWS",
  "isDown": true
}