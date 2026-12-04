# Wazuh Server Setup

## 

## Overview

Wazuh was chosen as the SIEM for this lab because it is free, open source, used in real SOCs, ships as a ready-made virtual machine (OVA), and includes a web dashboard out of the box.

## 

## Steps

1. Created a VirtualBox **NAT Network** named `SOCLab` so all lab VMs could communicate on an isolated network while still reaching the internet.
2. Downloaded the official Wazuh **OVA** from the Wazuh documentation site.
3. Imported the OVA via VirtualBox → File → Import Appliance, with:

   * RAM: 4096 MB
   * CPUs: 2
4. Attached the VM's network adapter to `NAT Network → SOCLab`.
5. Started the VM and found its IP address with `ip a` on the console.
6. Set up a **port forwarding rule** on the NAT Network so the dashboard could be reached from the host machine's own browser:

   * Protocol: TCP
   * Host IP: `127.0.0.1`
   * Host Port: `8443`
   * Guest IP: Wazuh VM's internal IP
   * Guest Port: `443`
7. Logged into the dashboard at `https://127.0.0.1:8443`.

