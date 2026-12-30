# Caldera incident triage

University coursework in a controlled lab environment. I investigated a simulated intrusion (MITRE Caldera) through SIEM log review of Windows event and Sysmon logs, used targeted filtering to identify the affected hosts, and built a Kibana incident dashboard to support triage.

## What the investigation showed

- Implant activity on two lab hosts, shown here as HOST-A and HOST-B, on September 28, 2026.
- Activity started on HOST-A at 14:57 and on HOST-B at 15:27.
- Network discovery followed, and the implant communicated out over HTTPS.

## Incident dashboard

![Kibana incident dashboard with a summary, host, command and event counts and activity over time](incident-dashboard-full.png)

Host names are replaced with HOST-A and HOST-B.

![Dashboard table of DNS lookup events by time on HOST-A and HOST-B](timeline-two-hosts.png)

DNS lookup panel: nslookup activity over time on the two affected hosts.

## Skills

Elastic Stack (Kibana), SIEM log analysis, Windows event and Sysmon logs, incident triage, dashboarding
