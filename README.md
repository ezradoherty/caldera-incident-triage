# Caldera incident triage

University coursework in a controlled lab environment. I triaged a simulated intrusion (MITRE Caldera) using Windows event and Sysmon logs, and built an incident dashboard in Kibana.

## What I found

- Implant activity on two lab hosts, shown here as HOST-A and HOST-B, on September 28, 2026.
- Activity started on HOST-A at 14:57 and on HOST-B at 15:27.
- Network discovery followed, and the implant communicated out over HTTPS.

## Incident dashboard

![Kibana dashboard panels with host, command and event counts and activity over time](triage-dashboard-panels.png)

Host names are replaced and sensitive values are blacked out.
