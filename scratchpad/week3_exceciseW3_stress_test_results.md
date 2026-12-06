
labsuser@vscode:~/RAGProject$ curl -X POST http://localhost:8000/ask -H "Content-Type: application/json" -d '{"question": "hi"'
{"detail":[{"type":"json_invalid","loc":["body",17],"msg":"JSON decode error","input":{},"ctx":{"error":"Expecting ',' delimiter"}}]}labsuser@vscode:~/RAGProject$ python -c "import json; print(json.dumps({'question': 'Explain RAG. ' * 385}))" > /tmp/long.json
labsuser@vscode:~/RAGProject$ curl -s -o /dev/null -w 'status %{http_code}\n' \
>   -X POST http://localhost:8000/ask -H "Content-Type: application/json" -d @/tmp/long.json

status 200



labsuser@vscode:~/RAGProject$ python scripts/stress_test.py --requests 10 --concurrent 10
Stress test: 10 requests, up to 10 concurrent
────────────────────────────────────────────────────────────

Total wall time:   28.78s
Successes:         10 / 10
Effective req/s:   0.35

Latency (successful requests):
  min:   2.72s
  p50:   19.69s
  p95:   28.78s
  max:   28.78s


  
