# Deployment Information

## Public URL
https://k5-day14-agent-szvy.onrender.com

## Platform
Render (gói miễn phí). Railway đã hết trial nên không dùng được; file `railway.toml` vẫn có trong repo nhưng không deploy.

Cấu hình: `06-lab-complete/render.yaml` (Blueprint), gồm:
- Web service `k5-day14-agent`: build từ `06-lab-complete/Dockerfile`, health check `/health`
- Key Value (Redis) `agent-redis`: gói miễn phí, chỉ truy cập nội bộ từ agent

Lưu ý gói miễn phí: service sẽ ngủ sau khoảng 15 phút không có request, request đầu tiên sau đó có thể chậm vài chục giây.

## Test Commands

### Health Check
```bash
curl https://k5-day14-agent-szvy.onrender.com/health
# Expected: {"status":"ok"}
```

### Readiness Check
```bash
curl https://k5-day14-agent-szvy.onrender.com/ready
# Expected: {"status":"ready"}
```

### API Test không có key (phải bị từ chối)
```bash
curl -i -X POST https://k5-day14-agent-szvy.onrender.com/ask \
  -H "Content-Type: application/json" \
  -d '{"question":"Hello"}'
# Expected: HTTP 401
```

### API Test có key
```bash
curl -i -X POST https://k5-day14-agent-szvy.onrender.com/ask \
  -H "X-API-Key: $AGENT_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"question":"Hello"}'
# Expected: HTTP 200
```

Key thật không được ghi trong tài liệu này. Đặt biến `AGENT_API_KEY` trong terminal trước khi chạy lệnh.

## Environment Variables Set
Đặt trên Render (tab Environment của service):
- `ENVIRONMENT` = `production`
- `AGENT_API_KEY` = tự sinh bởi Render (`generateValue`), không ghi trong repo
- `REDIS_URL` = liên kết tự động tới Key Value `agent-redis` (`fromService`)
- `RATE_LIMIT_PER_MINUTE` = `10`
- `DAILY_BUDGET_USD` = `1.0`

`PORT` do Render cấp tự động, Dockerfile đọc biến này.

## Screenshots
- [Deployment dashboard](screenshots/dashboard.png)
- [Service running](screenshots/running.png)
- [Test results](screenshots/test.png)
