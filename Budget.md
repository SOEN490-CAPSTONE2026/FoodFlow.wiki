# Budget

---

## 1. Overview

The project is developed with **open-source frameworks** and deployed using **Railway**, a cloud platform that simplifies containerized deployment and includes PostgreSQL hosting.  
By minimizing paid dependencies and leveraging student benefits, FoodFlow remains cost-effective, ensuring that every resource is directed toward building real community impact rather than infrastructure overhead.  
This approach aligns with **UN SDG 2 (Zero Hunger)** and **SDG 12 (Responsible Consumption & Production)**.

---

## 2. Estimated Cost Breakdown (in CAD)

| Category | Description | Estimated Cost (per month) | Reference / Justification |
|-----------|--------------|-----------------------------|----------------------------|
| **Hosting / Cloud Services** | Deployment and hosting through **Railway** (includes containers and PostgreSQL database). | **$10–$25** | Railway’s Hobby Plan supports backend and database containers. [Railway Pricing](https://railway.app/pricing) |
| **Database (PostgreSQL)** | Integrated with Railway — no separate instance required. | **Included** | PostgreSQL database hosted inside Railway’s same environment. |
| **APIs & Integrations** | **Google Maps API** for location-based matching and distance calculation. | **$0–$10** | Google Maps provides a $300 CAD annual free credit and 28,000 map loads/month at no cost. |
| **Frontend Framework** | **React.js** (open source). | **$0** | React is open source under the MIT license; no usage cost. |
| **Backend Framework** | **Spring Boot (Java)** for core logic and API services. | **$0** | Open source under Apache 2.0 license. |
| **Design Tools** | **Figma Education Plan** and **Canva Education License** for UI/UX design. | **$0** | Free for verified student accounts and educational projects. [Figma for Education](https://www.figma.com/education/) |
| **Domain & SSL** | Custom domain (e.g., *foodflow.ca*) with SSL certificate. | **$20/year (~$1.67/month)** | Domain purchased via Namecheap or Google Domains with free SSL via Let’s Encrypt. |
| **Miscellaneous / Testing Tools** | **Postman**, **Jest**, **GitHub Actions (CI/CD)**, and local testing environments. | **$0** | All are open-source or free under GitHub Education. |

**Total Estimated Monthly Cost (MVP):** **≈ $15–$35 CAD**  
**Total Estimated Annual Cost (Full Deployment):** **≈ $180–$420 CAD**

---

## 3. Cost Justification

* **Railway Integration:** Combines hosting and database into one cost-effective service, no need for multiple providers.  
* **Open-Source Stack:** React, Spring Boot, and PostgreSQL all run on open licenses (MIT, Apache 2.0, PostgreSQL License).  
* **Free Educational Tools:** Figma and Canva cover design needs under the Education Plan.  
* **API Free Quotas:** Google Maps provides a generous monthly free quota suitable for the platform’s early user base.  

---

## 4. Hardware & Volunteer Contributions

* Development uses **personal laptops**; no dedicated hardware purchase required.  
* **Stakeholder collaboration** and user testing are performed voluntarily.  
* The team contributes development, documentation, and testing time without any financial compensation, keeping total costs minimal.  

---

## 5. Comparative Budget

| Stage | Scope | Monthly Estimate (CAD) | Description / Justification |
|--------|--------|------------------------|------------------------------|
| **MVP / Capstone Phase** | Hosted on Railway, small-scale user base. | **$15–$35** | Includes container hosting, domain, and API usage within free limits. |
| **Full Deployment** | Public release with higher data volume and domain scaling. | **$50–$100** | Upgraded Railway plan and domain renewal. |
| **Scale-Up (NGO or City Partnership)** | Regional or multi-city rollout. | **$150+** | Load balancing, higher Railway usage, and API scaling. |

---

## 6. Cost Mitigation Plan

* **Use of GitHub Education Credits** and Railway’s free-tier usage during development.  
* **Efficient container deployment** to reduce idle resource usage and cost.  
* **Limit API requests** by caching frequent queries and using bounding boxes for location searches.  
* **Open-source CI/CD tools** (GitHub Actions) to automate testing without paid services.  
* **Volunteer-based QA testing** and stakeholder reviews instead of external contractors.  

---


## 7. Sustainability Alignment

FoodFlow’s budget strategy reinforces its **social and environmental mission**:
- Keeps deployment affordable so community organizations can participate without high IT costs.  
- Uses **low-emission cloud infrastructure** (Railway runs on carbon-neutral AWS regions).  
- Ensures that cost efficiency translates directly into **greater social reach**.

## 8. Professional Employment Scenario

If FoodFlow were developed and deployed professionally, the total estimated project value for the **full Capstone development period (September to April)** would be **approximately $223,000 CAD**.  
This estimate represents the cost of developing, testing, and deploying FoodFlow as a complete, production-ready system over eight months.

### Breakdown of the $223K Estimate

| Category | Description | Estimated Cost (CAD) |
|-----------|--------------|----------------------|
| **Development Labor** | Equivalent of **11 part-time developers** (≈ 20 hours/week × 8 months × $30/hour). Covers frontend, backend, database, UI/UX design, and QA work completed during the Capstone period. | **≈ $211,000** |
| **Operational & Legal Costs** | Annual recurring expenses for **licenses, compliance, and insurance**. Includes: software license, data-privacy audit, and liability insurance for food hand-offs. | **≈ $4,000 – $5,000 / year** |
| **Infrastructure & Monitoring** | Secure **cloud storage**, **daily database backups**, and **system monitoring tools** for reliability and data protection. | **≈ $2,000 – $3,000 / year** |
| **Maintenance & Support** | Ongoing updates, bug fixes, and user support handled by **1–2 part-time developers** after deployment. | **≈ $5,000 – $7,000 / year** |
| **Agile Management & QA** | Transition from academic sprints to a **professional agile workflow**, adding roles such as **Product Owner**, **Project Manager**, and **QA Engineer** for structured release cycles. | **Included in labor estimate** |

### Interpretation

- The **$223K total** reflects the **entire value of the Capstone project** if it had been developed by paid professionals over eight months.  
- After deployment, FoodFlow could operate sustainably at around **$12K – $15K per year**, covering hosting, compliance, and continuous improvements.  
- This professional projection highlights the real-world scale of FoodFlow’s development effort, demonstrating its potential as a sustainable and socially impactful platform.
