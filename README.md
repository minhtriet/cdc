```mermaid
flowchart LR
    A[API Gateway] --> B[Auth Service]

    click A "https://github.com/minhtriet/cdc#api-gateway" "Routes incoming traffic, handles rate limiting (100 req/m), and SSL termination"
    click B "https://github.com/minhtriet/cdc#auth-service" "Validates JWT tokens and checks RBAC permissions in Redis"
```


## System Architecture
*(Click any node to jump to its details)*

```mermaid
flowchart LR
    A[API Gateway] --> B[Auth Service]
    B --> C[(User DB)]

    click A "https://github.com/minhtriet/cdc#api-gateway"
    click B "https://github.com/minhtriet/cdc#auth-service"
    click C "https://github.com/minhtriet/cdc#user-database"
```

---

### Node Details

<details id="api-gateway">
<summary><b>1. API Gateway</b> (Click to expand)</summary>

* **Role:** Routes incoming REST/GraphQL traffic.
* **Details:** Handles rate limiting (100 req/min) and SSL termination before forwarding requests.
</details>

<details id="auth-service">
<summary><b>2. Auth Service</b> (Click to expand)</summary>

* **Role:** Validates user sessions.
* **Details:** Verifies JWT signatures and checks RBAC permissions against Redis cache.
</details>

<details id="user-database">
<summary><b>3. User Database</b> (Click to expand)</summary>

* **Role:** Primary persistent storage.
* **Details:** PostgreSQL 16 cluster storing user profiles, hashed credentials, and audit logs.
</details>
