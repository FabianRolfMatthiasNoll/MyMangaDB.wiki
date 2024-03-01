**Generate API:**

```bash
cd frontend/src/api
npx openapi-generator-cli generate -i http://<Address of the Backend>:8000/openapi.json -g typescript-fetch
```