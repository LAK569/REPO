# Metasploitable Baseline 

## Prjoect purpose 
A small homelab exercise to practice reconnaissance, exploitation, and documentation using Kali Li>

## Environment 
- Host OS: POP!_OS 
- Attacker: Kali Linux (VM)
- Target: Metasploitable2 (VM)   
- Network: libvirt NAT 'lab-net' (isolated 

## What this repo contains 
-'scans/' -nmap, enum4linux, nikto, gobuster outputs (text files) 
-'screenshots/' -images showing msfconsole, successful shells, etc
-'notes/' - writeupts and step-bystep findings 
-'vm-config/' - small text notes with VM spects and snapshot names 

## What is not included 
-***PCAP files (.pcap)** and **VM disk images (.qcow2/.vmdk)** are intentionally NOT included in t>
If you need access to large artifacts, contact me or see 'vm-config/storage_links.txt for private >

## Safety & legal 
This lab is for educational purposes only. DO not run these exploits or scans against systems you >

## Reproducing the lab (short) 
1.Create isolated libvirt network 'lab-net' 
2.Import Kali and Metasploitable VMs. 
3.Run 'nmap -sV -sC -p- <TARGET>' and save outputs to 'scans/' 
4.See 'notes/writeup.md for step=by-step commands used in this project 

