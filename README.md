flowchart LR
    A[API Gateway] --> B[Auth Service]

    click A "https://github.com/YOUR_USER/YOUR_REPO#api-gateway" "Routes incoming traffic, handles rate limiting (100 req/m), and SSL termination"
    click B "https://github.com/YOUR_USER/YOUR_REPO#auth-service" "Validates JWT tokens and checks RBAC permissions in Redis"
