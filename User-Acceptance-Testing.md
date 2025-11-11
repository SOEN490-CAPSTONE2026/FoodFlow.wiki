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
