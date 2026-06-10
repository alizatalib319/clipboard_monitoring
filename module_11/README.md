# Module 11: Clipboard Monitoring

## Security Concept
**Detect copy-paste data leakage**

## Endpoints to Implement
```
POST /api/module11/clipboard-event
GET  /api/module11/risk-data
```

## What Security Problem Does This Solve?
The security problem is data leakage and cheating during online examinations. Students may copy exam questions and share them externally or paste answers obtained from unauthorized sources. Clipboard monitoring helps detect such suspicious behavior.

## What Attack Does This Prevent?
It helps prevent academic cheating and unauthorized information transfer. It does not completely stop the attack, but it detects and records suspicious copy-paste activity so that administrators can investigate.

## How Is It Implemented?
_[Fill in by your group]_

## Setup
```bash
pip install -r requirements.txt
python app.py
```

## Testing
```bash
# Health check
curl http://localhost:5011/api/module11/health

# Test with JWT (get token from Module 1 first)
curl -H "Authorization: Bearer <your_token>" http://localhost:5011/api/module11/your-endpoint
```
