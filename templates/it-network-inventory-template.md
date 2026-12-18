# IT & Network Asset Inventory Template

**Organization / Case Study:** [Organization Name]  
**Owner / Role:** [Role or Team]  
**Last Updated:** [YYYY-MM-DD]

## 1. Asset Inventory

| Asset Name | Type | Data Handled | Owner | Key Security Concern |
| :--- | :--- | :--- | :--- | :--- |
| [Asset 1] | [Endpoint / SaaS / Database / Network] | [Data classification] | [Owner] | [Primary risk] |
| [Asset 2] | [Endpoint / SaaS / Database / Network] | [Data classification] | [Owner] | [Primary risk] |

## 2. Request & Traffic Flow

`Client -> DNS -> IP -> TLS/HTTPS -> Firewall -> Application Server -> Database`

* **Notes:** [Document authentication, encryption, or segmentation checkpoints]

## 3. Port Audit Table

| Port | Protocol / Service | Expected Exposure | Audit Finding / Risk Notes |
| :--- | :--- | :--- | :--- |
| 80 | HTTP | [Internal / Redirect only / Disabled] | [Flag if publicly exposed without HTTPS redirect] |
| 443 | HTTPS | [Public / Restricted] | [Verify TLS config and certificate validity] |
| 22 | SSH | [VPN / Bastion only] | [Flag if open to public internet] |
| 3389 | RDP | [VPN / Bastion only] | [Flag if open to public internet] |
| 53 | DNS | [Resolver / Authoritative] | [Verify recursion/zone-transfer controls] |

## 4. SaaS Shared Responsibility Notes

* **Provider Responsibilities:** [Infrastructure, physical security, platform availability]
* **Customer Responsibilities:** [IAM/MFA, user access reviews, data classification, DLP]
