# Windows Victim VM Setup

## 

## Overview

The Windows VM is the endpoint being monitored — it runs the Wazuh agent and Sysmon, and is the target of attacks launched from Kali.

## 

## Windows 11 VM Configuration

* Type: Microsoft Windows, Version: Windows 11 (64-bit)
* RAM: 4096 MB (later reduced to 3072 MB to manage host memory)
* CPUs: 2
* Disk: 64 GB
* **EFI enabled**, **TPM v2.0**, **I/O APIC enabled** (required for Windows 11)
* Paravirtualization Interface: Default
* Video memory: 128 MB

### 

### Install Process

1. Network adapter left **disabled** during installation to avoid setup forcing an online Microsoft account.
2. Installed via Custom: Install Windows only — cleared old partitions from the previous failed attempt and selected the unallocated space.
3. At the account screen, used **Sign-in options → Domain join instead** to create a local account instead of a Microsoft account.
4. Reached the desktop successfully.
5. Took a VirtualBox snapshot (`clean-install`) before making further changes.
6. Re-enabled the network adapter, attached to `NAT Network → SOCLab`.
7. Verified connectivity: `ipconfig` showed a `10.0.2.4` address; `ping 10.0.2.3` received replies.

## 

## Installing the Wazuh Agent

1. Opened the Wazuh dashboard from inside the Windows VM to use the **Deploy new agent** wizard (Server management → Endpoints Summary).
2. Selected Windows (MSI), set the server address to the Wazuh VM's IP, and named the agent `win11-victim`.
3. Ran the generated install command in PowerShell (as administrator).
4. Started the service: `NET START Wazuh`.
5. Confirmed in the dashboard that the agent moved from "never connected" → "disconnected" → **Active**, after confirming the Wazuh manager's services were running and restarting the agent service.

## 

## Key Takeaway

Evaluation ISOs and VM settings matter more than expected — a damaged download or a missing UEFI/TPM setting can cause installs to fail in ways that look like random freezes rather than clear errors.

