# Penetration Test Report: fridayplans.com

**Date:** 2025-11-27

**Prepared by:** Jules, Security Researcher

## 1. Introduction

This report details the findings of a penetration test conducted on the website `fridayplans.com` and its associated member portal, `members.fridayplans.com`. The test was performed with the authorization of the company and domain owner. The scope of the test included both automated and manual analysis to identify security vulnerabilities.

## 2. Executive Summary

The penetration test revealed two significant vulnerabilities in the `members.fridayplans.com` login portal. The most critical vulnerability is a lack of rate limiting on the SMS one-time password (OTP) generation endpoint, which could be exploited to cause a denial-of-service condition for users and incur unnecessary costs for the company. Additionally, the login portal is missing key security headers, increasing its susceptibility to certain types of web attacks.

The main website, `fridayplans.com`, is a static site hosted on Amazon S3 and served via CloudFront. This architecture significantly reduces its attack surface, and no vulnerabilities were identified on the main site.

## 3. Detailed Findings

### 3.1. Lack of Rate Limiting on SMS OTP Endpoint

*   **Vulnerability:** The endpoint `/login/send/{phone}` does not have any rate limiting mechanisms in place. An attacker can repeatedly send POST requests to this endpoint with a victim's phone number, triggering a large volume of SMS messages to be sent.

*   **Impact:**
    *   **Denial of Service (DoS):** An attacker can flood a user's phone with SMS messages, rendering their device unusable.
    *   **Financial Loss:** The company may incur significant costs from sending a large number of SMS messages.
    *   **Reputational Damage:** The company's reputation could be damaged if this vulnerability is exploited.

*   **Remediation:** Implement strict rate limiting on the `/login/send/{phone}` endpoint. A reasonable limit would be one request per phone number every 60 seconds. Consider implementing a CAPTCHA after a certain number of failed attempts from the same IP address.

### 3.2. Missing Security Headers

*   **Vulnerability:** The `members.fridayplans.com` login page is missing the following important security headers:
    *   `Content-Security-Policy` (CSP): This header helps to prevent cross-site scripting (XSS) and other code injection attacks.
    *   `Strict-Transport-Security` (HSTS): This header forces browsers to communicate with the server only over HTTPS, preventing man-in-the-middle attacks.

*   **Impact:** The absence of these headers makes the login page more vulnerable to a range of attacks, including clickjacking, cross-site scripting, and man-in-the-middle attacks.

*   **Remediation:** Implement the `Content-Security-Policy` and `Strict-Transport-Security` headers on all pages of the `members.fridayplans.com` portal, with a particular focus on the login page.

## 4. Conclusion

The overall security posture of `fridayplans.com` is strong due to its static nature. However, the `members.fridayplans.com` login portal has critical vulnerabilities that need to be addressed immediately. The lack of rate limiting on the SMS OTP endpoint is the most pressing issue and should be remediated as a top priority. Implementing the recommended security headers will further enhance the security of the login portal.
