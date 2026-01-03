# Auth testing (local)

## Get access token (dev only)
```bash
curl -s -X POST "http://localhost:8081/realms/memory/protocol/openid-connect/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=password" \
  -d "client_id=memory-dev-cli" \
  -d "client_secret=dev-cli-secret" \
  -d "username=test1" \
  -d "password=test1"