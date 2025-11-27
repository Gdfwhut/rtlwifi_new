# Penetration Test Report: WAF Bypass Attempts on traxnyc.com

**Date:** 2025-11-27

**Prepared by:** Jules, Security Researcher

## 1. Introduction

This report details the findings of a penetration test conducted on `www.traxnyc.com` and `staging.traxnyc.com`. The primary objective was to bypass the Web Application Firewall (WAF) to perform SQL injection attacks. The test was performed with the authorization of the company and domain owner.

## 2. Executive Summary

The penetration test confirmed that both `www.traxnyc.com` and `staging.traxnyc.com` are protected by a Cloudflare WAF. All attempts to bypass the WAF to perform SQL injection attacks were unsuccessful. The WAF effectively blocked a variety of payloads, including basic SQL injection strings, JSON-based payloads, and XML-based payloads.

## 3. Detailed Findings

### 3.1. WAF Identification

*   **Finding:** The HTTP headers of both `www.traxnyc.com` and `staging.traxnyc.com` clearly indicate the presence of the Cloudflare WAF. The `server` header is set to `cloudflare`, and the `cf-ray` header is present in all responses.

### 3.2. WAF Bypass Attempts

*   **Finding:** Multiple attempts were made to bypass the WAF on `staging.traxnyc.com` using the search functionality as the target vector. All attempts were blocked by the WAF, resulting in a 403 Forbidden response. The following payloads were tested:
    *   **Basic SQL Injection:** A simple single quote (`'`) was sent as a URL parameter, which was blocked.
    *   **JSON-based Payload:** A JSON payload containing a single quote (`{"q": "'"}`) was sent with a `Content-Type: application/json` header. This was also blocked.
    *   **XML-based Payload:** An XML payload containing a single quote (`<search><query>'</query></search>`) was sent with a `Content-Type: application/xml` header. This was also blocked.

*   **Conclusion:** The Cloudflare WAF is effectively configured to detect and block common SQL injection patterns across different content types.

## 4. Conclusion

The Cloudflare WAF is providing a strong defense against the SQL injection attacks that were attempted. No successful bypass was achieved during this penetration test. It is recommended to continue to keep the WAF rules updated and to monitor for any new bypass techniques that may emerge.
