# 1. Legal and Ethical Issues

---

## 1.1 Legal Considerations

### Data Protection & Privacy
* FoodFlow follows the principles of **PIPEDA (Personal Information Protection and Electronic Documents Act)**, which governs how personal data is collected, stored, and shared in Canada.
* User data (such as name, email, contact information, and donation history) is stored securely in a PostgreSQL database. Passwords are hashed, and access is strictly limited to authorized personnel.
* Information is collected solely for operational purposes, including coordinating donations, pickups, and platform analytics, and is **never sold, shared, or used for marketing**.
* Users can **delete their account at any time**, which permanently removes all associated personal data from the system.
* Only **aggregated and anonymized metrics** (e.g., total kilograms of food redistributed per week) are used for reports, dashboards, or impact visualization.

### Food Safety
* Donors are responsible for ensuring that all donated food complies with **local health and safety regulations**, including proper storage, packaging, temperature control, and expiry.
* Each donation record includes **expiry dates and condition notes**, enabling receivers to make informed decisions before accepting a donation.
* FoodFlow operates strictly as an intermediary digital platform and does **not** handle, store, inspect, or transport food.
* Receivers are encouraged to **inspect and confirm food condition** at the time of pickup.
* The system automatically **flags expired or invalid donations** and prevents them from being posted or claimed.

### Liability
* FoodFlow and Concordia University act solely as facilitators of digital coordination and information exchange.
* They are **not liable** for food safety issues, spoilage, misuse, or damages resulting from donated food.
* All participating organizations agree to comply with **applicable provincial and municipal food safety standards** relevant to their operations.

### Transparency & Traceability
* Every donation and pickup action is **timestamped and logged** with associated user identifiers to ensure accountability.
* These logs support traceability in the event of disputes, audits, or food safety recalls.
* Logged data may also be used to demonstrate platform impact, such as total donations redistributed or estimated environmental benefits (e.g., CO₂ emissions avoided).

---

## 1.2 Ethical Considerations

### Equity and Inclusion
* FoodFlow is designed to be inclusive and accessible for all users, regardless of organizational size, funding level, or technical expertise.
* All verified receivers have **equal visibility and access** to available donations.
* The interface is designed with **WCAG accessibility principles** in mind to ensure usability for individuals with varying abilities.

### Environmental Sustainability
* FoodFlow directly supports **SDG 2 (Zero Hunger)** and **SDG 12 (Responsible Consumption and Production)** by enabling the redistribution of edible surplus food.
* By reducing food waste sent to landfills, the platform also contributes to lowering greenhouse gas emissions, aligning with findings that food waste accounts for approximately **10% of global emissions**.

### Community Impact
* FoodFlow strengthens collaboration between local donors and community organizations.
* It promotes trust, transparency, and shared responsibility in addressing food insecurity.
* Reporting tools allow receivers to demonstrate measurable social and environmental impact to funders, partners, and stakeholders.

### Data Ethics
* Data is used exclusively to **improve platform functionality**, such as enhancing matching logic and understanding usage patterns.
* All shared insights are **aggregated and anonymized**.
* User data is never shared outside the platform or exploited for profit.
* FoodFlow maintains an **ethical opt-out policy**, allowing organizations to request removal of their data from any external reports or demonstrations.

---

## 1.3 License, IP Ownership, and Opt-Out Statement

### License
* FoodFlow is distributed under the **MIT License**, allowing reuse, modification, and distribution with appropriate attribution.
* The full license text is included in the project’s GitHub repository.

### Intellectual Property (IP)
* All source code, documentation, and design assets are owned collectively by the **FoodFlow Capstone Team**.
* The team has opted out of university IP claims, as permitted under Concordia University’s Capstone IP policy.

### Opt-Out Statement
> *All contributors and stakeholders may request the removal of their personal data or organizational identifiers from FoodFlow materials, datasets, or demonstrations at any time.*

---

## 1.4 Security, Risk Mitigation, and Platform Misuse Prevention

### Data Security
* All passwords are securely hashed using industry-standard algorithms (e.g., bcrypt).
* Sensitive information (email addresses, phone numbers, and location data) is encrypted in transit via **HTTPS** and stored with restricted access controls.
* Encrypted database backups are maintained offsite to prevent data loss and ensure system resilience.

### Platform Misuse Prevention & Incident Handling
* FoodFlow includes an **admin dashboard** that provides comprehensive visibility into platform activity, including user actions, donation postings, pickups, timestamps, and interaction history.
* This enables administrators to **monitor behavior, investigate incidents, and detect misuse**, such as repeated no-shows, false listings, or violations of platform policies.

### Incident Review & Response
* When potentially harmful or suspicious activity is identified, administrators may:
  * Temporarily suspend or restrict the involved account
  * Request clarification or supporting information from the user
  * Flag the incident for further internal review
* All decisions are based on **logged evidence** to ensure consistency, fairness, and transparency.
* FoodFlow prioritizes **human review and proportional response**, avoiding fully automated punitive actions.

### Liability Boundaries and Risk Management
* FoodFlow does not assume responsibility for physical food handling, logistics, or operational execution.
* Liability for compliance failures, food safety issues, or misuse rests with the participating donor and receiver organizations.
* In the event of broader public deployment or commercialization, FoodFlow would require:
  * **Appropriate platform and liability insurance**
  * Clearly defined **terms of service and acceptable-use policies**
  * Formalized **incident escalation and dispute-handling procedures**
* These measures would ensure long-term sustainability, legal compliance, and protection for all stakeholders.

---

## 1.5 Governance and Accountability

* The FoodFlow team is committed to **ongoing transparency, ethical conduct, and legal compliance**.
* Regular reviews of security practices, privacy policies, and user feedback are conducted to maintain alignment with university and national standards.
* Any future scaling or commercialization of FoodFlow will continue to prioritize **user trust, community benefit, and environmental responsibility**.