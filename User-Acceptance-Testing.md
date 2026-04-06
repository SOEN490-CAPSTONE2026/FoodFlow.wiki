# Release 3 UAT
# Release 2 UAT

## Testing Plan and Metrics

The User Acceptance Testing (UAT) phase for Release 2 was conducted using Maze to evaluate the complete end-to-end workflow of the FoodFlow platform. This testing focused on the full donation lifecycle, from donor registration through pickup confirmation and review, to assess task completion, user flow continuity, and overall platform usability across both donor and receiver roles. In contrast to Release 1 UAT, the participant pool included members of Concordia food initiatives such as People’s Potato and Le Frigo Vert. In addition, the stakeholder was asked to freely explore the FoodFlow website and provide more personalized feedback.

---

## Five Primary User Flows Tested

---

## 1. Donor Account Creation

### Test Scenario
New users representing organizations with surplus food create a donor account on the FoodFlow platform, completing the full registration process.

### Test Cases
- New donor successfully navigates to registration page
- Registration form accepts all required donor information
- System validates email format and password requirements
- Account creation confirmation is displayed
- User credentials are stored and functional for future login

### Usability Metrics
- **Task Completion Rate (%)**: Users who successfully complete donor registration
- **Time on Task (seconds)**: Average time to complete registration process
- **Error Rate**: Number of validation errors or failed attempts before success
- **User Satisfaction (1–10 scale)**: How easy was the registration process

### Success Criteria
≥ 85% task completion, < 90 seconds average registration time, < 2 errors per user, satisfaction ≥ 7/10

### Test Results

**Completion Rate**: 33.3%  
**Average Duration**: 120.8 seconds

**Analysis**: The low completion rate indicates significant barriers in the donor registration process. The extended average time suggests users are encountering confusion or missing information during registration.

---

## 2. Create Donation Post

### Test Scenario
Authenticated donor creates a new donation post for surplus food with specific pickup time requirements.

### Test Cases
- Donor successfully accesses donation creation form from dashboard
- All required fields (food item, quantity, pickup time, location) are completed
- System accepts today's date with 12:00 AM to 11:45 PM pickup window
- Donation post is successfully submitted
- Confirmation message is displayed
- Donation appears in active listings

### Usability Metrics
- **Completion Rate**: % of donors who successfully create and publish a donation
- **Time on Task**: Duration from form access to successful submission
- **Error Rate**: Incorrect field entries, missing data, or submission failures
- **Satisfaction**: Clarity of form fields and submission process (1–10 scale)

### Success Criteria
≥ 90% completion rate, < 120 seconds average time, < 1.5 errors per user, satisfaction ≥ 7/10

### Test Results

**Completion Rate**: 60%  
**Average Duration**: 115.5 seconds

**Analysis**: Moderate completion rate suggests some users struggle with form completion. The time spent is within acceptable range, but the 40% abandonment rate indicates potential issues with form clarity or required field indicators.

---

## 3. Claim Donation (Receiver)

### Test Scenario
Receiver logs in with provided test credentials, browses available donations, applies filters as needed, and claims a specific donation created in the previous task.

### Test Cases
- Receiver successfully logs in using test credentials (receiver@mail.com / password)
- Donation feed displays all available donations
- Filters function correctly to narrow down listings
- Previously created donation is visible and accessible
- Claim button is functional and clearly labeled
- Claim action updates donation status immediately
- Claimed donation is locked from other receivers
- Confirmation of successful claim is displayed

### Usability Metrics
- **Completion Rate**: % of receivers who successfully claim the target donation
- **Time on Task**: Time to locate and claim the specific donation
- **Error Rate**: Failed claims, inability to find donation, or mis-clicks
- **Navigation Satisfaction**: Clarity of filters and claim process (1–10 scale)

### Success Criteria
≥ 85% completion rate, < 90 seconds average time, < 1 error per user, satisfaction ≥ 7/10

### Test Results

**Completion Rate**: 57.1%  
**Average Duration**: 61.4 seconds

**Analysis**: The 57.1% completion rate reveals challenges in the claiming process. While the task duration is reasonable, nearly half of users failed to complete the claim, suggesting issues with donation visibility, filter functionality, or claim button clarity.

---

## 4. Send Pickup Code via Chat

### Test Scenario
Receiver navigates to their claims, locates pickup code for the claimed donation, and sends it to the donor through the in-app chat system.

### Test Cases
- Receiver successfully navigates to "My Claims" section
- Claimed donation is visible in claims list
- Pickup code is clearly displayed in claim details
- Chat interface is accessible from claim details
- Message with pickup code is successfully sent to donor
- Sent message appears in conversation thread
- Delivery confirmation is displayed

### Usability Metrics
- **Completion Rate**: % of receivers who successfully send pickup code via chat
- **Time on Task**: Duration from viewing claims to sending message
- **Error Rate**: Navigation failures, code copying errors, or failed message sends
- **Satisfaction**: Ease of finding code and using chat interface (1–10 scale)

### Success Criteria
≥ 80% completion rate, < 120 seconds average time, < 2 errors per user, satisfaction ≥ 6/10

### Test Results

**Completion Rate**: 14.3%  
**Average Duration**: 151.8 seconds

**Analysis**: This task showed the lowest completion rate (14.3%), indicating critical usability issues. The extended duration suggests users struggled to locate the pickup code, navigate to chat, or complete the messaging action. This represents a major pain point in the user flow.

---

## 5. Confirm Pickup and Leave Review (Donor)

### Test Scenario
Donor logs back in, retrieves pickup code from chat, confirms donation pickup using the code, and completes a review for the receiver.

### Test Cases
- Donor successfully logs in with previously created credentials
- Chat interface displays conversation with receiver
- Pickup code is visible and can be copied from chat
- Donor navigates to the claimed donation
- Pickup confirmation interface is accessible
- Pickup code field accepts and validates the code
- Successful pickup confirmation is displayed
- Review interface is accessible post-confirmation
- Review is successfully submitted for receiver

### Usability Metrics
- **Completion Rate**: % of donors who complete pickup confirmation and review
- **Time on Task**: Total time to confirm pickup and submit review
- **Error Rate**: Code entry errors, navigation failures, or submission issues
- **Satisfaction**: Clarity of pickup confirmation and review process (1–10 scale)

### Success Criteria
≥ 75% completion rate, < 90 seconds average time, < 2 errors per user, satisfaction ≥ 6/10

### Test Results

**Completion Rate**: 50%  
**Average Duration**: 52.8 seconds

**Analysis**: Half of users successfully completed this final task. The relatively short duration for completers suggests the process is straightforward for those who understand it, but the 50% failure rate indicates confusion or unclear instructions for the pickup confirmation workflow.

---

## Stakeholder Feedback

In addition to structured user testing, FoodFlow's primary stakeholder was invited to explore the platform independently and provide targeted feedback on specific functionalities. This open-ended evaluation session complemented the formal UAT by capturing expert insights from the perspective of domain knowledge and business requirements.

Key stakeholder observations and recommendations are documented in the [Stakeholder Feedback Report](https://docs.google.com/document/d/1EW3ZGio050Ui5ylXa3clTrvVICAWXaIZFKKSlj2SlRI/edit?usp=sharing) and address areas including data consent auditing, localization filter fixes, AI-powered expiry estimation with manual override, annual impact report export functionality, and security enhancements such as password strength requirements and rate-limiting for password reset requests.

---

## Summary

The Release 2 UAT results reveal significant challenges in FoodFlow's end-to-end donation workflow, with completion rates ranging from 14.3% to 60% across the five tested flows. The average task completion time was approximately 100 seconds, with the overall user satisfaction rating averaging 6.3/10 (on a scale where 10 is easiest).

Complete user testing results and detailed analytics are available in the [full Maze report](https://app.maze.co/report/Release-2-User-Acceptance-Testing/tbsp5fa7mkpni1fy/intro)

### Key Findings

**Completion Rate Analysis:**
- Highest success: Create Donation Post (60%)
- Moderate success: Claim Donation (57.1%), Confirm Pickup & Review (50%)
- Critical failures: Send Pickup Code (14.3%), Donor Registration (33.3%)

**Critical Pain Points:**
1. **Pickup Code Workflow**: The pickup code system showed severe usability issues, with only 14.3% of users successfully sending the code via chat. This represents the most significant barrier in the donation lifecycle.

2. **Donor Registration**: The 33.3% completion rate and 120.8-second average duration indicate that new donors face substantial obstacles when joining the platform.

3. **Claiming Process**: The 57.1% completion rate suggests donors and receivers struggle to connect through the platform's core matching functionality.

### User Feedback Highlights

Participants provided specific improvement suggestions:

- **Donation Card Interaction**: Users want to click directly on donation cards to reveal details, rather than using a separate "View Details" arrow
- **Pickup Confirmation Method**: The pickup code system is seen as cumbersome and unintuitive; users request a more streamlined confirmation process
- **Button Layout**: Navigation and action buttons need more intuitive placement and clearer visual hierarchy

### Improvements for Release 3

Based on these results, the following improvements are critical:

1. **Redesign Pickup Confirmation Flow**: Replace or significantly simplify the pickup code system. Consider alternatives like one-click confirmation or QR code scanning.

2. **Improve Donation Card UX**: Make entire donation cards clickable and ensure claim buttons are prominent and clearly labeled.

3. **Add Visual Feedback**: Implement immediate feedback for all user actions, especially for claiming donations and sending messages.

4. **Optimize Button Placement**: Conduct card sorting or A/B testing to determine optimal button layouts for primary actions.

### Conclusion

While FoodFlow demonstrates a solid conceptual foundation for food donation management, Release 2 testing reveals that the platform is not yet ready for production use. The 6.3/10 average ease-of-use rating and sub-60% completion rates across most flows indicate that significant UX refinement is needed. The next release should prioritize simplifying the pickup confirmation process, improving donor onboarding, and ensuring consistent, clear feedback throughout all user interactions.

---
---

# Release 1 UAT
## Testing Plan and metrics 
The User Acceptance Testing (UAT) phase was conducted using Maze to assess how effectively users interact with the FoodFlow platform. The goal was to evaluate task clarity, ease of navigation, and overall usability across key tasks such as account creation, donation posting, claiming items, viewing pickup details, and contacting donors. 


## Five primary user flows were tested, covering the donor and receiver roles:

## 1. Login / Sign Up
Test Scenario
Users (donor, receiver, and admin) log in, create accounts, and log out of the system.

**_Test Cases_**

New users successfully sign up with required information (email, password, user type).

Existing users log in with correct credentials.

Error messages appear for invalid credentials or missing fields.

_**Usability Metrics**_

• Task Completion Rate (%): Users who successfully complete login/signup/logout.

• Time on Task (seconds): Average time to complete each action.

• Error Rate: Number of incorrect attempts or validation errors before success.

• User Satisfaction (1–5 scale): How easy was the task.

_**Success Criteria**_
≥ 90% task completion, < 60 seconds average login/signup time, < 1 error per user.

### Test Results: 

Result Report: https://app.maze.co/report/Release-1-User-Acceptance-Testing/gggn67mhohwpxs/8c187c2b

<img width="1078" height="403" alt="image" src="https://github.com/user-attachments/assets/1ba0a784-d954-4945-bc59-c2eb9d787473" />

***

## 2. Messaging (for Donor and Receiver)

_**Test Scenario**_

Both donor and receiver send, receive, and read messages related to a specific donation.

**_Test Cases_**

Donor sends a message to a receiver after donation post creation.

Receiver replies successfully; conversation updates in real time.

Notification badge appears for unread messages.

Conversation history is accessible and accurate for both sides.

_**Usability Metrics**_

• Completion Rate: Percentage of users who send and read a message successfully.

• Response Time: Time between sending and receiving a message (system latency perception).

• Error Rate: Number of failed sends or confusion in message threading.

• Satisfaction Score: Users rate clarity of chat interface and message visibility.

_**Success Criteria**_

≥ 90% of participants exchange messages successfully with < 3 seconds perceived delay.

### Test Results:

Result Report: https://app.maze.co/report/Release-1-User-Acceptance-Testing/gggn67mhohwpxs/a650c120

<img width="1072" height="362" alt="image" src="https://github.com/user-attachments/assets/1e3f239b-1a4d-402e-8d42-a4fb741ae946" />

***

## 3. Create Donation (Donor “Donate More” Action)

_**Test Scenario**_

Donor creates a new donation post to share surplus food.

_**Test Cases**_

Donor selects “Donate More” from the dashboard.

System displays donation form.

Donor successfully submits form and receives confirmation message.

Donation appears in active posts list.

_**Usability Metrics**_

• Completion Rate: % of donors who complete donation creation without help.

• Time on Task: Duration from clicking “Donate More” to submission.

• Error Rate: Incorrect field entries, missing data, or submission errors.

• Satisfaction: Ease of finding and completing the action.

_**Success Criteria**_

≥ 95% completion rate, < 2 minutes average time, and satisfaction ≥ 4/5.

### Test Results:

Result Report: https://app.maze.co/report/Release-1-User-Acceptance-Testing/gggn67mhohwpxs/8554f3f5

<img width="1060" height="380" alt="image" src="https://github.com/user-attachments/assets/a4982087-706c-43b7-9045-580cda2be85f" />


***

## 4. Receiver: View, Claim, Cancel, and Filter Donations

_**Test Scenario**_

Receiver explores donation listings, filters them, claims a suitable one, and cancels if necessary.

**_Test Cases_**

Receiver opens the donation feed and views available posts.

Filters by location, expiry, or food type.

Claims one donation successfully and sees updated status.

Cancels a claimed donation and verifies it reappears for others.

Confirms that claimed posts are locked to prevent double claims.

_**Usability Metrics**_

• Completion Rate: % of users who complete the full claim/cancel cycle.

• Time on Task: Time to locate and claim a desired post.

• Error Rate: Failed claims, unclear status updates, or mis-clicks.

• Navigation Satisfaction: Clarity of filters and claim buttons (1–5 scale).

_**Success Criteria**_

≥ 90% of users complete the process successfully, < 3 minutes average, satisfaction ≥ 4/5.

### Test Results:

Result Report: https://app.maze.co/report/Release-1-User-Acceptance-Testing/gggn67mhohwpxs/c70a92b0

<img width="1043" height="469" alt="image" src="https://github.com/user-attachments/assets/b9dbdf68-cfee-47d1-b68a-a124581eb76b" />


***

## 5. View Details of Pickup Item (Receiver)

**_Test Scenario_**

Receiver opens a claimed donation to review pickup details, expiry, and packaging information.

**_Test Cases_**

Receiver opens donation detail view from feed or dashboard.

Information displayed includes food type, quantity, expiry date, pickup window, location, and donor contact.

Receiver navigates back without confusion or data loss.

**_Usability Metrics_**

• Accuracy: % of users who can correctly identify expiry and pickup info.

• Completion Time: Seconds to find the needed detail.

• Satisfaction: Clarity and layout of detail page (1–5 scale).

**_Success Criteria_**

100% accuracy in locating key info, < 30 seconds navigation time, ≥ 4/5 satisfaction score.

## Test results 

Result Report: https://app.maze.co/report/Release-1-User-Acceptance-Testing/gggn67mhohwpxs/32bec7e9

<img width="1071" height="377" alt="image" src="https://github.com/user-attachments/assets/974f234d-8140-4034-b2ce-c4b77f1762eb" />


***
## Summary 
The Maze User Acceptance Testing (UAT) results show that while the FoodFlow platform demonstrates a clear concept and logical flow, several usability issues prevent users from completing tasks efficiently.

Across the five tested flows, completion rates ranged between 33% and 75%, with an average time on task of approximately 55 seconds.
The highest success rate was observed for View Pickup Details (75%), followed by Contact the Donor (66.7%), while the lowest was Claim a Donation as a Receiver (33.3%).

Despite this, most participants described the platform as clear, easy to understand, and well-structured, confirming that the design foundations are solid but require refinement in execution.

Participant feedback highlights specific areas for improvement:

Feedback Report: https://app.maze.co/report/Release-1-User-Acceptance-Testing/gggn67mhohwpxs/69f435d8

* Logging out was not clear.

* Form completion felt long.

* Registration states between donors and receivers overlapped, causing confusion.

* Users suggested adding clear required-field indicators, multi-day pickup options, and the ability to group multiple food items under one donation.

* Messaging functionality worked but lacked immediate feedback when starting new chats.

* Some users requested a dedicated “Message Donor” shortcut from claimed items.

Although 43–75% of missions were completed, the unfinished attempts reflect a need for improved feedback visibility and clearer task cues.

Overall, the results suggest that FoodFlow’s user experience is promising.
The next iteration should focus on simplifying user flows, improving responsiveness, and ensuring every task can be completed intuitively end-to-end.
