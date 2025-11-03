# API Documentation

This document describes the available endpoints and API structure for the WikiTestRepo application.

## Base URL

```
http://localhost:3001
```

## API Overview

The application currently serves static content through Express.js middleware. Below is the complete API surface area.

## Endpoints

### GET /

Serves the main application HTML page.

**Request:**
```http
GET / HTTP/1.1
Host: localhost:3001
```

**Response:**
```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Content-Length: 1397

<!DOCTYPE html>
<html lang="en">
...
</html>
```

**Status Codes:**
- `200 OK` - Successfully returns the HTML page
- `500 Internal Server Error` - Server error occurred

**Example using cURL:**
```bash
curl http://localhost:3001/
```

**Example using JavaScript Fetch:**
```javascript
fetch('http://localhost:3001/')
  .then(response => response.text())
  .then(html => console.log(html))
  .catch(error => console.error('Error:', error));
```

## Request/Response Flow

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Request                           │
└─────────────────────────────────────────────────────────────┘
                           │
                           │ GET /
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    Express Router                            │
│                                                              │
│  1. Receive HTTP Request                                    │
│  2. Parse Request Headers                                   │
│  3. Match Route Pattern                                     │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                 Static File Middleware                       │
│                                                              │
│  1. Resolve file path                                       │
│  2. Check file exists                                       │
│  3. Read file content                                       │
│  4. Set Content-Type header                                 │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                   Response Headers                           │
│                                                              │
│  Content-Type: text/html                                    │
│  Content-Length: <size>                                     │
│  ETag: "<hash>"                                             │
│  Cache-Control: public, max-age=0                           │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    Response Body                             │
│                                                              │
│  HTML content of index.html                                 │
└─────────────────────────────────────────────────────────────┘
```

## Response Headers

The server automatically sets the following headers:

| Header | Value | Description |
|--------|-------|-------------|
| `Content-Type` | `text/html; charset=utf-8` | MIME type of response |
| `Content-Length` | `<bytes>` | Size of response body |
| `ETag` | `"<hash>"` | Entity tag for caching |
| `X-Powered-By` | `Express` | Server framework |

## Error Responses

### 404 Not Found

When requesting a non-existent route:

**Request:**
```http
GET /nonexistent HTTP/1.1
Host: localhost:3001
```

**Response:**
```http
HTTP/1.1 404 Not Found
Content-Type: text/html

Cannot GET /nonexistent
```

### 500 Internal Server Error

If the server encounters an error:

**Response:**
```http
HTTP/1.1 500 Internal Server Error
Content-Type: text/html

Internal Server Error
```

## Future API Endpoints (Planned)

The following endpoints could be added in future versions:

### GET /api/status

Health check endpoint.

```http
GET /api/status HTTP/1.1
```

**Response:**
```json
{
  "status": "ok",
  "version": "1.0.0",
  "uptime": 3600
}
```

### GET /api/info

Application information endpoint.

```http
GET /api/info HTTP/1.1
```

**Response:**
```json
{
  "name": "WikiTestRepo",
  "version": "1.0.0",
  "description": "Simple frontend application",
  "environment": "development"
}
```

### POST /api/feedback

Submit user feedback.

```http
POST /api/feedback HTTP/1.1
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "message": "Great app!"
}
```

**Response:**
```json
{
  "success": true,
  "id": "feedback-123"
}
```

## API Extension Diagram

```
Current State                    Future State
─────────────                    ────────────

    GET /                           GET /
      │                              │
      └─ index.html                  ├─ index.html
                                     │
                                     GET /api/status
                                     │
                                     GET /api/info
                                     │
                                     POST /api/feedback
                                     │
                                     GET /api/health
                                     │
                                     GET /api/metrics
```

## Middleware Stack

```
Request Flow Through Middleware:

┌────────────────────────┐
│   Incoming Request     │
└───────────┬────────────┘
            │
            ▼
┌────────────────────────┐
│  Express.json()        │  ← Parse JSON body (if added)
└───────────┬────────────┘
            │
            ▼
┌────────────────────────┐
│  Express.static()      │  ← Serve static files
└───────────┬────────────┘
            │
            ▼
┌────────────────────────┐
│  Route Handler         │  ← Match GET /
└───────────┬────────────┘
            │
            ▼
┌────────────────────────┐
│  Send Response         │
└────────────────────────┘
```

## Testing the API

### Using cURL

```bash
# Get the main page
curl -i http://localhost:3001/

# Get with verbose output
curl -v http://localhost:3001/

# Test 404
curl -i http://localhost:3001/invalid
```

### Using Postman

1. Create a new GET request
2. Set URL to `http://localhost:3001/`
3. Send request
4. View HTML response

### Using Browser DevTools

1. Open browser to `http://localhost:3001`
2. Open DevTools (F12)
3. Go to Network tab
4. Refresh page
5. Inspect request/response details

## Rate Limiting

Currently, there is no rate limiting implemented. For production use, consider adding:

```javascript
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100 // limit each IP to 100 requests per windowMs
});

app.use(limiter);
```

## CORS Configuration

The application currently doesn't set CORS headers. To enable cross-origin requests:

```javascript
const cors = require('cors');
app.use(cors());
```

## Security Considerations

- No authentication/authorization implemented
- HTTPS should be used in production
- Add helmet.js for security headers
- Implement input validation for future endpoints
- Add rate limiting to prevent abuse

---
[Back to Home](Home) | [Architecture](Architecture) | [Deployment Guide](Deployment-Guide)
