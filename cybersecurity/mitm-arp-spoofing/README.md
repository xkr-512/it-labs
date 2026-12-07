# Man-in-the-Middle

A network security lab using Windows 11 and Debian 13 virtual machines on VMware.

## Objective

Observe how ARP spoofing affects local network traffic and understand the risks of unencrypted HTTP connections.

## Results

Wireshark captures and ARP table comparisons confirmed the change in the gateway's MAC address association. The HTTP test showed that unencrypted form data could be read from captured traffic.

## Tools

VMware, Debian, Windows 11, Wireshark.
