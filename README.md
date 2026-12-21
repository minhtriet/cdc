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

### <details><summary>API Gateway</summary>
* **Role:** Routes incoming REST/GraphQL traffic.
* **Details:** Handles rate limiting (100 req/min) and SSL termination before forwarding requests.
</details>

### <details><summary>Auth Service</summary>
* **Role:** Validates user sessions.
* **Details:** Verifies JWT signatures and checks RBAC permissions against Redis cache.
</details>


**Doesn't work**
<details id="user-database">
<summary><b>3. User Database</b> (Click to expand)</summary>

* **Role:** Primary persistent storage.
* **Details:** PostgreSQL 16 cluster storing user profiles, hashed credentials, and audit logs.
</details>
