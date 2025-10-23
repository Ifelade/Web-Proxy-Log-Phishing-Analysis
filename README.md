# 🛡️ TryHackMe: Identification & Scoping (Incident Response Lab)

This repository documents my completion of the **Identification & Scoping** room on TryHackMe, which focuses on the crucial initial phases of the Incident Response lifecycle. I practiced interpreting security alerts, gathering evidence, and effectively utilizing threat intelligence to determine the scope of a security incident.

---

## 🚀 Learning Objectives Achieved

* Interpreted security alerts and user reports (Help Desk Tickets).
* Utilized an Asset Inventory to gather context on affected systems.
* Determined the nature and scope of a **phishing incident**.
* Identified required forensic artifacts from an affected endpoint.
* Used a **Spreadsheet of Doom (SoD)**—a simulated IoC database—to pivot and scope an incident.
* Extracted key Indicators of Compromise (IoCs) for future prevention.

---

## 🔍 Incident Scenario: Ticket #2023012398704232

A user reported a "Weird Error in Outlook," which quickly escalated into an investigation into a potentially compromised account following a successful phishing attempt.

| Key Artifact/System | Description |
| :--- | :--- |
| **Affected Machine** | WKSTN-02 (IP 172.16.1.151) |
| **Initial Report** | "Weird Error in Outlook after sending an email to Alex." |
| **Colleague's Assessment (John)** | The issue was related to **SPF, DKIM & DMARC records** (Email Spoofing). |
| **Forensic Artifact Requested** | **Web Proxy logs** (to confirm malicious network connection). |

---

## 📋 Key Findings & Indicators of Compromise (IoCs)

This section highlights the critical evidence gathered during the identification and scoping process.

### **1. Phishing Domain for Credential Harvesting**
The domain where the compromised user submitted their credentials, as found in the Web Proxy logs:
> **`b24b-158-62-19-6.ngrok-free.app`**

### **2. Spoofing Domain**
The domain identified by John as being used for email spoofing (which should be added to the SoD):
> **`emkei.cz`**

### **3. Additional Phishing Domain (Ticket #2023012398704233)**
A separate, but related, phishing domain discovered and added to the SoD for blocking:
> **`kennaroads.buzz`**

### **4. Attacker Email (IoC for Discovery)**
An additional IoC discovered during the analysis that can be used to pivot and find other affected users/systems:
> **`sales.tal0nix@gmail.com`**

### **5. Other Affected User**
The investigation revealed another user who received a similar phishing email but did not report it:
> **`alexander.swift@swiftspend.finance`**

### **6. Compromised Credential**
The password found in the compromised user's artifacts:
> **`Passw0rd!`**

---

## 🛠️ Tools & Techniques Used

* **Email Analysis:** Interpreting email headers and content.
* **Log Analysis:** Reviewing simulated Web Proxy logs for malicious connections.
* **Threat Intelligence:** Utilizing and updating the Spreadsheet of Doom (SoD).
* **Scoping:** Using IoCs to identify other potentially affected users and systems.
