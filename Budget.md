# Budget

---

## 1. Overview

The project is developed with **open-source frameworks** and deployed using **Railway**, a cloud platform that simplifies containerized deployment and includes PostgreSQL hosting.  
By minimizing paid dependencies and leveraging student benefits, FoodFlow remains cost-effective, ensuring that every resource is directed toward building real community impact rather than infrastructure overhead.

This approach aligns with **UN SDG 2 (Zero Hunger)** and **SDG 12 (Responsible Consumption & Production)**.

---

## 2. Development Effort Breakdown (by Features, User Stories, and Hours)

To provide transparency on development effort, this section breaks down the **main implemented features**, their scope, and the **estimated engineering hours** required to deliver them.

Hours are based on:
- task breakdowns written in GitHub issues,
- story points (1 SP ≈ 3–5 hours, average ≈ 4),
- pull request size, complexity, and test coverage.

The table also shows the **equivalent professional cost** using a conservative **$30 CAD/hour** junior developer rate.

| Epic / Feature | Related User Stories | Engineering Tasks | Est. Hours | Cost at $30/hr (CAD) | Evidence |
|---------------|----------------------|-----------------------------|------------|----------------------|----------|
| **Account Creation & Login** | #2, #16–#19, #210, #211 | User schema, JWT authentication, registration & login flows, password reset, profile updates, unit & integration tests | ≈ 240 | $7,200 | PRs #21, #25, #30, #238, #252, #311 |
| **Post Food Surplus** | #3, #36, #37, #188 | Surplus post schema, multi-step form, validation logic, image upload, edit flow, automated tests | ≈ 180 | $5,400 | PRs #54, #70, #245, #267 |
| **Receiver Browsing & Claiming** | #7, #38–#40, #83 | Browse feed, filters, claim flow, WebSocket updates, donor sync, test coverage | ≈ 200 | $6,000 | PRs #66, #68, #83, #101, #140 |
| **Pickup Coordination & Proof of Handoff** | #9, #72–#77 | Status transitions, OTP confirmation, pickup scheduling, timeline logging, validation | ≈ 160 | $4,800 | PRs #133, #170, #264, #268 |
| **Messaging System** | #89–#92, #189 | Real-time chat, conversation handling, unread indicators, message history, tests | ≈ 220 | $6,600 | PRs #102, #130, #243, #259 |
| **Smart Matching System** | #4, #174, #175, #206 | Receiver preferences, matching logic, recommendations, smart notifications | ≈ 120 | $3,600 | PRs #194, #196, #199, #206 |
| **Admin Moderation & Audit** | #11, #218–#220, #285 | Admin dashboards, user control, dispute handling, audit logs, admin actions | ≈ 200 | $6,000 | PRs #230, #236, #246, #250 |
| **Feedback & Rating System** | #14, #221, #222 | Ratings, feedback flow, admin thresholds, UI integration, tests | ≈ 100 | $3,000 | PRs #249, #275 |
| **Food Safety & Compliance** | #5, #214–#216 | Expiry rules, temperature & packaging data, pickup evidence validation | ≈ 90 | $2,700 | PRs #245, #247 |
| **Notifications & Alerts** | #20, #208, #223 | Notification preferences, email/SMS triggers, real-time alerts | ≈ 100 | $3,000 | PRs #199, #248 |
| **Infrastructure & DevOps** | CI/CD, Docker, DB, metrics | CI pipelines, Docker setup, database migrations, monitoring & metrics | ≈ 120 | $3,600 | PRs #26, #35, #159 |
| **UI/UX & Frontend Enhancements** | Dashboards, navigation, help | Layouts, responsive UI, language switcher preparation, component tests | ≈ 160 | $4,800 | PRs #43, #57, #316 |
| **Documentation & Wiki** | Architecture, testing, UAT | Diagrams, testing plan, deployment docs, risks, budget documentation | ≈ 80 | $2,400 | Issues #294–#310 |
| **Bug Fixes & Refactors** | Various | Bug fixes, migration fixes, validation updates, code cleanup | ≈ 100 | $3,000 | PRs #255–#271 |
| **Gamification & Achievement System** | Epic #320 (stories listed as #491-1 … #491-7 in epic) | Achievement schema, points engine, badge unlock logic, dashboards (donor/receiver), achievements page + leaderboard, notifications, tests | ≈ 200 | $6,000 | Epic #320 |
| **Donation AI Automation (Matching / Scheduling / Categorization)** | Epic #381 (2 sub-issues referenced on epic) | AI matching + recommendations design, integrate model/API, store AI actions, backend endpoints, frontend UI for suggestions, tests | ≈ 120 | $3,600 | Epic #381 |
| **SEO + Production Deployment** | #421, #422, #423 | robots.txt + sitemap + canonical/meta + noindex, Search Console verification, GA4 integration + event tracking + docs, production readiness validation | ≈ 30 | $900 | Epic #421; Stories #422, #423 |
| **Platform Monetization** | #434, #435, #436 | Stripe/payment infrastructure, webhooks, invoices/refunds, payment history UI; “Donate Now” UX, donation stats/history, badges, impact metrics, QA/testing | ≈ 70 | $2,100 | Epic #434; Stories #435, #436 |

**Total Estimated Development Time:** **≈ 2,320 hours**  
**Equivalent Professional Cost (@ $30/hr):** **≈ $69,600 CAD**

> This estimate reflects **productive engineering time only** and is intentionally conservative.

---

## 2.1 Interpretation of Development Cost Estimates

The feature-based cost above represents **direct implementation work** (coding, testing, fixing bugs).  
In professional environments, projects are **not budgeted only on productive coding hours**.

Paid time also includes:
- planning and sprint meetings  
- coordination between teams and stakeholders  
- code reviews and design discussions  
- QA cycles, regression testing, and rework  
- documentation, onboarding, and handover  
- delays, blockers, and context switching  

As a result, **only 50–65% of paid time is typically productive engineering work**.

### Adjusting for Realistic Paid Time

Using a standard **60% productivity assumption** (Sommerville, 2016; Boehm et al., 2000):

- Productive engineering time: ≈ **2,320 hours**  
- Equivalent paid hours:  
Equivalent paid hours = **2,320 / 0.60 ≈ 3,867 paid hours**

At **$30 CAD/hour**, this already yields:

- **≈ $116,000 CAD** in paid development time

### Role-Based Cost Structure

The feature-based estimate assumes a **single flat developer rate**, which is not realistic in industry.  
Professional teams include multiple roles with different rates:

- developers (junior/mid)  
- senior developers / technical leads  
- QA and testing roles  
- project management  
- DevOps and infrastructure support  

Using a **conservative blended rate** of **$40–45 CAD/hour** for the same ~3,867 paid hours results in:

- **≈ $155,000 – $174,000 CAD** in development cost

### Non-Development Professional Costs

A production-ready system would also require:

- security and privacy reviews  
- legal and liability considerations related to food handling  
- insurance and compliance checks  
- monitoring, backups, and reliability tooling  
- contingency for launch and early maintenance  

These costs are **standard in real deployments** and are **not reflected** in the feature-based estimate.

---

## 3. Estimated Operational Cost Breakdown (in CAD)

This section details the **actual operational costs** required to run FoodFlow.

| Category | Description | Estimated Cost (per month) | Reference / Justification |
|-----------|--------------|-----------------------------|----------------------------|
| **Hosting / Cloud Services** | Deployment and hosting through **Railway** (includes containers and PostgreSQL database). | **$10–$25** | Railway Hobby Plan supports backend and database containers. |
| **Database (PostgreSQL)** | Integrated with Railway — no separate instance required. | **Included** | PostgreSQL database hosted in the same environment. |
| **APIs & Integrations** | **Google Maps API** for location-based matching and distance calculation. | **$0–$10** | $300 CAD annual free credit and generous free usage. |
| **Frontend Framework** | **React.js** (open source). | **$0** | MIT license. |
| **Backend Framework** | **Spring Boot (Java)**. | **$0** | Apache 2.0 license. |
| **Design Tools** | **Figma Education Plan** and **Canva Education License**. | **$0** | Free for educational projects. |
| **Domain & SSL** | Custom domain + SSL certificate. | **$20/year (~$1.67/month)** | Free SSL via Let’s Encrypt. |
| **Miscellaneous / Testing Tools** | Postman, Jest, GitHub Actions, local testing. | **$0** | Open-source or GitHub Education. |

**Total Estimated Monthly Cost (MVP):** **≈ $15–$35 CAD**  
**Total Estimated Annual Cost:** **≈ $180–$420 CAD**

---

## 4. Cost Justification

- **Railway Integration:** Hosting and database combined into one low-cost service.  
- **Open-Source Stack:** No licensing fees (React, Spring Boot, PostgreSQL).  
- **Educational Tools:** Design and CI tools are free through student plans.  
- **API Free Quotas:** Google Maps free tier supports early usage.

---

## 5. Hardware & Volunteer Contributions

- Development uses **personal laptops** only.  
- Stakeholder feedback and user testing are **voluntary**.  
- All development, documentation, and testing work is **unpaid**, keeping financial costs minimal.

---

## 6. Comparative Budget

| Stage | Scope | Monthly Estimate (CAD) | Description / Justification |
|--------|--------|------------------------|------------------------------|
| **MVP / Capstone Phase** | Hosted on Railway, small-scale user base. | **$15–$35** | Includes container hosting, domain, and API usage within free limits. |
| **Full Deployment** | Public release with higher data volume and domain scaling. | **$50–$100** | Upgraded Railway plan and domain renewal. |
| **Scale-Up (NGO or City Partnership)** | Regional or multi-city rollout. | **$150+** | Load balancing, higher Railway usage, and API scaling. |

---

## 7. Cost Mitigation Plan

- Use **GitHub Education Credits** and Railway free tiers during development.  
- Optimize container usage to reduce idle resource cost.  
- Cache API calls and limit unnecessary requests.  
- Use **open-source CI/CD tools** and volunteer testing.

---

## 8. Sustainability Alignment

FoodFlow’s budget strategy:
- Keeps deployment affordable for community organizations.  
- Uses efficient cloud infrastructure.  
- Ensures savings directly support social impact rather than overhead.

---

## 9. Professional Employment Scenario (Reconciled)

This section estimates the **value of FoodFlow if built by paid professionals**, reconciling the feature-based estimate with a full professional project budget.

### Capstone Reality

- **Team:** 11 students  
- **Duration:** September–April (~8 months)  
- **Required workload:** 11.25 hrs/week/student  
- **Total effort:** ≈ **2,600 person-hours**  
- **Estimated productive work:** ≈ **2,320 hours**

---

### Professional Cost Interpretation

When realistic productivity, role diversity, and mandatory professional overhead are included:

- **Adjusted paid development cost:** ≈ **$155,000 – $174,000 CAD**  
- **Security, legal, compliance, insurance:** ≈ **$50,000 – $60,000 CAD**  
- **Contingency and launch overhead:** ≈ **$15,000 – $20,000 CAD**

### Total Professional Project Value

**≈ $220,000 – $250,000 CAD**, which aligns with the previously estimated **≈ $223,000 CAD** range for a full professional delivery.

---

### Interpretation

- The feature-based estimate shows **what was built and the direct engineering effort required**.  
- The professional estimate reflects **how such a system would be budgeted in industry**.  
- Operational costs remain low compared to development cost, making FoodFlow realistic to deploy and scale.

## References

1. Sommerville, I. (2016). *Software Engineering* (10th ed.). Pearson Education.  
2. Boehm, B., Abts, C., Brown, A. W., Chulani, S., Clark, B. K., Horowitz, E., Madachy, R., Reifer, D., & Steece, B. (2000). *Software Cost Estimation with COCOMO II*. Prentice Hall.