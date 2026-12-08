
# 🔐 CyberLabs – Cybersecurity Practical Laboratories

A comprehensive collection of practical cybersecurity laboratories, technical experiments, and security-related projects developed to explore offensive and defensive security concepts through hands-on activities.

This repository brings together a series of independent laboratories covering different areas of cybersecurity, including network attacks, system security, password security, remote access mechanisms, keystroke monitoring, and virtualised testing environments.

Each laboratory is designed to provide practical insight into specific cybersecurity concepts, combining theoretical foundations with technical implementation, experimentation, and documentation.

The primary goal is to develop a deeper understanding of how security mechanisms work, how vulnerabilities can be exploited in controlled environments, and how potential threats can be identified and mitigated.

## 🎯 Project Objectives

CyberLabs was created to strengthen practical knowledge of cybersecurity through experimentation, technical research, and the implementation of different security-related techniques.

Rather than focusing exclusively on theoretical concepts, this repository aims to demonstrate how cybersecurity principles can be applied in realistic scenarios.

The main objectives include:

- **Understanding offensive security:** Exploring common attack techniques, their underlying mechanisms, and their potential impact on computer systems and networks.

- **Developing defensive security skills:** Learning how to identify suspicious activities, recognise potential vulnerabilities, and understand the mechanisms used to detect malicious behaviour.

- **Exploring network security:** Investigating network communication protocols, traffic manipulation, and security weaknesses affecting local network environments.

- **Studying system vulnerabilities:** Understanding how certain software behaviours and system configurations can introduce security risks.

- **Practising technical implementation:** Developing small-scale tools and experiments using programming languages and specialised cybersecurity utilities.

- **Building isolated testing environments:** Using virtualisation technologies to safely conduct experiments without affecting primary operating systems or external networks.

- **Improving technical documentation:** Recording laboratory procedures, configurations, observations, and results in a structured and reproducible format.

## 🧪 Laboratory Overview

This repository contains several practical laboratories, each focusing on a specific cybersecurity topic.

The following sections provide an overview of their technical scope and educational objectives.

### 1. ARP Spoofing

**Category:** Network Security / Offensive Security

This laboratory explores the concept of ARP Spoofing, a network attack technique that exploits the Address Resolution Protocol (ARP) to manipulate the association between IP addresses and MAC addresses within a local network.

The laboratory focuses on understanding how devices discover one another on a local network and how the absence of authentication in traditional ARP communication can introduce security weaknesses.

Topics explored include:

- Understanding the Address Resolution Protocol (ARP).
- Analysing IP-to-MAC address resolution.
- Examining ARP request and reply packets.
- Understanding ARP cache manipulation.
- Exploring the principles behind Man-in-the-Middle (MITM) attacks.
- Analysing the potential consequences of unauthorised traffic interception.

**Learning objectives:**

Develop a practical understanding of local network communication and identify the security implications associated with ARP-based attacks.

### 2. ARP Spoofing Detection

**Category:** Network Security / Defensive Security

This laboratory focuses on the detection and identification of ARP Spoofing activities within a local network.

Following the study of ARP-based attacks, this experiment explores the defensive perspective, investigating how suspicious network behaviour can be recognised and analysed.

The laboratory addresses:

- Monitoring ARP traffic.
- Identifying suspicious ARP responses.
- Understanding unexpected IP-to-MAC address changes.
- Analysing potential ARP cache poisoning indicators.
- Recognising abnormal network behaviour.
- Exploring network monitoring and detection mechanisms.

**Learning objectives:**

Understand how network-based attacks can be identified and why continuous network monitoring is an important component of an effective security strategy.

### 3. Backdoor – Laptop 1

**Category:** System Security / Offensive Security

This laboratory explores the fundamental concepts behind backdoors and their implications for computer system security.

A backdoor is a mechanism that can provide access to a system through an alternative or concealed access path, potentially bypassing conventional authentication or security controls.

The experiment investigates the underlying concepts of remote access mechanisms and the security risks associated with unauthorised system access.

Topics include:

- Understanding the concept of a backdoor.
- Exploring remote access mechanisms.
- Analysing client-server communication principles.
- Understanding the security implications of persistent access.
- Examining potential risks associated with exposed services.
- Identifying defensive considerations and possible indicators of compromise.

**Learning objectives:**

Understand how backdoor mechanisms can affect system security and why access control, network restrictions, and system monitoring are essential.

### 4. Backdoor – Laptop 2

**Category:** System Security / Remote Access

This laboratory continues the exploration of backdoor-related concepts through a second practical environment.

It provides an opportunity to examine remote access mechanisms from another experimental configuration and further investigate the relationship between connected systems.

The main areas of interest include:

- Exploring communication between separate devices.
- Understanding remote access architectures.
- Investigating system exposure and access risks.
- Analysing the importance of authentication.
- Examining security implications associated with remote connections.
- Considering defensive measures against unauthorised access.

**Learning objectives:**

Strengthen the understanding of remote access technologies and the importance of implementing appropriate security controls when managing connected devices.

### 5. Keylogger

**Category:** Python / System Monitoring / Malware Analysis Concepts

This laboratory focuses on the development and analysis of a basic keylogger using Python.

A keylogger is a software mechanism designed to capture and record keyboard input. Although keylogging technology can have legitimate applications in authorised monitoring environments, it can also be abused to collect sensitive information without the user's knowledge.

The experiment explores the technical principles behind keyboard event monitoring and introduces the use of Python libraries to interact with keyboard input.

Technologies and concepts explored include:

- Python programming.
- The `pynput` library.
- Keyboard event monitoring.
- The `logging` module.
- File-based event recording.
- Timestamp generation.
- Process identification and monitoring.

**Learning objectives:**

Understand how keyboard monitoring mechanisms operate, how input events can be processed programmatically, and how suspicious processes associated with potentially unwanted monitoring software can be investigated.

### 6. Password Hacking

**Category:** Authentication Security / Password Security

This laboratory explores password security and the techniques associated with password recovery and password-based attacks.

Passwords remain one of the most widely used authentication mechanisms. However, weak passwords, poor storage practices, and inadequate authentication policies can expose systems to significant security risks.

The laboratory introduces the concepts behind password attacks and the importance of evaluating password strength.

Topics include:

- Understanding password-based authentication.
- Analysing common password weaknesses.
- Exploring password guessing techniques.
- Understanding dictionary-based attacks.
- Examining brute-force attack principles.
- Investigating password complexity and entropy.
- Understanding the importance of secure password storage.
- Exploring defensive authentication practices.

**Learning objectives:**

Develop an understanding of password-related vulnerabilities and identify the security practices required to improve authentication resilience.

### 7. Virtual Machine Installation

This laboratory focuses on the installation, configuration, and management of virtual machines to establish isolated environments for cybersecurity experimentation and security testing.

Virtualisation is a fundamental component of cybersecurity training, as it allows multiple operating systems to run independently on the same physical machine. This makes it possible to simulate different network configurations, test security-related tools, and perform controlled experiments without directly affecting the host operating system.

The laboratory provides a practical guide to setting up the virtualisation environment, from installing the required software to configuring and preparing virtual machines for subsequent cybersecurity activities.

**Topics covered:**

- Understanding virtualisation technologies and their applications.
- Installing and configuring the required virtualisation software.
- Creating and managing virtual machines.
- Allocating hardware resources, including CPU, RAM, and storage.
- Installing guest operating systems.
- Configuring virtual network interfaces.
- Understanding NAT and bridged networking.
- Establishing isolated environments for security testing.
- Preparing virtual machines for subsequent cybersecurity laboratories.

**Installation Documentation:**

The complete installation and configuration procedure is documented in the following technical guide:

📄 **[ErrighiLorenzo_VirtualMachineSetup.pdf](https://github.com/Errighuin/CyberLabs/blob/main/ErrighiLorenzo_VirtualMachineSetup.pdf)**

The document provides step-by-step instructions for preparing the virtualisation environment and installing the required virtual machines. It should be used as the primary reference when setting up the laboratory infrastructure.

**Learning objectives:**

Acquire the practical knowledge required to deploy, configure, and maintain virtualised environments, understanding their importance in cybersecurity research, penetration testing, and controlled security experimentation.

## 🛠️ Technologies & Tools

The laboratories involve different programming technologies, operating systems, networking concepts, and security-related utilities.

The following technologies represent the main technical areas covered throughout the repository.

| Area | Technologies / Concepts |
|---|---|
| Programming | Python |
| Operating Systems | Windows, Linux, Kali Linux |
| Virtualisation | Virtual Machines |
| Networking | TCP/IP, ARP, MAC Addresses |
| Network Security | ARP Spoofing, MITM Concepts |
| System Security | Backdoors, Process Monitoring |
| Authentication | Password Security, Password Attacks |
| Monitoring | Keyboard Events, Event Logging |
| Documentation | Technical Reports, Screenshots |

The specific tools and software used may vary depending on the requirements of each laboratory.

## 📚 Documentation

Documentation is an important part of every laboratory included in this repository.

Each experiment is accompanied by technical material intended to explain the procedure and provide a clear overview of the concepts involved.

Depending on the laboratory, the documentation may include:

- **Introduction:** An overview of the subject and the cybersecurity concepts being investigated.
- **Technical background:** An explanation of the technologies, protocols, and mechanisms involved.
- **Environment setup:** The configuration of the operating system, virtual machines, and required software.
- **Implementation:** A description of the practical procedures and technical components.
- **Screenshots:** Visual evidence illustrating relevant configurations, commands, and experimental results.
- **Analysis:** Observations and explanations concerning the behaviour of the systems under examination.
- **Security considerations:** An overview of potential risks, detection mechanisms, and defensive recommendations.

The purpose of this documentation is to make each laboratory understandable, reproducible, and useful as a technical reference.

## 🔒 Ethical Considerations & Disclaimer

All laboratories, experiments, and demonstrations contained in this repository are intended exclusively for educational, research, and authorised security-testing purposes.

Some of the concepts explored involve techniques that can potentially be used for malicious activities if applied without proper authorisation.

For this reason:

- Experiments must only be conducted on systems owned by the researcher or for which explicit authorisation has been granted.
- Network-related testing must be restricted to controlled environments.
- Potentially intrusive software must never be deployed on devices without the owner's informed consent.
- Security mechanisms and protective measures should remain enabled whenever possible.
- Virtual machines and isolated laboratory environments are strongly recommended for potentially risky experiments.

The purpose of this repository is to promote cybersecurity awareness, technical education, and responsible security research.

**Unauthorised access, data interception, credential theft, and other malicious activities are neither encouraged nor supported.**

## 👨‍💻 About This Project

CyberLabs is part of my ongoing journey in computer science and cybersecurity.

As a student interested in information security, ethical hacking, and software development, I believe that practical experimentation is essential to understanding how computer systems operate and how they can be protected.

Through these laboratories, I aim to develop a stronger technical foundation by studying different attack techniques, exploring security tools, implementing practical experiments, and analysing potential vulnerabilities.

This repository also serves as a personal technical archive, documenting my progress and providing a structured overview of the cybersecurity topics I have explored.

I intend to continuously expand this collection by introducing new laboratories, improving existing documentation, and exploring additional areas of information security.

## 📌 Final Remarks

Cybersecurity is a constantly evolving field that requires continuous learning, practical experience, and a solid understanding of both offensive and defensive techniques.

This repository represents an ongoing effort to transform theoretical knowledge into practical technical skills.

**Learn. Experiment. Analyse. Secure.**
