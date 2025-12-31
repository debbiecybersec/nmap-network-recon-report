# SOC Analyst Notes – Nmap Network Recon

## Target
scanme.nmap.org (45.33.32.156)

## Summary
A network reconnaissance scan was performed using Nmap to identify exposed
services and assess potential attack surface.

The host is reachable and exposes multiple TCP ports, including web services
and a high-risk port historically associated with backdoors.



## Open Ports Observed
 **22/tcp (SSH)** – Remote administration access; common brute-force target
 **80/tcp (HTTP)** – Web service exposed over plaintext HTTP
 **443/tcp (HTTPS)** – Secure web service
 **8080/tcp** – Alternate web/admin interface; often targeted
 **31337/tcp** – High-risk port; commonly associated with backdoors or testing services

All services appear as `tcpwrapped`, indicating firewall or access control
mechanisms are in place, but port visibility remains.



## Security Concerns
 SSH exposure increases brute-force risk if not properly secured
 Multiple web ports expand attack surface
 Port 31337 should be closely monitored or restricted due to its reputation



## Recommended Actions
 Enforce strong authentication and rate-limiting on SSH
 Restrict management interfaces to trusted IPs
 Monitor logs for scanning and brute-force attempts
 Close or firewall unused high-risk ports
