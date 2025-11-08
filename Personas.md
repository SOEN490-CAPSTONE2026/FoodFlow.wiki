# Personas

	•	4-5 personas (Donor, Receiver, Admin)
	•	Needs, pain points, environment, goals
	•	Links to feature justification

## Persona 1: Admin 
<img width="528" height="707" alt="image" src="https://github.com/user-attachments/assets/571333d1-1dca-4c6f-9018-96ea352deb3c" />


### The epics (issues) related to this persona:

1. [#11 - 10. Admin Moderation & Audit Tool](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/11) 

`Addresses: `

"Reliable moderation tools for diverse users"

"Resolve technical or ethical issues quickly"

"Ensure compliance with food safety"

`Features:`

Monitor all donations with compliance data

Flag/remove non-compliant donations

Review activity logs

Dispute resolution

Audit trail for all admin actions

2. [#2 - 1. Account Creation & Login](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/2) 

`Addresses:`

"Maintain verified user database"

"Ensure all participants are verified"

`Features:`

User registration with role validation

Secure authentication (JWT-based)

Password hashing and security

3. [#20 - 15. Notifications & Alerts](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/20) 

`Addresses:`

"Monitors platform 24/7 with alert system"

"Communicates with users via in-app messaging"

`Features:`

Real-time notifications for key events

Admin updates to users

Notification panel and preferences

4. [#4 - 3. Smart Matching System](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/4) 

`Addresses:`

"Need for balanced matching algorithms"

"Monitor system usage"

`Features:`

Real-time matching based on location/food type

Respects receiver capacity

Matching algorithm for admin to monitor

5. [#6 - 5. Impact Dashboard](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/6)

`Addresses:`

"Monitor system usage and social impact"

"Uses admin dashboard with analytics"

`Features:`

Metrics: meals donated, people supported

Export data for reports

Dynamic updates from database

## Personas 2 & 3: Donors 

<img width="1060" height="687" alt="image" src="https://github.com/user-attachments/assets/67912b3d-0f1d-4e10-a7f1-a2c677c2ffe3" />

### The epics (issues) related to these personas: 

1. [#3 - 2. Post Food Surplus](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/3) 

`Addresses:`

"Automate donation process to save staff time"

"Post surplus food that nearby shelters can instantly claim"

`Features:`

Quick posting of surplus (type, quantity, expiry, pickup time)

Real-time visibility to receivers

Server-side validation


2. [#5 - 4. Food Safety Logging](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/5) 

`Addresses:`

"Fear of liability discourages donations"

"Maintain health compliance and safety standards"

`Features:`

Log expiry date, temperature, pickup times

Dashboard shows safety compliance

Validation prevents incomplete entries


3. [#9 - 8. Pickup Coordination & Proof of Handoff](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/9) 

`Addresses:`

"Pickups are often unreliable"

"Fear of liability" (proof-of-handoff documentation)

`Features:`

Status tracking (Posted → Claimed → Ready → Completed)

OTP/QR verification for pickup

Event logs for audit trail


Child Tasks: #72, #73, #74

4. [#6 - 5. Impact Dashboard](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/6) 


`Addresses:`

"Lack of impact tracking and reporting"

"Make the restaurant's reputation stronger" (show social impact)

`Features:`

Metrics: meals donated, people supported

Charts and visualizations


5. [#12 - 11. Logistics & Pickup Scheduling](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/12) 


`Addresses:`

"Pickups are often unreliable"

"Works late evenings" (schedule pickups that work for him)

"Automate donation process"

`Features:`

Propose pickup time slots

Receiver confirms slots

Prevent scheduling conflicts


6. [#4 - 3. Smart Matching System](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/4) 

`Addresses:`

"Charities are hard to reach at night" (auto-matches to available charities)

"Nearby shelters can instantly claim"

`Features:`

Real-time matching based on location and food type

Instant notifications to receivers

Respects receiver capacity


7. [#89 - 16. Donor–Receiver Messaging System](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/89) 

`Addresses:`

"Charities are hard to reach" (direct messaging)

"Coordinate pickup details"

`Features:`

Real-time messaging

Message history per donation


Child Tasks: #90, #91, #92

## Personas 4 & 5: Receivers 

<img width="1050" height="672" alt="image" src="https://github.com/user-attachments/assets/4299b135-036b-4161-9832-0eb23430dfc8" />

### The epics (issues) related to these personas: 

1. [#7 - 6. Receiver Browsing and Claiming](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/7) 

`Addresses:`

"Receive reliable notifications of available food nearby"

Replaces "over-reliance on manual phone calls"

Real-time feed of surplus posts

`Features:`

Real-time feed of surplus donations

Filter by food type, expiry, location

Claim button with instant updates


Child Tasks: #38, #39, #40

2. [#8 - 7. Food Safety (Receiver)](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/8)

`Addresses:`

"Ensure safety (expiry, packaging, temperature) before accepting"

"Donations occasionally spoil during transport"

"Lack of standard verification across donors"

`Features:`

View expiry date, pickup window, temperature for each donation

Packaging/traceability data (batch ID, container info)

Cannot accept donations missing safety data

Compliance information in receiver dashboard


3. [#9 - 8. Pickup Coordination & Proof of Handoff](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/9) 

`Addresses:`

"Lack of standard verification across donors"

"If I can trust the data and timing" (proof-of-handoff)

`Features:`


Status tracking (Claimed → Ready → Completed)

Timestamp documentation

Event logs for audit trail


Child Tasks: #72, #73, #74

4. [#4 - 3. Smart Matching System](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/4)


`Addresses:`

"Receive reliable notifications of available food nearby"

Automated matching vs. manual phone calls

 Respects nonprofit capacity (400 meals/day)

`Features:`

Real-time matching based on location and food type

Receiver preferences & capacity

Instant notifications 


5. [#12 - 11. Logistics & Pickup Scheduling](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/12)

`Addresses:`

"Small van for pickups" (schedule efficiently)

"Works mostly mornings" (confirm compatible time slots)


Prevent "donations occasionally spoil" (better timing)

`Features:`

View proposed pickup time slots

Confirm slots that work for morning prep

Prevent scheduling conflicts

Display confirmations



6. [#10 - 9. Receiver Impact Dashboard](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/10)\

`Addresses:`

"If I can trust the data... I can feed twice as many people"

Show social impact of donations received

`Features:`

Metrics: total meals received, people supported

Charts and visualizations

Dynamic updates


7. [#20 - 15. Notifications & Alerts](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/20) 


`Addresses:`

"Receive reliable notifications"

Replace "over-reliance on manual phone calls"

"Limited IT staff" (simple notification system)

`Features:`

Real-time notifications for new donations

Pickup reminders



8. [#89 - 16. Donor–Receiver Messaging System](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/89) 

`Addresses:`

Replace "over-reliance on manual phone calls"

Coordinate pickup details directly

Clarify safety/packaging questions

`Features:`

Real-time messaging with donors

Message history per donation


Child Tasks: #90, #91, #92
9. [#15 - 14. Donation History & Activity Timeline](https://github.com/SOEN490-CAPSTONE2026/FoodFlow/issues/15)

`Addresses:`


Better tracking than "spreadsheets and Google Forms"


Grant accountability


"If I can trust the data and timing"

`Features:`

Chronological list of all claims

Filter by date range and status

activity logs



