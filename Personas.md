# Personas

	•	4-5 personas (Donor, Receiver, Admin)
	•	Needs, pain points, environment, goals
	•	Links to feature justification

## Persona 1: Admin 
<img width="528" height="707" alt="image" src="https://github.com/user-attachments/assets/571333d1-1dca-4c6f-9018-96ea352deb3c" />


### The epics (issues) related to this persona :


### [#11 – Admin Moderation & Audit Tool](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/11)

**Addresses:**
- Reliable moderation tools for diverse users  
- Resolve technical or ethical issues quickly  
- Ensure compliance with food safety  

**Features:**
- Monitor all donations with compliance data  
- Flag or remove non-compliant donations  
- Review activity logs  
- Dispute resolution system  
- Complete audit trail for all admin actions  

---

### [#2 – Account Creation & Login](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/2)

**Addresses:**
- Maintain verified user database  
- Ensure all participants are verified  

**Features:**
- User registration with role validation  
- Secure authentication (JWT-based)  
- Password hashing and storage security  

---

### [#20 – Notifications & Alerts](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/20)

**Addresses:**
- Monitors platform 24/7 with alert system  
- Communicates with users via in-app messaging  

**Features:**
- Real-time notifications for key events  
- Admin announcements and updates  
- Notification panel with user preferences  

---

### [#4 – Smart Matching System](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/4)

**Addresses:**
- Need for balanced matching algorithms  
- Monitor system usage and fairness  

**Features:**
- Real-time matching based on location and food type  
- Respects receiver capacity and availability  
- Matching dashboard for admin monitoring  

---

### [#6 – Impact Dashboard](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/6)

**Addresses:**
- Monitor system usage and social impact  
- Provide administrative analytics and metrics  

**Features:**
- Displays metrics such as meals donated and people supported  
- Exportable data for reports and audits  
- Dynamic updates connected to the live database  
## Personas 2 & 3: Donors 

<img width="1060" height="687" alt="image" src="https://github.com/user-attachments/assets/67912b3d-0f1d-4e10-a7f1-a2c677c2ffe3" />

### The epics (issues) related to these personas : 

### [#3 – Post Food Surplus](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/3)

**Addresses:**
- Automate donation process to save staff time  
- Post surplus food that nearby shelters can instantly claim  

**Features:**
- Quick posting of surplus (type, quantity, expiry, pickup time)  
- Real-time visibility to receivers  
- Server-side validation to ensure completeness  

---

### [#5 – Food Safety Logging](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/5)

**Addresses:**
- Fear of liability discourages donations  
- Maintain health compliance and safety standards  

**Features:**
- Log expiry date, temperature, and pickup times  
- Dashboard displays safety compliance indicators  
- Validation prevents incomplete or unsafe entries  

---

### [#9 – Pickup Coordination & Proof of Handoff](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/9)

**Addresses:**
- Pickups are often unreliable  
- Fear of liability (proof-of-handoff documentation)  

**Features:**
- Status tracking (Posted → Claimed → Ready → Completed)  
- OTP/QR code verification for pickup confirmation  
- Event logs maintain a full audit trail  

**Child Tasks:** [#72](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/72), [#73](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/73), [#74](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/74)

---

### [#6 – Impact Dashboard](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/6)

**Addresses:**
- Lack of impact tracking and reporting  
- Strengthen the restaurant’s reputation by showcasing social impact  

**Features:**
- Metrics include meals donated and people supported  
- Interactive charts and visualizations  

---

### [#12 – Logistics & Pickup Scheduling](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/12)

**Addresses:**
- Pickups are often unreliable  
- Works late evenings (needs flexible scheduling)  
- Automate donation process  

**Features:**
- Donor proposes pickup time slots  
- Receiver confirms or reschedules slots  
- System prevents overlapping or conflicting bookings  

---

### [#4 – Smart Matching System](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/4)

**Addresses:**
- Charities are hard to reach at night (auto-match to available charities)  
- Nearby shelters can instantly claim donations  

**Features:**
- Real-time matching based on location and food type  
- Instant notifications to receivers  
- Respects receiver capacity and availability  

---

### [#89 – Donor–Receiver Messaging System](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/89)

**Addresses:**
- Charities are hard to reach (enable direct communication)  
- Coordinate pickup details efficiently  

**Features:**
- Real-time in-app messaging between donors and receivers  
- Message history stored per donation for transparency  

**Child Tasks:** [#90](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/90), [#91](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/91), [#92](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/92)

## Personas 4 & 5: Receivers 

<img width="1050" height="672" alt="image" src="https://github.com/user-attachments/assets/4299b135-036b-4161-9832-0eb23430dfc8" />

### The epics (issues) related to these personas : 

### [#7 – Receiver Browsing and Claiming](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/7)

**Addresses:**
- Receive reliable notifications of available food nearby  
- Replaces over-reliance on manual phone calls  
- Provides real-time feed of surplus posts  

**Features:**
- Real-time feed of surplus donations  
- Filters by food type, expiry, and location  
- “Claim” button with instant updates to donors and receivers  

**Child Tasks:** [#38](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/38), [#39](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/39), [#40](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/40)

---

### [#8 – Food Safety (Receiver)](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/8)

**Addresses:**
- Ensure safety (expiry, packaging, temperature) before accepting  
- Donations occasionally spoil during transport  
- Lack of standard verification across donors  

**Features:**
- View expiry date, pickup window, and temperature for each donation  
- Display packaging and traceability data (batch ID, container info)  
- Prevent acceptance of donations missing safety data  
- Compliance information displayed in receiver dashboard  

---

### [#9 – Pickup Coordination & Proof of Handoff](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/9)

**Addresses:**
- Lack of standard verification across donors  
- “If I can trust the data and timing” (proof-of-handoff assurance)  

**Features:**
- Status tracking (Claimed → Ready → Completed)  
- Timestamp documentation for each stage  
- Event logs for complete audit trail  

**Child Tasks:** [#72](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/72), [#73](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/73), [#74](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/74)

---

### [#4 – Smart Matching System](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/4)

**Addresses:**
- Receive reliable notifications of available food nearby  
- Automates matching versus manual phone calls  
- Respects nonprofit capacity (e.g., 400 meals/day)  

**Features:**
- Real-time matching based on location and food type  
- Receiver preferences and capacity integrated into algorithm  
- Instant notifications for matched donations  

---

### [#12 – Logistics & Pickup Scheduling](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/12)

**Addresses:**
- “Small van for pickups” (schedule efficiently)  
- “Works mostly mornings” (confirm compatible time slots)  
- Prevent “donations occasionally spoil” (improved timing coordination)  

**Features:**
- View proposed pickup time slots from donors  
- Confirm or reschedule pickups that fit receiver availability  
- Prevent scheduling conflicts  
- Display confirmed pickup details  

---

### [#10 – Receiver Impact Dashboard](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/10)

**Addresses:**
- “If I can trust the data... I can feed twice as many people.”  
- Show social impact of donations received  

**Features:**
- Metrics for total meals received and people supported  
- Dynamic charts and visualizations  
- Automatic updates from database  

---

### [#20 – Notifications & Alerts](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/20)

**Addresses:**
- Receive reliable notifications  
- Replace over-reliance on manual phone calls  
- Simplify system for users with limited IT staff  

**Features:**
- Real-time notifications for new donations  
- Pickup reminders and updates  
- Configurable alert preferences  

---

### [#89 – Donor–Receiver Messaging System](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/89)

**Addresses:**
- Replace over-reliance on manual phone calls  
- Coordinate pickup details directly  
- Clarify safety or packaging questions  

**Features:**
- Real-time messaging between donors and receivers  
- Message history saved per donation  

**Child Tasks:** [#90](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/90), [#91](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/91), [#92](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/92)

---

### [#15 – Donation History & Activity Timeline](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/15)

**Addresses:**
- Improve tracking compared to spreadsheets or Google Forms  
- Enable grant accountability and trust in data accuracy  
- “If I can trust the data and timing”  

**Features:**
- Chronological list of all claimed donations  
- Filters by date range and status  
- Detailed activity logs for transparency  
