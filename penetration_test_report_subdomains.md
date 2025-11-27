# Penetration Test Report: grafana.fridayplans.com and traefik.fridayplans.com

**Date:** 2025-11-27

**Prepared by:** Jules, Security Researcher

## 1. Introduction

This report details the findings of a penetration test conducted on the subdomains `grafana.fridayplans.com` and `traefik.fridayplans.com`. The test was performed with the authorization of the company and domain owner. The scope of the test included information gathering, automated and manual analysis, and online vulnerability research.

## 2. Executive Summary

The penetration test identified a potentially high-severity vulnerability in the Grafana instance running on `grafana.fridayplans.com`. The instance is running version 10.1.4, which is known to be vulnerable to a denial-of-service attack (CVE-2023-49568). No vulnerabilities were identified on the Traefik instance, but the lack of a version number makes it difficult to assess its security posture definitively.

## 3. Detailed Findings

### 3.1. Grafana Denial-of-Service Vulnerability (CVE-2023-49568)

*   **Vulnerability:** The Grafana instance at `grafana.fridayplans.com` is running version 10.1.4. This version is vulnerable to CVE-2023-49568, a denial-of-service vulnerability that can be triggered by specially crafted responses from a Git server.

*   **Impact:** If the Grafana instance is the Enterprise version and is connected to a Git server, an attacker could potentially crash the application, making it unavailable to legitimate users.

*   **Remediation:** Upgrade the Grafana instance to version 10.1.7 or later.

### 3.2. Traefik Version Undetermined

*   **Finding:** The Traefik instance at `traefik.fridayplans.com` does not disclose its version number. This makes it difficult to determine if the instance is vulnerable to any known exploits.

*   **Impact:** Without a version number, it is impossible to know if the Traefik instance is affected by any of the known vulnerabilities in the software. This could leave the instance open to attack.

*   **Remediation:** Ensure that the Traefik instance is kept up-to-date with the latest security patches.

## 4. Conclusion

The Grafana instance at `grafana.fridayplans.com` should be upgraded immediately to mitigate the risk of a denial-of-service attack. While no vulnerabilities were found on the Traefik instance, it is recommended to keep it updated to the latest version to prevent any potential future attacks.
