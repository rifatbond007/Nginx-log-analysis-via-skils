# Nginx Log Analysis Skills

## Overview
This directory contains Nginx log files for analysis demonstration.

## Log Files
| File | Description |
|------|-------------|
| `nginx_access.log` | HTTP access logs (92 requests) |
| `nginx_error.log` | Error logs (47 entries) |

## Log Format
### Access Log Format
```
$remote_addr - - [$time_local] "$request" $status $bytes_sent "$http_referer" "$http_user_agent"
```

Example:
```
172.17.0.1 - - [17/Apr/2026:11:46:36 +0000] "GET / HTTP/1.1" 200 409 "-" "Mozilla/5.0 ..."
```

### Error Log Format
```
$year/$month/$day [$time] [error] $nginx_pid#$thread: *$$connection $message, client: $ip, server: $server, request: "$request", host: "$host"
```

## Analysis Instructions

### Step 1: Parse Logs
Extract key metrics from logs:
- Total request count
- Status code distribution (200, 404, 405, etc.)
- HTTP method breakdown
- Top endpoints by request count
- User agent distribution

### Step 2: Detect Anomalies
Identify patterns:
- Rapid repeated requests (same endpoint in short time)
- High frequency POST requests (possible abuse)
- Unusual spikes in traffic
- Repeated errors (404, 405)

### Step 3: Reasoning
Analyze what each anomaly indicates:
- Bot activity vs normal traffic
- Misconfiguration vs attack
- Failed API calls vs security scanning

### Step 4: Generate Hypotheses
Document assumptions based on patterns observed.

### Step 5: Recommend Improvements
- Rate limiting configuration
- Authentication/CAPTCHA
- Fix API endpoint methods
- Monitoring alerts

## Commands Used for Analysis
```bash
# Count total requests
wc -l nginx_access.log

# Count HTTP methods
awk -F'"' '{print $2}' nginx_access.log | awk '{print $1}' | sort | uniq -c

# Count status codes
awk -F'"' '{print $3}' nginx_access.log | awk '{print $1}' | sort | uniq -c

# Count endpoints
awk -F'"' '{print $2}' nginx_access.log | awk '{print $2}' | sort | uniq -c

# Count user agents
awk -F'"' '{print $NF}' nginx_access.log | sort | uniq -c
```

## Expected Output Structure

### Summary
Brief overview of findings.

### Metrics
- Total Requests: [count]
- Status Breakdown: [table]

### Pattern Detection
Normal vs abnormal traffic patterns detected.

### Anomaly Detection
Notable anomalies with severity levels.

### Hypothesis
Assumptions based on observed patterns.

### Recommendations
Priority-based actions to improve.

See `skills.md` for complete analysis results.
