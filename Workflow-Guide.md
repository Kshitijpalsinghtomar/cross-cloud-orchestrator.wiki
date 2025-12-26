### Anatomy of a Workflow
A workflow is a JSON object defining a sequence of steps.
```json
{
  "id": "payment-process",
  "startAt": "validate-user",
  "steps": [
    {
      "id": "validate-user",
      "type": "TASK",
      "provider": "AWS",
      "functionId": "user-auth-v1",
      "fallbackProvider": "GCP", 
      "next": "charge-card"
    },
    {
      "id": "charge-card",
      "type": "TASK",
      "provider": "AWS",
      "functionId": "stripe-charger",
      "fallbackProvider": "Azure",
      "end": true
    }
  ]
}
```
### Concepts
*   **`provider`**: The primary cloud to use (AWS, GCP, Azure).
*   **`fallbackProvider`**: (Optional) The cloud to switch to if the primary fails.
*   **`functionId`**: The identifier of the function to invoke on the cloud provider.
*   **`retryPolicy`**: (Coming Soon) Define backoff strategies.