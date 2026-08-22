# Mem0 Smoke Test Report

**Date:** 2026-08-22 14:03 CST  
**Host:** Betelgeuse (100.102.220.1)  
**Tested by:** Agnes (Warp Agent)

## Test Results

| # | Test | Status | Details |
|---|------|--------|---------|
| 1 | Container Status | ✅ PASS | All 3 mem0 containers running |
| 2 | Dashboard Health | ✅ PASS | `/api/health` returns `{"status":"ok"}` |
| 3 | Setup Complete | ✅ PASS | `needsSetup: false` |
| 4 | Authentication | ✅ PASS | Login successful, tokens generated |
| 5 | User Info | ✅ PASS | Wolfgang (administrator@wolfgang.tw), role=admin |
| 6 | CORS Headers | ✅ PASS | 2 Access-Control headers present |
| 7 | Ollama Integration | ✅ PASS | 3 models available on Procyon |
| 8 | Memory Config | ✅ PASS | LLM: ollama, Embedder: ollama |

## Service Status

### Containers
- `mem0-dev-mem0-dashboard-1`: Up 3 hours (healthy) - port 3001
- `mem0-dev-mem0-1`: Up 3 hours - port 8888
- `mem0-dev-postgres-1`: Up 8 hours (healthy) - port 8432

### Admin Account
- Email: `administrator@wolfgang.tw`
- Password: `m3m0-admin-2026!`
- Role: admin

### Ollama Models (Procyon via Tailscale)
1. nomic-embed-text:latest
2. qwen2.5-coder:14b
3. qwen2.5vl:7b

### Configuration
- LLM Provider: ollama
- Embedder Provider: ollama
- LLM Model: qwen2.5-coder:14b
- Embedder Model: nomic-embed-text (768-dim)
- Auth: AUTH_DISABLED=true
- Dashboard URL: http://100.102.220.1:3001

## Known Fixes Applied

1. **CORS Configuration**: Fixed to accept Tailscale IP origins
2. **Rewrite Rules**: Added `/api/auth/*` route to proxy auth endpoints
3. **Secure Cookie Flag**: Disabled Secure flag for HTTP dashboard (bug fix in `route.ts`)
4. **BaseURL**: Changed axios baseURL from `http://localhost:8888` to `""` (relative)

## Conclusion

All 8 smoke tests passed. Mem0 is fully operational.
