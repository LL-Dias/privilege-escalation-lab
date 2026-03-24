# Privilege Escalation Lab — From Initial Access to Root

## Overview
This project demonstrates a full post-exploitation scenario, where initial access to a compromised system is leveraged to achieve privilege escalation.

Starting from a low-privileged shell, the objective was to identify misconfigurations and escalate privileges to root, simulating a real-world attack path used in penetration testing.

---

## Lab Environment

- Attacker Machine: Kali Linux
- Target Machine: Metasploitable2
- Virtualization: VirtualBox
- Network: Host-Only Adapter

---

## Tools Used

- Nmap
- Metasploit Framework
- Linux Enumeration Commands
- VirtualBox

---

## Initial Access

Initial access to the target machine was obtained through exploitation of a vulnerable service (vsftpd 2.3.4), resulting in a limited shell.

---

## Enumeration

Once access was established, system enumeration was performed to identify potential privilege escalation vectors.

Commands used:

```bash
whoami
id
uname -a
```

---

## Key Findings

- Limited user privileges
- Presence of SUID binaries on the system

---

## SUID Analysis

SUID (Set User ID) binaries were identified using the following command:
```bash
find / -perm -4000 2>/dev/null
```
![nmap-suid](https://github.com/user-attachments/assets/8f9fad7a-a41f-4864-916b-39851f79fdc1)

---

## Key Findings
- Nmap binary with SUID permission enabled

This configuration is dangerous, as it allows the binary to be executed with elevated privileges.


---

## Exploitation

The privilege escalation was achieved by abusing the SUID-enabled Nmap binary:
```bash
nmap --interactive
```
Inside interactive mode:
```bash
!sh
```

---

## Proof of Privilege Escalation

After executing the exploit, root access was obtained.
```bash
whoami
```

![privilege-escalation](https://github.com/user-attachments/assets/6dd4fc85-a85c-4c32-a321-954d28e5d151)

---

## Impact
An attacker with initial access could:

- Escalate privileges to root
- Gain full control over the system
- Access and modify sensitive data
- Maintain persistence within the environment

---

## Mitigation
- Remove unnecessary SUID permissions from binaries
- Apply principle of least privilege
- Regularly audit system permissions
- Monitor unusual privilege escalation activity


---

## Conclusion

This lab highlights how misconfigured permissions can lead to full system compromise, even when initial access is limited.

Privilege escalation remains a critical phase in penetration testing and a major risk in poorly secured environments.
