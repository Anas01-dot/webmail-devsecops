# Webmail DevSecOps — Performance Test Report

**Date:** 2026-12-07  
**Tool:** Grafana k6 v2.3.0  
**Target:** Roundcube Webmail (`http://localhost:8080`)

## 1. Objective

Evaluate the HTTP response performance and availability of the Roundcube application under a controlled load using Grafana k6.

## 2. Test Configuration

- Maximum virtual users: 10
- Test duration: 90 seconds
- Target: `http://localhost:8080`
- Request method: HTTP GET
- Virtual users follow a progressive ramp-up and ramp-down scenario.

### Load stages

| Duration | Target VUs |
|---|---:|
| 10 seconds | 5 |
| 30 seconds | 5 |
| 10 seconds | 10 |
| 30 seconds | 10 |
| 10 seconds | 0 |

## 3. Acceptance Thresholds

| Metric | Threshold |
|---|---|
| HTTP request failure rate | Below 5% |
| HTTP response duration p95 | Below 1000 ms |

## 4. Test Results

| Metric | Observed result |
|---|---:|
| Total HTTP requests | 596 |
| Request rate | 6.60 requests/s |
| Average response time | 13.26 ms |
| Minimum response time | 9.38 ms |
| Maximum response time | 49.98 ms |
| p90 response time | 16.96 ms |
| p95 response time | 19.17 ms |
| HTTP failure rate | 0% |
| Successful checks | 596 |
| Failed checks | 0 |
| Maximum virtual users | 10 |

## 5. Results Analysis

Both acceptance thresholds were satisfied.

- The HTTP failure rate was 0%.
- The p95 response time was approximately 19.17 ms, below the 1000 ms threshold.
- All 596 HTTP status checks succeeded.
- The application returned HTTP 200 during the test.

The Grafana monitoring dashboard also displayed CPU, memory, network traffic and Webmail availability metrics during the monitoring period.

## 6. Conclusion

The initial load test was successful. Roundcube handled the simulated workload of up to 10 virtual users without HTTP failures and with low response times.

This test provides an initial performance baseline for the Webmail application.

## 7. Limitations

- The test targets the Roundcube homepage only.
- It does not simulate authenticated users, mailbox operations or email sending.
- A maximum of 10 virtual users is not sufficient to determine the application's maximum capacity.
- Grafana observations are not a precise measurement of resource consumption attributable exclusively to this test.

Further tests with higher concurrency and authenticated user workflows are recommended.
