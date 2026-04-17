# Log Analysis Skills Demonstration

## Summary

Analysis of Nginx access (92 requests) and error logs (47 entries) from a development server reveals significant issues: high error rate (75% of requests returned 404/405), possible API enumeration activity from a Postman client, and a critical Nginx misconfiguration causing file path errors. The server appears to be a misconfigured development environment with incomplete endpoint implementation.

## Metrics

### Total Requests: 92

### Status Breakdown
| Status Code | Count | Percentage |
|-------------|-------|------------|
| 404 | 47 | 51.1% |
| 405 | 22 | 23.9% |
| 304 | 18 | 19.6% |
| 200 | 5 | 5.4% |

### HTTP Method Distribution
| Method | Count |
|--------|-------|
| GET | 56 |
| PUT | 15 |
| POST | 14 |
| DELETE | 7 |

### Top Endpoints by Request Count
| Endpoint | Count | Status |
|----------|-------|--------|
| / | 17 | 200/304 |
| /profile | 16 | 405 |
| /sign-up | 13 | 404/405 |
| /user | 8 | 404/405 |
| /image | 8 | 404 |
| /style.css | 6 | 200/304 |
| /payment | 6 | 404 |
| /history | 6 | 404 |
| /student | 5 | 404 |
| /login | 3 | 404 |
| /admin | 3 | 404 |

### User Agent Distribution
| User Agent | Count | Behavior |
|------------|-------|----------|
| Mozilla/5.0 (Firefox) | 56 | Normal browser activity |
| PostmanRuntime/7.39.1 | 31 | Automated API testing |

---

## Pattern Detection

### Normal Traffic Patterns
- Browser activity (Firefox): 56 requests to / and /style.css with 200/304 responses
- 18 304 responses show proper client-side caching is functional
- All traffic from 172.17.0.1 (localhost/Docker)

### Error Patterns
- 404 Not Found: 47 requests to 10 different invalid endpoints
- 405 Method Not Allowed: 22 requests - endpoints exist but don't support the HTTP method

### Repeated Request Patterns
- /payment: 6 rapid requests within 20 seconds
- /image: 8 rapid requests within 2 seconds
- /sign-up: 13 requests (GET + POST)
- /profile: 15 rapid PUT requests
- /user: 7 rapid DELETE requests

---

## Anomaly Detection

### 1. API Endpoint Enumeration (HIGH SEVERITY)
Postman client making 31 rapid requests systematically testing API endpoints with various HTTP methods. Timeline shows:
- 19:33:07-19:33:11: Testing /payment with GET (6 requests)
- 19:33:23-19:33:36: Testing /image with GET (8 requests)
- 19:40:29-19:42:08: Testing /history, /sign-up (POST), /profile (PUT), /user (DELETE)

Pattern suggests someone enumerating available API routes - likely a developer testing an API.

### 2. Rapid Repeated Requests (MEDIUM SEVERITY)
Same endpoint requested multiple times within seconds. Could indicate:
- Client-side retry logic
- Automated testing script
- Brute-force attempt
- Misconfigured API client

### 3. Nginx Misconfiguration (CRITICAL)
Error log shows nginx attempting to serve files from /etc/nginx/sites/{endpoint} instead of proper application path. Root cause: missing location blocks or incorrect root directive.

### 4. Method Not Allowed Errors (MEDIUM SEVERITY)
22 requests returned 405 - PUT to /profile (15 times) and DELETE to /user (7 times). Either backend API not implemented or nginx blocking methods not explicitly allowed.

### 5. Unusual Endpoint Access (LOW SEVERITY)
Single request to /rifatbroh - possible username enumeration or typo.

---

## Hypothesis

### Hypothesis 1: Developer Testing API Endpoints
**Confidence: HIGH**
Postman client systematically testing REST endpoints - likely a developer testing an API that hasn't been fully implemented.

### Hypothesis 2: Automated Security Scanning
**Confidence: MEDIUM**
The request pattern could indicate vulnerability scanning, though Postman suggests manual testing.

### Hypothesis 3: Nginx Configuration Drift
**Confidence: HIGH**
Server was configured incorrectly - default/template configuration left in place.

### Hypothesis 4: Intentional 405 Responses
**Confidence: LOW**
Could be security measure or unimplemented functionality.

---

## Recommendations

### Immediate Actions (Priority 1)

1. Fix Nginx Configuration
   - Define proper location blocks for all expected endpoints
   - Fix root/alias directives pointing to /etc/nginx/sites/
   - Add proxy_pass to backend if serving dynamic content

2. Implement Missing Endpoints
   - Create handlers for /payment, /history, /sign-up, /user, /profile
   - Return appropriate responses instead of 404

### Security Improvements (Priority 2)

3. Implement Rate Limiting
   - Apply rate limits to API endpoints
   - Stricter limits on write operations (POST/PUT/DELETE)

4. Add Monitoring & Alerts
   - Alert on error rate > 10% sustained for 5 minutes
   - Alert on 405/404 spikes
   - Dashboard for request rate by endpoint

### Best Practices (Priority 3)

5. API Documentation
   - Document available endpoints and supported methods
   - Return consistent error responses
   - Implement proper OPTIONS handling

6. Authentication
   - Protect sensitive endpoints (/admin, /user)
   - Add rate limiting to authentication endpoints

---

## Conclusion

This Nginx server has a 75% error rate indicating significant misconfiguration. The combination of nginx serving from wrong path, systematic API testing with Postman, and rapid repeated requests suggests this is a development server where an API is being actively developed but not yet properly configured. Recommended next steps: fix Nginx configuration, implement expected API endpoints, add monitoring before production deployment.
