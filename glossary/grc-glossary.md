<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/59c513e4-e8c8-4d71-a76f-a143be2e035d" /># GRC Living Glossary — Week 1 Foundations

| Term | Definition | 1-Line Example |
| :--- | :--- | :--- |
| **Governance** | Setting security direction, policies, roles, and leadership accountability so security supports business goals. | Leadership assigns the Operations Manager as owner of dispatcher access rules at SwiftHaul. |
| **Risk** | The possibility that a threat exploits a weakness and harms business operations or data, measured by likelihood and impact. | A phishing link tricks a dispatcher into revealing their login, delaying freight schedules. |
| **Compliance** | Proving with concrete evidence that the company follows laws, industry standards, client contracts, and internal policies. | SwiftHaul provides access logs and policy records to satisfy a shipper's security audit. |
| **Assurance** | Leadership's verified confidence—backed by testing and evidence—that security controls actually work over time. | Monthly device reports confirm that 100% of remote dispatcher laptops have active disk encryption. |
| **Policy** | A high-level, mandatory rule from leadership stating what must be protected and why. | All remote dispatchers must use company-approved, secured devices to access freight systems. |
| **Standard** | A mandatory, measurable technical or operational rule that enforces a policy. | Dispatcher laptops must enforce full-disk encryption, MFA, and a 5-minute auto-lock timer. |
| **Procedure** | Exact step-by-step instructions explaining how to complete a task consistently. | IT follows a 5-step onboarding checklist to configure encryption and MFA before shipping a laptop. |
| **Guideline** | A recommended best practice that offers helpful advice without being strictly mandatory. | Dispatchers are advised to use a privacy screen filter when working from a shared cafe. |
| **Control** | A technical, administrative, or physical safeguard put in place to reduce risk. | Requiring multi-factor authentication (MFA) before logging into the dispatch portal. |
| **Evidence** | Verifiable proof showing a control is in place and operating properly. | A timestamped screenshot and system log showing MFA is enabled for every active user. |
| **Audit** | A structured, independent review of records, processes, and controls against defined rules or standards. | An auditor reviews quarterly access-removal logs to verify departing staff lost access on time. |
| **Shared Responsibility** | The principle that security duties are divided across leadership, staff, and external cloud/service providers rather than one team alone. | The cloud vendor secures the physical servers while SwiftHaul manages user roles and strong passwords. |

## Week 2 — Core IT & Networking Essentials

* **Client / Server:** A model where client devices (employee laptops, phones) request data or services from servers (databases, dispatch portals).
* **OS (Operating System):** Core software that runs a device (Windows/macOS on endpoints; Linux/Windows Server on servers). GRC checks patching, disk encryption, and configuration hardening.
* **IP Address:** A unique numerical label that identifies a device on a network.
* **DNS (Domain Name System):** Translates human-friendly names (like `dispatch.swifthaul.com`) into IP addresses.
* **TCP/IP:** The core set of networking rules that control how data is packaged, addressed, and sent across networks.
* **Port:** A numbered virtual door on a device or server for specific traffic (e.g., 80, 443, 22, 3389, 53).
* **HTTP / HTTPS:** Protocols for web traffic. HTTP (Port 80) sends unencrypted plain text (unsafe); HTTPS (Port 443) wraps web traffic in TLS encryption.
* **TLS (Transport Layer Security):** Encryption protocol that protects data in transit so attackers cannot read passwords or PII.
* **Firewall:** A network defense that filters traffic based on security rules and allowed ports.
* **VPN (Virtual Private Network):** Builds an encrypted tunnel for remote workers (like home dispatchers) to connect safely to company systems.
* **Network Segmentation:** Dividing a network into separate zones so a single compromised device cannot easily reach core servers.
* **VLAN (Virtual LAN):** A logical way to segment a network (e.g., isolating billing or HR from general employee laptops).
* **Cloud Models (IaaS / PaaS / SaaS):**
  * **IaaS (Infrastructure as a Service):** e.g., AWS EC2, Azure VMs — you secure the OS and apps.
  * **PaaS (Platform as a Service):** Managed app/database platforms — you secure the apps and data.
  * **SaaS (Software as a Service):** e.g., Microsoft 365, Google Workspace, Cloud Dispatch — the vendor secures the platform, while you still own user access, MFA, and data governance.

