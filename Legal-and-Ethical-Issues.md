# 1. Legal and Ethical Issues

---

## 1.1 Legal Considerations

### Data Protection & Privacy
* FoodFlow follows the principles of **PIPEDA (Personal Information Protection and Electronic Documents Act)**, which governs how personal data is collected, stored, and shared in Canada.
* User data (name, email, contact information, and donation history) is stored securely in a PostgreSQL database. Passwords are hashed, and access is restricted to authorized personnel only.  
* Information is collected solely for operational purposes, coordinating donations and pickups, and is **never sold, shared, or used for marketing**.  
* Users can **delete their account** at any time, which permanently removes all associated personal data from the system.  
* Only **aggregated, anonymized metrics** (e.g., total kilograms of food saved per week) are used for reports or visual dashboards.

### Food Safety
* Donors must ensure all donated food meets **local health and safety regulations** (e.g., temperature control, packaging, and expiry).  
* Each donation record includes **expiry dates and condition notes**, allowing receivers to make informed decisions before accepting.  
* FoodFlow serves as an intermediary platform and does **not** handle, store, or transport food directly.  
* Receivers are encouraged to **inspect and confirm the condition** of food upon pickup.  
* The system automatically **flags expired or outdated items** and prevents them from being posted or claimed.

### Liability
* FoodFlow and Concordia University act only as facilitators of digital coordination. They are **not liable** for food safety issues, spoilage, or any damages resulting from donation use.  
* All users agree to follow **provincial and municipal food safety standards** applicable to their organizations.  

### Transparency & Traceability
* Every donation and pickup action is **timestamped and logged** with user identifiers for accountability.  
* These records support traceability in case of disputes, audits, or safety recalls.  
* Logs may also be used to demonstrate impact (e.g., total donations redistributed, CO₂ saved).

---

## 1.2 Ethical Considerations

### Equity and Inclusion
* FoodFlow is designed to be inclusive and accessible for all users, regardless of size, funding, or digital experience.  
* All verified receivers have **equal access** to available donations.  
* The interface is built with **WCAG accessibility standards** to ensure usability by people with varying abilities.

### Environmental Sustainability
* FoodFlow contributes directly to **SDG 2 (Zero Hunger)** and **SDG 12 (Responsible Consumption & Production)** by redistributing edible surplus.  
* By reducing landfill waste, the platform also lowers greenhouse gas emissions, aligning with **WWF (2021)** findings that food waste contributes to **10% of global emissions**.

### Community Impact
* FoodFlow strengthens the relationship between local donors and community organizations.  
* It fosters trust, transparency, and shared responsibility in the fight against food insecurity.  
* The platform’s reporting tools help receivers demonstrate measurable social impact to funders and partners.

### Data Ethics
* Data is used exclusively to **improve functionality** (e.g., smarter matching, usage analytics).  
* Any shared statistics are **aggregated and anonymized**.  
* User data is never shared outside the platform or used for profit.  
* FoodFlow maintains an **ethical opt-out clause**, allowing organizations to remove their data from any external reports.

---

## 1.3 License, IP Ownership, and Opt-Out Statement

### License
* FoodFlow is distributed under the **MIT License**, which allows reuse, modification, and distribution with attribution.  
* The full license text is included in the GitHub repository.

### Intellectual Property (IP)
* All project code and documentation are owned collectively by the **FoodFlow Capstone Team**. 
* The team has opted out of university IP claims as allowed under Concordia’s Capstone IP policy.

### Opt-Out Statement
> *All contributors and stakeholders have the right to request removal of their personal data or organizational identifiers from FoodFlow materials, datasets, or demos at any time.*

---

## 1.4 Security and Risk Mitigation

### Data Security
* All passwords are hashed using strong encryption algorithms (e.g., bcrypt).  
* Sensitive fields (email, phone, location data) are encrypted in transit via **HTTPS** and stored securely with restricted access.  
* Database backups are encrypted and stored offsite to prevent data loss.

### Risk Mitigation Examples
* **Data Anonymization:** Only generalized data (e.g., “5 restaurants donated this week”) is displayed in public dashboards.  
* **Automated Expiry Validation:** Donors must provide expiry dates; expired items are automatically flagged and removed.  
* **Access Control:** Admin privileges are restricted to authorized accounts.  
* **Consent Forms:** Users consent to data storage and platform use before completing registration.

#### Example – User Consent Snippet
> “By creating an account, you consent to the collection and use of your information solely for coordinating donations, pickups, and related FoodFlow services. You may request deletion of your data at any time.”

---

## 1.5 Governance and Accountability

* The FoodFlow team commits to **continuous transparency, ethical conduct, and compliance** with privacy laws.  
* Regular reviews of database security, privacy settings, and user feedback are performed to maintain compliance with university and national standards.  
* Any potential commercialization or future scaling of FoodFlow will continue to prioritize **user trust, community benefit, and environmental responsibility**.

---