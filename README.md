## 🛡️ Cybersecurity Homelab

A virtualized cybersecurity lab built using Proxmox and VMware to simulate an enterprise-style infrastructure. This project focuses on practicing both offensive and defensive security techniques in a controlled environment. The lab includes vulnerable machines, monitoring tools, and security controls used to analyze attacks and strengthen system defenses.

## 📦 Technologies

- `Proxmox`
- `VMware`
- `Kali Linux`
- `Metasploit`
- `Wireshark`
- `Splunk`
- `Suricata`
- `NIST / CIS Security Frameworks`

## 🦄 Features

Here's what you can do with this cybersecurity homelab:

- **Virtualized Infrastructure:** Multiple virtual machines run within Proxmox and VMware to simulate an enterprise network environment.

- **Network Segmentation:** Isolated network segments help replicate real-world infrastructure and allow safe testing of security tools.

- **Penetration Testing:** Kali Linux and Metasploit are used to perform penetration testing against intentionally vulnerable machines.

- **Traffic Analysis:** Wireshark captures and analyzes network traffic to better understand how attacks appear at the packet level.

- **Log Monitoring:** Splunk collects and aggregates logs from different systems, making it possible to investigate security events and suspicious activity.

- **Intrusion Detection:** Snort and Suricata monitor network traffic and detect potential threats or unusual behavior.

- **System Hardening:** Firewall rules and security configurations are implemented following NIST and CIS security frameworks.

## 👩🏽‍🍳 The Process

<img width="2098" height="889" alt="image" src="https://github.com/user-attachments/assets/ef03bccf-84d3-4c66-ba01-0bdbbdddfe69" />


I started by creating a virtualized lab environment using Proxmox and VMware. This allowed me to run multiple virtual machines and simulate an enterprise-style network while keeping everything isolated from my main system.

Next, I configured network segmentation to separate different systems and create a more realistic infrastructure. I deployed machines such as Kali Linux for penetration testing and intentionally vulnerable targets to practice identifying and exploiting weaknesses.

After the lab environment was built, I conducted penetration testing using Metasploit from Kali Linux to simulate attacks against the vulnerable systems. This helped me better understand how attackers exploit vulnerabilities and move through a network.

To observe and analyze activity, I captured network traffic with Wireshark and examined how attacks appear in real network packets. I also configured Splunk to collect and aggregate logs from multiple systems so I could investigate events and monitor security activity across the environment.

Finally, I focused on strengthening the systems by implementing firewall rules and deploying intrusion detection systems such as Snort and Suricata. I followed security recommendations from NIST and CIS frameworks to improve system security and better understand defensive practices.

Throughout the project, I documented configurations and findings so the environment could be recreated or expanded in the future.

## 📚 What I Learned

During this project, I gained hands-on experience with both offensive and defensive cybersecurity practices.

### 🧠 Virtual Lab Environments

- **Infrastructure Simulation:** Learned how to create a realistic enterprise-style network using virtualization platforms.

### 🔍 Penetration Testing

- **Attack Simulation:** Practiced identifying and exploiting vulnerabilities using Kali Linux and Metasploit.

### 📡 Network Traffic Analysis

- **Packet Inspection:** Used Wireshark to analyze network traffic and understand how malicious activity appears on a network.

### 📊 Security Monitoring

- **Log Investigation:** Configured Splunk to centralize logs and investigate security events across multiple systems.

### 🛡️ Defensive Security

Threat Detection: Implemented intrusion detection systems such as Snort and Suricata to monitor suspicious traffic.

## 📈 Overall Growth

This project helped me better understand how offensive testing, monitoring, and defensive security work together. Building and managing the homelab improved my knowledge of network security, threat detection, and system hardening in a practical environment.

<img width="1925" height="1055" alt="image" src="https://github.com/user-attachments/assets/121e94aa-c0da-4c7c-a854-95075c7411c7" />


## 💭 How can it be improved?

- Add additional vulnerable machines to simulate more attack scenarios.

- Expand the network architecture to simulate larger enterprise environments.

- Implement automated alerting and incident response workflows.

- Integrate additional monitoring tools such as Zeek or Elastic Stack.

- Develop custom detection rules for the IDS systems.
