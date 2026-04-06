# Terms, EULA & License — FoodFlow

**FoodFlow** is a digital platform facilitating food redistribution between donors (restaurants, grocery stores, etc.) and receivers (food banks, shelters, and community organizations). All users must review and consent to the following terms before accessing the system.

---

## 1. User Consent

By registering and using FoodFlow, you explicitly consent to the following:

| Topic | Details |
|---|---|
| **Data Collection & Use** | Collected only to enable donation coordination and improve system functionality. |
| **Storage & Security** | Stored in a PostgreSQL database. Passwords are hashed and never stored in plain text. Access is restricted and monitored. |
| **Transparency & Limited Use** | Data will *not* be shared with third parties for marketing or unrelated purposes. Aggregate or anonymized data may be used for analytics. |
| **Withdrawal of Consent** | Users may delete their account at any time. Upon request, all personal data is permanently removed within a reasonable period. |
| **Accuracy of Information** | Users must provide accurate and updated information to ensure reliable food redistribution. |
| **Food Safety Responsibility** | Donors are responsible for complying with local food safety laws and ensuring donations are safe for consumption. FoodFlow acts solely as an intermediary. |
| **Legal Compliance** | Users agree to comply with all applicable laws and regulations governing food handling, donation, and transportation. |
| **Platform Monitoring & Enforcement** | Administrators may monitor platform activity through an internal admin dashboard to ensure compliance, investigate misuse, and maintain system integrity. |

---

## 2. Consent & Verification Flow

Registration enforces the following steps before full access is granted:

### Step 1 — Mandatory checkboxes
During registration, users must confirm both of the following statements before submitting:
- **"I confirm that the information provided is accurate."**
- **"I consent to data storage as outlined in the Privacy Policy."**

The submit button remains disabled until both checkboxes are selected, ensuring informed consent.

### Step 2 — Consent logging
On successful registration:
- A consent timestamp is recorded in the database.
- Consent is linked to the user account for audit and compliance purposes.

### Step 3 — Verification pending
The account enters a **Verification Pending** state:
- The user is informed that their application is under review.
- Access to restricted platform features is limited until verification is completed.
- Users receive an email notification once verification is approved.

### Step 4 — Administrative review
FoodFlow administrators verify the submitted organization details via the internal admin dashboard before granting full platform access. This ensures that legal consent and organizational verification are enforced before the user gains full access to the platform.

---

## 3. End-User License Agreement (EULA)

### Scope and purpose
This EULA defines the rights and obligations of FoodFlow users, outlining how the software may be accessed and used.

**Governing law:** Québec, Canada  
**License type:** Limited, non-exclusive, non-transferable

### Grant of license
- The FoodFlow source code is released under the **MIT License** as part of Concordia University's Capstone Program. Access to and use of the deployed FoodFlow platform is governed by this EULA.
- Users receive a **limited, non-exclusive, non-transferable license** to use the system for coordinating food donations and pickups.

### Restrictions
Users may **not**:
- Reverse-engineer or decompile the software.
- Sell, sublicense, or distribute FoodFlow without written authorization.
- Use the platform for unlawful or misleading activities.

### Limitation of liability
- The software is provided **"as is"** without warranty.
- The FoodFlow team and Concordia University are not liable for any damages, data loss, or incidents resulting from misuse of the system.
- FoodFlow does not guarantee the quality, safety, or suitability of donated food and assumes no responsibility for food handling, storage, transport, or consumption.

### Termination
Access or license may be terminated without notice if:
- Terms are violated.
- The Capstone project concludes.

---

## 4. Intellectual Property

Under **Concordia University's Policy on Intellectual Property (VPRGS-9)**, Annex A (*Student Project Sponsorship Acknowledgement for Companies*), Concordia and any sponsors have **waived ownership** of this project's IP.

> **All intellectual property belongs to the FoodFlow Capstone Team.** Team members retain full rights to modify, reuse, or commercialize the platform.

---

## 5. MIT License

Copyright © 2026 FoodFlow Team

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to **use, copy, modify, merge, publish, distribute, sublicense, and/or sell** copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

- The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
- The Software is provided **"as is"**, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and non-infringement.
- In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from the use or performance of this software.

### Attribution
When referencing or reusing FoodFlow, include the following:

> *"This project incorporates software developed by the FoodFlow Capstone Team at Concordia University, licensed under the MIT License."*

---

## 6. Linked Documents

- [Signed IP Opt-Out (Annex A – VPRGS-9)](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/blob/main/admin/VPRGS-9-Annex-A-4_signed.pdf)
- [MIT License](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/blob/main/LICENSE)