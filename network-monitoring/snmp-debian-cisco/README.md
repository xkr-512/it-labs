# SNMP monitoring on Debian and Cisco

[Read the procedure in French (PDF, 12 pages)](Procedure_Supervision_SNMP_Debian_Cisco.pdf)

## Objective

Use a Debian monitoring server to collect SNMP notifications from a Linux host and a physical Cisco switch.

## Results

- **Debian:** Stopping SSH triggered an SNMP notification. When a file exceeded its size limit, a Bash script processed the notification and sent an email to Mailtrap.
- **Cisco:** The monitoring server received Syslog messages for interface changes. A Wireshark capture confirmed the SNMP notification for the creation of VLAN 50.
- **Access control:** SNMP GET and SET requests from two hosts verified which objects each host could read or modify through the configured ACLs and MIB views.

The test port had no physical link, so the linkDown and linkUp notifications remain unverified.

## Tools

VMware, Debian, Net-SNMP, Bash, msmtp, Mailtrap, Cisco IOS, Minicom, rsyslog and Wireshark.
