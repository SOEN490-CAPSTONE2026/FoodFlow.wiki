# Release 3 UAT

User Acceptance Testing (UAT) for Release 3 focused on evaluating the usability of the FoodFlow platform through real interactions with potential users. While earlier testing phases focused mainly on verifying that the main workflows of the platform were functional, this phase aimed to evaluate how real users interact with the platform after several iterations of improvements and feature additions.

The objective of this testing phase was to determine whether users could successfully perform the core tasks required to interact with the system while also collecting feedback about usability, interface clarity, and workflow efficiency.

For this release, testing scenarios were organized according to the different roles present in the platform. Tasks were separated into three categories:

Donor tasks  
Receiver tasks  
Administrator tasks  

This structure allowed the platform to be evaluated from multiple perspectives while ensuring that each role’s main responsibilities were properly tested.

# Donor - UAT

## Methodology

The donor testing phase evaluated how individuals working in food service environments interact with the FoodFlow platform when performing common donation related tasks.

User testing sessions were conducted with 10 participants working in the food service industry. Participants included restaurant employees, café workers, supermarket staff, and food vendors. These individuals frequently deal with surplus food in their daily work and therefore represent realistic users of the platform.

Testing was conducted through guided sessions using direct observation instead of remote testing links. This approach was chosen because it allowed the researcher to observe how participants actually interacted with the platform while performing the tasks.

Direct observation made it possible to identify moments where users hesitated, struggled to locate features, or misunderstood elements of the interface. Participants were also encouraged to share their thoughts while performing the tasks, which provided useful qualitative insights about the user experience.

Another advantage of this approach was that feedback could be collected immediately after each task while the interaction was still fresh in the participant’s mind. This helped capture practical suggestions based on the participants’ real work environments in the food service industry.

Each testing session lasted between 5 and 15 minutes depending on the participant’s familiarity with digital tools and the time needed to complete the tasks. The average session duration was approximately 9 minutes.

Although the number of participants was limited, usability research shows that even small sample sizes are sufficient to identify most usability issues during early stage product evaluation. The goal of this testing phase was therefore to identify usability barriers and gather practical feedback rather than produce statistically generalizable results.

## Metrics Collected

The following metrics were recorded during the testing sessions.

Task success rate  
Percentage of users who completed the task successfully

Completion time  
Time required for participants to complete each task

Satisfaction score  
Participant rating of the feature on a scale from 1 to 10

Manual corrections  
Number of edits required after AI generated outputs for the AI donation task

These metrics allowed both quantitative performance evaluation and qualitative usability feedback to be collected.

# Donor Tasks Evaluated

Participants were asked to complete three tasks designed to represent realistic donor interactions with the platform.

| Scenario | Description |
|--------|--------|
| Tutorial | Complete the onboarding tutorial for donors |
| Create Donation with AI | Create a donation using the AI assistant |
| CSV Export | Export impact dashboard data using the export functionality |

# Task 1 Tutorial

## Test Scenario

Participants accessed the platform as first time donors and completed the onboarding tutorial that introduces the main platform features and navigation.

The goal of this task was to determine whether the tutorial helps new donors understand the platform before attempting to create donations.

## Test Cases

Start the onboarding tutorial

Navigate through the tutorial cards

Understand the main platform features explained in the tutorial

Complete the tutorial without assistance

## Success Criteria

Completion rate at least 85 percent  
Completion time less than 1 minute  
Satisfaction score at least 8 out of 10

## Test Results

| Metric | Result |
|------|------|
| Average completion time | 37.12 seconds |
| Success rate | 90 percent |
| Satisfaction score | 8.7 / 10 |

## Analysis

The onboarding tutorial was generally well received by participants and most users were able to complete it quickly without assistance. Participants reported that the tutorial provided a clear introduction to the platform and helped them understand the purpose of FoodFlow before interacting with the rest of the interface.

Several users appreciated that the tutorial was short and did not interrupt their workflow. Participants mentioned that long tutorials on other platforms are often skipped entirely, whereas the concise format of the FoodFlow tutorial made them more willing to read through all the steps.

During the testing sessions, however, participants also identified several usability improvements. A common comment was that the tutorial cards appeared slightly small and could benefit from larger text and improved spacing to make them easier to read. Some participants also mentioned that the order of the tutorial steps felt slightly confusing, as certain sections of the platform were introduced before explaining the general structure of the interface.

Another recurring observation concerned the Settings section. Participants suggested introducing this section earlier in the tutorial so that new users understand where to configure their account before starting the donation workflow. In addition, some participants noticed the Achievements feature later while exploring the platform but did not remember seeing it explained during onboarding. This created uncertainty about its purpose.

One participant also unintentionally clicked the "Skip Tutorial" button early in the process. This indicated that the skip interaction could be triggered too easily and might cause users to miss important onboarding information.

All of these issues were addressed in Release 3. The tutorial cards were redesigned with improved layout, larger text, and better spacing to increase readability. The order of tutorial steps was reorganized to better match the natural workflow of the platform. A new step explaining the Achievements feature was added, and the Settings section was introduced earlier in the tutorial sequence. In addition, the interaction for skipping the tutorial was adjusted to reduce the risk of accidental skipping.

These improvements ensure that new users receive clearer guidance when first accessing the platform.

# Task 2 Create Donation Using AI

## Test Scenario

Participants created a donation using the AI assisted donation creation feature. The system generates a donation description automatically based on an uploaded image of the food item.

The goal of this task was to evaluate whether the AI feature simplifies the donation creation process and reduces the effort required from donors.

## Test Cases

Open the donation creation interface

Upload an image of a food item

Generate donation information using the AI assistant

Review and edit the generated content

Submit the donation successfully

## Success Criteria

Completion rate at least 90 percent  
Completion time less than 2 minutes  
Satisfaction score at least 8 out of 10

## Test Results

| Metric | Result |
|------|------|
| Average completion time | 1 minute 20 seconds |
| Success rate | 100 percent |
| Satisfaction score | 7.9 / 10 |
| Average manual corrections | 4.2 edits per donation |

## Analysis

The AI assisted donation creation feature received the most positive feedback from participants. All users were able to successfully generate and submit a donation using the AI workflow, and most participants quickly understood how the feature works.

Participants strongly appreciated the ability to generate donation descriptions automatically from an image. Several participants explained that writing descriptions manually would be inconvenient in real food service environments where staff often have limited time. The AI feature was therefore perceived as a practical tool that could significantly reduce effort when creating donation listings.

Users also reacted positively to the speed at which the system generated the donation information. The automatically generated descriptions were generally clear and required minimal modification.

However, the testing sessions revealed several areas where improvements were needed. Structured fields generated by the AI sometimes required manual corrections. For example, the predicted quantity of food often needed to be adjusted because packaging sizes and portion estimates vary widely in real kitchen environments. Units of measurement also required modification in some cases so that they better reflected how the food was stored or packaged.

Participants also noticed that food category and temperature classifications were occasionally inaccurate or too generic. Some users explained that the classification system could better match how food items are typically categorized in professional kitchens or grocery environments.

Another issue raised during testing concerned error handling. When an error occurred during the generation process, the form sometimes cleared previously entered information. Participants found this frustrating because it forced them to re enter data that had already been completed.

All of these issues were addressed during Release 3. The AI feature label was renamed from "Create with AI" to "Donate with AI" in order to better reflect the intended action. Improvements were made to the AI prompt structure to generate clearer titles and more accurate predictions for categories, quantities, and temperature classifications. Validation rules were added to improve structured outputs, and the system was updated to preserve form data when errors occur so that users do not lose previously entered information.

Error messages were also improved to make failures easier to understand. These improvements significantly increase the reliability of the AI assisted donation workflow while maintaining the efficiency benefits identified during testing.

# Task 3 Export Impact Dashboard CSV Report

## Test Scenario

Participants located and used the CSV export functionality from the impact dashboard in order to download reporting data from the platform.

The goal of this task was to evaluate whether donors can easily access reporting tools and understand the exported file.

## Test Cases

Locate the export functionality

Export the reporting file

Open the exported file

Review and understand the report structure

## Success Criteria

Completion time less than 30 seconds  
Satisfaction score at least 8 out of 10  
Users should be able to understand the exported report structure easily

## Test Results

| Metric | Result |
|------|------|
| Average completion time | 23.22 seconds |
| Success rate | 100 percent |
| Satisfaction score | 7.1 / 10 |

## Analysis

Participants were able to successfully locate and use the export functionality, and all users generated the report within a short amount of time. The average completion time of approximately 23 seconds indicates that the export mechanism itself is efficient and easy to access.

However, once participants opened the exported file, several usability concerns became apparent. Many users reported that the structure of the CSV file was not immediately clear and required some effort to interpret. While the data was present, the formatting made the report difficult to read at first glance.

Participants frequently mentioned that numerical values appeared misaligned, which made the report harder to scan visually in spreadsheet software. Some columns also appeared inconsistent in formatting, which reduced readability.

Another common observation was that the report lacked contextual information explaining the meaning of the data. Several participants suggested including metadata such as the report generation date, a clear title, and the platform name so that the exported document could be understood immediately without additional explanation.

Participants also commented that the exported file looked unfinished because it did not include any branding or visual identifiers related to the FoodFlow platform. Adding a structured header and clearer column labels was suggested to make the report appear more professional and easier to understand.

During the testing sessions, two participants initially searched for the export functionality in the Settings section instead of the dashboard, suggesting that the discoverability of the feature could be improved.

All of these issues were addressed during Release 3. The export system was improved to generate better structured reports with clearer column headers, aligned numerical values, and consistent formatting. Metadata fields such as the report generation date and platform name were added to provide additional context.

In addition to improving the CSV export, a **PDF export option was introduced**. This allows users to generate a formatted report that is easier to read and share without requiring spreadsheet software. The PDF format also makes it easier for organizations to attach the report to internal documentation or share it with partners and stakeholders.

Branding elements and clearer report headers were also added to improve the professional appearance of exported documents. These improvements significantly increase the usability and clarity of the reporting feature while maintaining the efficiency of the export process.

# Receiver - UAT

## Methodology

User Acceptance Testing was conducted with 10 participants working in or with food-receiving organizations, including food bank volunteers, shelter staff, community kitchen workers, and non-profit coordinators. These individuals are often responsible for sourcing and collecting surplus food and would therefore likely interact with the platform in real-world scenarios. 
 
Testing was conducted through guided sessions, during which participants were asked to complete predefined tasks on the FoodFlow platform. These tasks included claiming a donation using the map and filter features, reporting a donor through the trust and safety workflow, and submitting feedback through the platform's engagement system. 
 
During each session, participants interacted with the platform while the researcher observed their actions and recorded usability metrics manually. Task completion time was measured using a timer, and task success or errors were noted during the interaction. In addition, participants were encouraged to share their feedback while using the platform, and short follow-up questions were asked after each task to capture their perception of the interface and feature usefulness. 
 
Each session lasted between 5 and 15 minutes, depending on the participant's familiarity with digital tools and the time taken to complete the tasks. The average session duration was approximately 10.4 minutes. This approach allowed both quantitative metrics (such as completion time and task success rate) and qualitative insights (participant feedback and observed usability issues) to be collected in a realistic usage context. 
 
Although the number of participants was limited, usability research indicates that small sample sizes are sufficient to identify most usability issues during early-stage product evaluation. The objective of this testing phase was therefore to identify major usability barriers and gather practical feedback from real users rather than achieve statistical generalization. 
 
To ensure consistency across participants, all sessions followed the same testing procedure and task order, and participants were provided with identical instructions before beginning the evaluation. 
 


## Metrics Collected

The following metrics were recorded during the testing sessions.

**Task success rate:** Percentage of users who completed the task successfully

**Completion time:** Time required for participants to complete each task

**Number of Filter Uses**: Average number of filters applied during the claim task (Task 1 only)

**Misclicks / Navigation Errors:** Number of incorrect interactions before completing the task 

**Suggestions:** Related to the tasks and not related to the tasks as well

# Receiver Tasks Evaluated

Participants were asked to complete three tasks designed to represent realistic receiver interactions with the platform.

| Scenario | Description |
|--------|--------|
| Claim a Donation | Find and claim a donation using the map view and filters  |
| Report a Donor  | Submit a report against a donor through the trust and safety workflow |
| Leave Feedback | Submit feedback about a received donation |

# Task 1 Claim a Donation

## Test Scenario

Evaluate whether receivers can effectively locate and claim an available donation using the map view and filter functionality within the FoodFlow platform. 

The goal of this task is to observe how easy receivers can claim a donation and how efficiently they used the filters option. 

## Test Cases

1. Open the donation map view  
2. Apply one or more filters to narrow down available donations   
3. Select a donation listing from the map  
4. Successfully claim the selected donation 



## Success Criteria

Completion rate at least 90 percent
Completion time less than 2 minute
Satisfaction score at least 8 out of 10

## Test Results

| Metric | Result |
|------|------|
| Average completion time | 1 min 44 seconds |
| Success rate | 90 percent |
| Satisfaction score | 8.1 / 10 |

## Analysis
One participant was unable to complete the task independently due to difficulty identifying active donation pins on the map, requiring the researcher to redirect their attention.  
### Observations and Participant Feedback   
Most participants were able to locate and claim a donation within the target timeframe. The map view was generally appreciated, and participants found value in browsing donations geographically. However, several usability observations were identified during the sessions: 
 
The food category and distance filters were the most frequently used and described as helpful by the majority of participants. 
Two participants navigated to the search bar expecting to type food categories rather than using the filter panel. 

Questions asked after the task included: How easy was it to find a donation? (1–5);    
Were the filters useful?  
Was the map intuitive?  
What would you improve?  
 
### UAT Summary 
The donation claiming feature was completed successfully by most participants and met the target satisfaction score. The map-based interface was appreciated. 


# Task 2 Report a Donor

## Test Scenario

Evaluate the usability and clarity of the donor reporting workflow and determine whether receivers can confidently flag a problematic donation or donor interaction through the platform. 

The goal of this task is to observe how fast receivers find the report option and write  a meaningful report in the form. 

## Test Cases


Locate the report functionality from a donation listing   
Type the reason of reporting the donor    
Provide a description or additional context for the report   
Submit the report successfully 


## Success Criteria

Completion rate at least 85 percent  
Completion time less than 1 minutes  
Satisfaction score at least 8 out of 10

## Test Results

| Metric | Result |
|------|------|
| Average completion time | 48.7 seconds |
| Success rate | 100 percent |
| Satisfaction score | 7.9 / 10 |
| Average Error Rate | 0.9 errors per user |

## Analysis

All participants were able to locate and submit a report without assistance. However, several users expressed uncertainty about what would happen after submission. 

### Observations and Participant Feedback   
While all participants successfully completed the reporting task, the satisfaction score was below the target, reflecting concerns about clarity and confidence in the process. Key observations included: 
 
* Several participants had difficulty locating the report option, as it was embedded within the donation listing and not immediately visible on the screen. 
* Participants expressed uncertainty about what would happen after submitting a report, as no follow-up or confirmation message was sent. 
* Two participants accidentally tapped outside the report form, causing it to close and requiring them to restart the process. 
* Some users felt that a free-text description field alone was insufficient and suggested adding predefined input options. 
 
 
### UAT Summary   
The reporting feature achieved a 100% completion rate and was completed well within the target time. However, the satisfaction score of 7.6/10 indicates that users would benefit from improved clarity around category selection, post-submission confirmation, and overall process transparency.  
 


# Task 3 Leave Feedback   

## Test Scenario

Evaluate the usability of the feedback submission feature and determine whether receivers are able to share their experience easily and feel that their input is valued by the platform. 

The goal of this task was to evaluate whether receiver can easily access feedback report and leave a meaningful review. 

## Test Cases


Locate the feedback feature within the platform   
Complete the feedback form or rating input   
Submit feedback successfully   
Observe confirmation of feedback submission   



## Success Criteria

Completion time less than 1 minute     
Satisfaction score at least 8 out of 10  
Submission rate more than 90%  
Completion rate more than 80%  

## Test Results

| Metric | Result |
|------|------|
| Average completion time | 31.5 seconds |
| Submission rate | 100 percent |
| Satisfaction score | 7.8 / 10 |
| Completion rate | 80% |


## Analysis

All participants submitted feedback successfully. However, 2 participants skipped the optional text field and submitted using only the star rating, which reduced the overall completion rate. These participants indicated that the text input was optional, and they were unsure whether it was expected. 
 
### Observations and Participant Feedback 
The feedback feature was generally easy to use and participants completed it quickly. However, several observations indicated that clarity and engagement with the feature could be improved: 
 
Most participants found the feedback form straightforward and appreciated the short length of the interaction. 
Some users were unsure whether their feedback would be read or acted upon, which reduced their motivation to leave detailed comments. 
Two participants initially looked for the feedback option within the Settings section rather than within the donation listing itself. 
Participants suggested adding a brief prompt or example of text to the text field to encourage more complete responses. 
 
Questions asked after the task included:  
Was leaving feedback easy?  
Did you feel your opinion mattered?  
Would you give feedback again?   
 
### UAT Summary 
The feedback feature performed well in terms of speed and submission rate, but the satisfaction score of 7.8/10 and partial completion rate suggest that users need more encouragement and clarity. Adding a prompt to the text field and clarifying the scope of feedback would increase the quality of submissions and make users feel more valued by the platform. 
 



# Integration of Feedback and Iterative Improvements

In addition to the predefined tasks participants were encouraged to share general feedback about the platform interface and usability during the testing sessions.

All feedback collected during the testing sessions was implemented during Release 3. Suggestions related directly to the tested tasks were translated into development tasks and integrated into the platform during subsequent iterations. Each improvement was tracked through the project backlog to ensure that the issues identified during testing were addressed.

Some suggestions were not directly related to the specific tasks but instead concerned the layout and usability of the donor dashboard. These suggestions were incorporated into the donor dashboard redesign epic. During this redesign process iterative checks were performed to verify that the proposed changes effectively addressed the usability issues observed during testing.

Future work will focus on collecting feedback from users after they have used the platform over a longer period of time. Observing how users interact with the system in real situations over time will provide deeper insights into workflow efficiency and potential improvements that may not appear during short testing sessions.

The complete donor UAT report is available at the following link:
[Report](https://docs.google.com/document/d/1ZUv8_PCYUv29GhUl73NWGMItBNEpmatggLVWX565QQ8/edit?usp=sharing)

The complete receiver UAT report is available at the following link:
[Report](https://docs.google.com/document/d/12u1f2-ZSg7Oj3lDimVruljNrzzo46JoVZ-mrc2h2sdI/edit?tab=t.0)

---
# Administrator - UAT

## Methodology

Testing with the administrators assessed how the users who have managerial and moderational functions use the FoodFlow platform during their work.

The user testing was carried out remotely through **Maze** that is an unmoderated usability testing tool. The participants were invited to carry out the tasks designed in advance on the working FoodFlow platform. It helped to obtain more extensive data about the users’ behavior and interaction with the FoodFlow platform without the involvement of researchers who facilitated the process.

The participants received detailed instructions and had to perform tasks without any additional help from the side of the researchers. All information about duration and navigation within the platform was recorded automatically by the Maze system.

Despite some restrictions in obtaining more comprehensive data during the test sessions, the large number of responses provides a strong basis for further analysis.

---

## Metrics Collected

These parameters have been captured while conducting the tests.

- **Success rate:** The number of participants who succeeded at completing their tasks.
- **Time taken:** The time consumed to complete each task by the participants.
- **Navigation route:** The screens accessed before accomplishing the task.
---

## Administrator Tasks Evaluated

Participants were asked to complete two tasks designed to represent realistic administrator interactions with the platform.

| Scenario | Description |
|---|---|
| Review and Approve Pending Users | Locate the verification queue and verify a user's email as an administrator |
| Manage Donations | Navigate to the Donations tab and override the status of a donation |

---

## Task 1 – Review and Approve Pending Users

### Test Scenario

Participants logged in as administrators and navigated to the verification queue to review and verify a pending user's email address.

The goal of this task was to evaluate whether administrators can efficiently locate the user management tools and complete a verification action without unnecessary friction.

### Test Cases

1. Log in using administrator credentials
2. Navigate to the verification queue tab
3. Filter by "Email not verified"
4. Locate the actions button for the target user
5. Successfully trigger the email verification action

### Success Criteria

- Completion rate at least 85 percent
- Completion time less than 90 seconds

### Test Results

| Metric | Result |
|---|---|
| Number of responses | 10 |
| Average completion time | 64.6 seconds |
| Common paths | 1 shared path (all 10 participants) |

### Analysis

As can be seen from the results, all 10 test subjects took the same navigation pathway, thus proving that the pathway to the verification queue is obvious and clear. While an average time of 64.6 seconds falls within the acceptable limit, there appears to be some variation in times required by certain individuals to complete the task. The quickest individuals needed only about 20-30 seconds, whereas a slower participant needed almost four minutes.

The navigation map shows a simple two-page process, indicating that the task is rather shallow and well-defined. The similarity of the common route for all users is a good sign regarding navigability at the page level.

Nevertheless, tests proved that the action button placed inside the verification queue was not at all identifiable as an interactive element right from the start. Instead, the button has been represented with a mail icon without using any action control, which made some participants fail to recognize it right away as the button needed to trigger the verification process. Such poor visual cue, which makes it difficult for users to understand what the icon represents, can be easily identified as the reason for slower completion time for some users.

These problems were discovered and corrected in Release 3. The action control verification was modified to enhance its readability and clarify its function to system administrators, thus making it less likely that confusion will arise while handling user accounts awaiting approval.

---

## Task 2 – Manage Donations

### Test Scenario

Participants logged in as administrators, navigated to the Donations tab, accessed the actions menu for a specific donation, and changed its status using the Override Status page.

The goal of this task was to evaluate whether administrators can efficiently locate and use donation management controls, including status overrides, without ambiguity.

### Test Cases

1. Log in using administrator credentials
2. Navigate to the Donations tab
3. Locate and press the actions button for a donation
4. Navigate to the Override Status page
5. Successfully change the status of the donation

### Success Criteria

- Completion rate at least 85 percent
- Completion time less than 90 seconds

### Test Results

| Metric | Result |
|---|---|
| Number of responses | 9 |
| Average completion time | 40.1 seconds |
| Common paths | 1 shared path (all 9 participants) |

### Analysis

Regarding the Manage Donations task, the average time required to complete it was 40.1 seconds, with all nine participants taking the same route. Such results reveal the high level of ease of finding the Donations tab as well as understanding the general flow of the task.

Nevertheless, two specific pain points were discovered through the test process, which helped in understanding why some participants took longer to complete their tasks.

One of those was the actions button available inside the Donations tab. Even though the button existed, its appearance made it difficult to identify whether it was an active button or just another label. With the help of the icon, which resembled the image of an eye, some participants could not identify its functionality.

The second source of friction was the page for Override Status. It entailed clicking past two modals before arriving at the point where they could override their status. It did not make immediate sense to them since those that were unfamiliar with what needed to be done spent extra time figuring out how to access the page. This is probably the reason for the outlier value of 116.84 seconds.

These problems were noticed in Release 3, when they were solved. The button for performing actions was redesigned, improving its visual affordance and making it more evident that it is an interactive object. In addition, the user’s navigation route to the Override Status page was optimized, eliminating extra clicks on the way there.

---

## Summary

Both administrative task completions were fully achieved by all participants in an appropriate timeframe. The fact that all the participants took the same path while completing two different tasks clearly indicates that the core navigation for the admin user flows is well-designed.

Nevertheless, outlier times of completing both tasks prove that there are specific interaction areas which may cause frustration among not-so-familiar users. These areas are the mail icon used in the Verification Queue task and a multistep modals process required before going to the Override Status page. Making these interactions more prominent visually and easier to navigate to will eliminate the variability of task completion times.

## Stakeholder Feedback

For Release 3, FoodFlow’s primary stakeholder, **Yovann Pigenet**, was invited to review the platform and provide feedback on the newly implemented features and improvements. His evaluation focused on whether the system’s functionality aligns with real operational needs.

During this review, several major additions were explored, including the redesigned dashboards for donors, receivers, and administrators, the implementation of payment infrastructure supporting the platform’s donation feature, and the AI-assisted donation post creation system. Other improvements reviewed included the expansion of the photo management and verification workflow, the nearby donations map with automatic distance filtering, and the calendar integration designed to simplify pickup coordination between donors and receivers.

Yovann Pigenet confirmed that these improvements strengthen the platform’s usability, reliability, and readiness for broader adoption. He also suggested that the donation feature should clearly explain how contributions support the platform’s operation. He validated the direction of the Release 3 development and confirmed that the platform continues to progress toward a practical and scalable solution for coordinating surplus food redistribution.

Stakeholder observations and recommendations are documented in the [Stakeholder Feedback Report](https://docs.google.com/document/d/1FY1C8Dfnohwtx1aVXEcqJameMZyEO8Lud-w1LUyug3g/edit?usp=sharing)

---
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
