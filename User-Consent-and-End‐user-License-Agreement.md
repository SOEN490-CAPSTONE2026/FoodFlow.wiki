## 1. User Consent and End-User License Agreement (EULA)

### 1.1 Overview
**FoodFlow** is a digital platform designed to facilitate food redistribution between donors (restaurants, grocery stores, etc.) and receivers (food banks, shelters, and community organizations).  
To ensure legal and ethical compliance, all users must review and consent to the following terms before accessing the system.

---

### 1.2 User Consent

By registering and using FoodFlow, users explicitly consent to:

- **Data Collection and Use**  
  User data (name, email, business info, donation records, etc.) is collected only to enable donation coordination and improve system functionality.  

- **Data Storage and Security**  
  All user data is securely stored in a PostgreSQL database. Passwords are hashed and never stored in plain text. Access is restricted and monitored.  

- **Transparency and Limited Use**  
  Data will *not* be shared with third parties for marketing or unrelated purposes. Aggregate or anonymized data may be used for analytics.  

- **Withdrawal of Consent**  
  Users may delete their account at any time. Upon request, all personal data is permanently removed within a reasonable period.  

- **Accuracy of Information**  
  Users must provide accurate and updated information to ensure reliable food redistribution.  

- **Food Safety Responsibility**  
  Donors are responsible for complying with local food safety laws and ensuring donations are safe for consumption. FoodFlow acts solely as an intermediary.  

- **Legal Compliance**  
  Users agree to comply with all applicable laws and regulations governing food handling, donation, and transportation.

- **Platform Monitoring and Enforcement**  
  Users acknowledge that FoodFlow administrators may monitor platform activity through an internal admin dashboard to ensure compliance, investigate misuse, and maintain system integrity.
---

## 1.2.1 Consent Capture and Verification Flow
Foodflow enforces user consent and data accuracy through explicit UI confirmation steps during the registration process:
### **Mandatory Confirmation Checkboxes**<br/>
During registration, users must confirm the following statements: <br/>

* **"I confirm that the information provided is accurate."**
* **"I consent to data storage as outlined in the Privacy Policy."**<br/>
Registration cannot be completed unless both checkboxes are selected.<br/>

### **Consent Enforcement**<br/>
The registration submission remains disabled until all the required confirmations are provided, ensuring informed consent.<br/>

### **Consent Logging**<br/>
If the submission is successful:<br/>
* A consent timestamp is recorded in the database.<br/>
* Consent is linked to the user account for audit and compliance purposes.<br/>

### **Verification Pending State**<br/>
After registration, the user's account is placed in a **Verification Pending** state:<br/>
* The user is informed that their application is under review.<br/>
* Access to restricted platform features is limited until verification is completed.<br/>
* Users receive an email notification once verification is approved.<br/>

### **Administrative Review**<br/>
The Foodflow administrators will verify the submitted organization details via the internal admin dashboard before granting the organization full access.<br/>

This flow ensures that legal consent and organizational verification are enforced before the user gains full access to the platform.


---

### 1.3 End-User License Agreement (EULA)

#### Scope and Purpose
This EULA defines the rights and obligations of FoodFlow users, outlining how the software may be accessed and used.

#### Grant of License
- The FoodFlow source code is released under the **MIT License** as part of Concordia University’s Capstone Program. Access to and use of the deployed FoodFlow platform is governed by this End-User License Agreement (EULA).
- Users receive a **limited, non-exclusive, non-transferable license** to use the system for coordinating food donations and pickups.

#### Restrictions
Users may **not**:
- Reverse-engineer or decompile the software.  
- Sell, sublicense, or distribute FoodFlow without written authorization.  
- Use the platform for unlawful or misleading activities.

#### Limitation of Liability
- The software is provided **“as is”** without warranty.  
- The FoodFlow team and Concordia University are not liable for any damages, data loss, or incidents resulting from misuse of the system.
- FoodFlow does not guarantee the quality, safety, or suitability of donated food and assumes no responsibility for food handling, storage, transport, or consumption.
- FoodFlow does not guarantee the quality, safety, or suitability of donated food and assumes no responsibility for food handling, storage, transport, or consumption.

#### Termination
Access or license may be terminated without notice if:
- Terms are violated.  
- The Capstone project concludes.

#### Governing Law
This EULA is governed by the laws of **Québec, Canada**.

---

### 1.4 Intellectual Property (IP) Ownership

- Under **Concordia University’s Policy on Intellectual Property (VPRGS-9)**, Annex A (*Student Project Sponsorship Acknowledgement for Companies*), Concordia and any sponsors have **waived ownership** of this project’s IP.  
- **All intellectual property belongs to the FoodFlow Capstone Team.**  
- Team members retain full rights to modify, reuse, or commercialize the platform.

---

### 1.5 Linked Documents
- [Signed IP Opt-Out (Annex A – VPRGS-9)](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/blob/main/VPRGS-9-Annex-A-4_signed.pdf)  
- [License (MIT License)](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/blob/main/LICENSE)  

---

## 2. License Information

### 2.1 License Overview
This project is licensed under the **MIT License**, a permissive open-source license allowing users to:
- Use, copy, modify, and distribute the software.  
- Integrate it into personal or commercial projects, provided proper attribution is maintained.

### 2.2 Full License Notice
This project is licensed under the **MIT License** — see the [LICENSE](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/blob/main/LICENSE) file for details.  

**Copyright © 2025 FoodFlow Team**

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the “Software”), to deal in the Software without restriction, including without limitation the rights to **use, copy, modify, merge, publish, distribute, sublicense, and/or sell** copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

- The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.  
- The Software is provided **“as is”**, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and non-infringement.  
- In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from the use or performance of this software.

### 2.3 Attribution Requirement
When referencing or reusing FoodFlow, include the following:

> “This project incorporates software developed by the FoodFlow Capstone Team at Concordia University, licensed under the MIT License.”

---