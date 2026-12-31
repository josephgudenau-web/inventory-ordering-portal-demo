# Workflow Architecture

```mermaid
flowchart TD
    A[Inventory Master] --> B[Location Ordering Tabs]
    B --> C[Order Request]
    C --> D[Central Orders Queue]
    D --> E{Review}
    E -->|Approved| F[Fulfillment]
    E -->|Denied| G[Denied Request Record]
    F --> H[Order History]
    G --> H
```

## Components

- **Inventory Master:** central catalog and available quantity reference.
- **Location tabs:** separate ordering interface for each generic location.
- **Orders Queue:** central intake and review record.
- **Orders History:** record of request outcomes.
- **Settings:** documentation for the sanitized demo environment.

This diagram describes the high-level process. It is not a representation of live API calls or the exact implementation details of the original Apps Script.
