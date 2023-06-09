## Table of Contents
1. [Introduction](introduction)
2. [As-Is-Process](#as-is-process)
3. [Digitalization Steps](#digitalization-steps)
4. [To-Be-Process](#to-be-process)
5. [Integration](#integration)
6. [Conclusion](#conclusion)
7. [Limitations](#limitation)
8. [Instructions](#instructions)


## Introduction
Avocado is a small chain of stores located in three cities: London, Manchester, Brisbone. They are looking for as low-cost as possible solution in the area of HR process automation.

## As-Is-Process
Businesses must prioritize quality, high standards, and innovation across all facets of their operations if they want to succeed. The hiring of outstanding individuals is a key component that contributes to these attributes. Within the organization, the hiring process plays a strategic function that necessitates a thorough review of the candidate's profile while assuring alignment with the overall strategy, vision, and long-term objectives of the business. The importance of developing a strong hiring procedure that successfully spots and recruits top people that can contribute to the company's success and personify its fundamental values is highlighted in this abstract.

Numerous manual stages are currently involved in the Smart Avocs HR recruitment process, which presents a number of difficulties and constraints. First off, relying on manual processes creates a labor- and time-intensive process. It takes a lot of time and effort for HR employees to manually execute operations like posting jobs, screening resumes, and candidate evaluation.

Additionally, the manual nature of the process increases the possibility of mistakes and discrepancies. When numerous people are involved in different stages of recruiting, there is a higher chance of misunderstandings, data entry errors, and the opportunity to miss qualified candidates. These mistakes might result in missed opportunities and make it more difficult to find the people who are most fit for the organization.

![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/78dcf4e7-0cb6-400b-ae1e-aab9700c21b3)

![MicrosoftTeams-image (7)](https://github.com/DigiBP/Team-Avocados/assets/51289552/4b7191a6-525a-4a6d-a602-a2e7d2c9822d)

Breakdown Pain Points
* Many dependancies with different Key Stakeholders
* User task are error prone
* Overall complexity of the model rises
* High communication overhead
* Steeper learning curve for users and stakeholders involved in the process

## Digitalization Steps

### Start Hiring Process

### Make Scenario 1: Change Vacancy form Approval and notify Hiring manager
![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/f7653286-d5bb-49f2-9c1d-251bf72dad0f)

The process of initiating the hiring procedure for a new vacancy at Avocado begins by completing the application request form titled "Avocado." You can find the necessary form at the following link: [https://avocadoteamolten.blogspot.com/p/start-hiring-process.html](https://avocadoteamolten.blogspot.com/p/start-hiring-process.html). Once you have filled out the form, a Google Sheet will be generated, accessible through this link: [https://docs.google.com/spreadsheets/d/1RJrXUqu752IEdzXHDzapjx9D_Qx91xUdA0y0yErxop4/edit#gid=745014368](https://docs.google.com/spreadsheets/d/1RJrXUqu752IEdzXHDzapjx9D_Qx91xUdA0y0yErxop4/edit#gid=745014368). The first HTTP request (40) sends a message to the Heroku deployment of Camunda to start the process. Then the next HTTP request (41) fetches the data for the service task 'updateApprovalForm' via POST request to the URL 'https://digibp.herokuapp.com/engine-rest/external-task/fetchAndLock'. After the form was filled out the next HTTP request (45) sends a /complete POST request to signal the finish of the service task.

![MicrosoftTeams-image (2)](https://github.com/DigiBP/Team-Avocados/assets/51289552/3a106f42-39f9-47c1-b867-8b92ee00a028)

![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/b0e1088f-238a-4cb1-a743-b37bfb669896)

An email notification will be sent to the HR manager, informing them about the new request. The HR manager will then proceed to open the Google Sheet and employ the "CHAT GPT for docs" add-on within the sheet to compose the job text. Once the HR manager has written and edited the job description, they will copy the job line to a second sheet within the document. The HTTP requests (43), (44), (46) and (47) are starting and finishing service tasks 'notifyHR' and 'HRApproval'.

![MicrosoftTeams-image (4)](https://github.com/DigiBP/Team-Avocados/assets/51289552/5e9e1452-a44c-4085-b2a0-a11d0cad6814)

### Make Scenario 2: When vacancy text is approved make a draft for the corporate site
![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/c5ff7204-96ee-45e5-963d-10d9fbf1e499)
Subsequently, this action will trigger a function implemented in make.com, resulting in the creation of the "Vacancy form Approval and notify Hiring manager" process. This process will update a Google Form, which you can access through the following link: [https://docs.google.com/forms/d/18h6fdFhm93o8I8gcDr6QmqePoSiiGHFbiZgV7zKqq6M/edit](https://docs.google.com/forms/d/18h6fdFhm93o8I8gcDr6QmqePoSiiGHFbiZgV7zKqq6M/edit). By accessing this form, the Hiring Manager will have the opportunity to review, modify, and finally submit the Vacancy text.

Once the Hiring Manager has completed the form submission, they will receive an email notification confirming that the Vacancy text is ready. Simultaneously, a new row will be added to the Google Sheet located at [https://docs.google.com/spreadsheets/d/17i9H-005-jFDv5h35n2n8ZX8DWUVjX7WxcDoGL89XOQ/edit#gid=1903239970](https://docs.google.com/spreadsheets/d/17i9H-005-jFDv5h35n2n8ZX8DWUVjX7WxcDoGL89XOQ/edit#gid=1903239970).

In addition, a row in the Google Sheet resulting from the previous step will trigger the publication of the draft for the vacancy text on the corporate site. You can access the corporate site at the following link: [https://avocadoteamolten.blogspot.com/](https://avocadoteamolten.blogspot.com/).

In this scenario, a draft of the job offer is created and a confirmation email is sent to the HR manager. The two HTTP requests (7) and (8) start and complete the service task 'createDraft' respectively.
![MicrosoftTeams-image (3)](https://github.com/DigiBP/Team-Avocados/assets/51289552/1d28f8ae-b9e1-4459-972a-8288ade54efa)

### Make Scenario 3: Copy vacancy text from the corporate site to LinkedIn
![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/33b43764-4b96-4f70-badb-97f2d726c548)

Finally, the HR manager will publish the draft, leading to an automatic post on their LinkedIn profile. This post will contain a link to the chatbot, facilitating further engagement and communication. The HTTP requests (5) and (6) start and complete the service task 'publishToLinkedIn'.


## First stage of Hiring Process

### Make Scenario 4: From first contact with applicant to ask to complete a task

![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/01a46405-f2a3-4d69-aaa0-2a6f48fa3aca)

The scenario is triggered by the completion of the first chatbot interaction by the candidate via webhook. The HTTP request (56) sends a message to Camunda to start the process and (57) starts the service task 'chatStore' whereas (58) finishes it which stores the data in a Google sheet seen below.

![MicrosoftTeams-image (6)](https://github.com/DigiBP/Team-Avocados/assets/51289552/10767ebc-61c5-4659-a4c7-9d4a7f05fcea)


![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/8d89adb9-0129-400e-96b7-c6e4f6d9f35f)

The second part of the scenario is a routing depending on the answers the candidate gave during his interaction with the bot. Either it goes to start the rejection scenario which is also calling in Camunda the BPMN process 'HR_Process_rejection' or...

### Make Scenario 5: Makes a google sheet with candidates and completed tasks
![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/ca436b53-fc60-4088-9ad4-95d36aa9e86c)

...it finds the candidate suitable based on the predefined criteria and triggers a scenario where the data is saved to another Google sheet for suitable criteria and sends the information to the HR.
The applicant starts the Telegram bot, triggering the make.com scenario "From first contact with applicant to ask to complete a task." Inside this scenario, all applicant data is collected in our database at https://docs.google.com/spreadsheets/d/1ISpSu1nxhqAUCZm6f1OLuMFPmz-Kyb_rC2A1GSb4mEs/edit#gid=0.

If the applicant within this scenario does not formally meet the requirements of the job, it triggers a "Rejection scenario" in make.com. They are asked if they want to leave their data in our database. If they choose to do so, their data remains, and they are sent a "We keep your data" message. If they do not want to leave their data, it is deleted, and they are sent a "We have deleted your data" message.

If the applicant qualifies, the bot asks them to perform a creative task.

When the applicant performs the task, their data goes to the Google Sheet "Applicants with tasks" at https://docs.google.com/spreadsheets/d/17mvXzZ4ED96ni4ETstLweqnlSgD2uyOPsPqVD0brCKw/edit#gid=0 as part of the make.com scenario "Makes a Google Sheet with candidates and completed tasks."
A new row in the previous Google Sheet notifies the HR manager about new applications.
After the deadline, the HR manager sends a link to the "Applicants with tasks" database to the Hiring manager.

### Make Scenario 6: Rejection scenario
![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/bf32c2b9-c85d-41e6-8194-140672a1f42c)
The rejection scenario starts as soon, as the candidate writes 'next' to the chatbot to see his results. Then the HTTP request (22) fetches the data of 'checkDeletion' and depending on the candidate's answer if the data should be deleted or not, it is routed.

![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/223f74cb-e885-43de-95cb-8eb0d1e56c0d)
Case: The candidate wants us to keep the data
The HTTP request completes ' check deletion' and sends the value 'false' to Camunda, so the BPMN also knows which way to go at the XOR gateway. Then the chatbot informs the candidate and the service task 'keepData' is completed.

![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/93b6de18-b5cf-4f2a-9dc6-6844336d9eb2)
Case: The candidate wants us to delete the data
The HTTP request completes ' check deletion' and sends the value 'true' to Camunda. Then there is a lookup for the candidate's data and afterwards it is being deleted with the service task 'deleteData' being completed. 

![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/e5fd9696-bd91-44cb-a6b6-0fb00e97ef95)
HTTP requests (26) and (27) complete 'sendConfirmation', where the confirmation is sent via chatbot.


## Second stage interview

### Make Scenario 7: Start Second Interview: 
![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/f2ae08d7-b270-410f-9957-8c3a2259e227)
As soon as the HR Manager confirmed a candidate as 'chosen' the scenario is triggered and the chatbot sends a message to the candidate to start the second stage of the interview.

### Make Scenario 8: Integration Webhooks, Google Calendar
![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/e0b361e5-801d-46e1-a87e-3bae75a6529e)
When the candidate starts the second stage the webhook starts the scenario. A message is sent via HTTP request (37) to Camunda to start the process there as well. HTTP request (38) starts 'checkTimeslots'. The Modules 'Google Calendar' - 'Get a Calendar' fetches all the information of the HR recruitment calendar whereas the 'Get Free/Busy Information' fetches the occupied slots in the calendar. Afterwards the 'Tools' modules do formatting functionalities as well as setting the variable of the input from the candidate where he suggested a date and wrote his mail address.

![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/cb2d2425-1e94-43a6-a0da-91b68a067771)
Then it is iterated on the array coming back from the the 'Get Free/Busy Information' function. There it is checked whether the date is suggested by the candidate is available or not in the calendar.


![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/d87abfe0-2a1b-417f-8fb4-3927d46a251a)
Depending on the outcome of the check it sends either a message to start the process again if the date was not available or it sends an invitation to the meeting to the candidate and confirms it via chatbot. This concludes the second stage of the interview.

## To-Be-Process

### HR Recruiting process
![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/3efc268e-6dbd-481e-8699-0db492f5d3a4)

The HR process initiates with an start event triggered by the chat conversation data received with the job applicant from Telegram bot. This event marks the beginning of the HR process, signaling the candidate's interest in potential opportunities.

The subsequent service task, "Store data," is associated with the "Google Sheets" database. This task ensures the candidate's information is securely stored and easily accessible for future evaluation and reference.

After the data is stored, the process proceeds to the service task "Evaluate candidate," where the candidate's qualifications, experience, and suitability for the desired role is assessed by the HR department.

At this stage, the process reaches an XOR gateway that presents two possible paths for answering the question if the candidate is "Rejected?". These paths represent the diverging outcomes based on the evaluation results.

If the candidate is not rejected, the process advances to the user task "add candidate to database". Here, the HR team adds the candidate to the Google Sheets database and ends the process in the second stage of the HR Process.

On the other hand, if the evaluation results are negative, the candidate is rejected. The following service task "Rejection Process" is executed which leads to the end event "Candidate rejected".


### Rejection process
![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/cb27cd90-a23c-45e3-b784-31da5decf320)

In this process within the HR department, the workflow begins with the service task "Check for Deletion." This task involves verifying whether any data is eligible for deletion in the system.

Following this, the process encounters an XOR Gateway named "Keep Candidates Data?" - a crucial decision point. The gateway presents two paths: "Yes" and "No," each representing a different course of action.

If the decision is to keep the candidates' data, the process proceeds along the "Yes" path. The subsequent service task, "Keep Data," ensures that the candidate data is retained in the system, thus maintaining their records for future reference.

Following the retention of data, the process reaches an end event, indicating the successful completion of the process.

On the other hand, if the decision is to not keep the candidates' data, the process follows the "No" path. This leads to the service task "Delete Data," which initiates the removal of candidate data from the HR Recruitment Data database artifact.

After the successful deletion, the process continues with the service task "Send Confirmation." This task involves sending a confirmation message or notification to the rejected job applicant, ensuring they are informed of the data deletion.

Finally, the process concludes with an end event.

### Evaluate candidate
![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/fa784ba2-a4a4-4070-92db-cd98da88b49a)

The "Evaluate candidate" process commences with the messaging start event triggered by the receipt of the candidate evaluation. It initiates the evaluation phase, enabling the HR team to assess the candidate's suitability for the open position.

At a critical juncture in the process, an Exclusive Gateway is encountered. This gateway, named "Evaluation Outcome," determines the course of action based on the outcome of the evaluation. It determines whether the candidate is accepted or rejected for further consideration.

In the event that the candidate meets the necessary criteria, the process proceeds along the "Accepted" path. The system then engages in a service task known as "Check Available Time Slots" to ascertain suitable interview or discussion times.

Following this, the next service task named "Send Calendar Invites" is executed, wherein the system dispatches calendar invites to the accepted candidate for the scheduled interview or discussion slots.

Finally, the process culminates with an end event denoted as "Invitation Sent," signifying the successful transmission of calendar invites. This conclusion signifies the completion of the process for this candidate.

In cases where the candidate does not meet the required standards during the "Evaluation Outcome" gateway, the process follows the "Rejected" path. Consequently, the process reaches its conclusion with an end event, indicating the rejection of the candidate's application. 

This comprehensive process facilitates a streamlined evaluation and scheduling mechanism for the HR department, ensuring efficient handling of applications and effective arrangement of interviews or discussions with accepted candidates.

### Vacancy posting
![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/924e8961-aacc-455b-ab40-489d03111f30)

The process begins when a "Vacancy form was submitted", triggering the start event. This form serves as the initial step in the recruitment process, providing essential details for the job opening.

Following the start event, the first user task involves entering the provided information into Google Sheets. This task ensures that all relevant data is accurately recorded and organized for further processing.

Once the row is successfully entered, the process moves on to the service task of updating the approval form for the job description. This step ensures that the job description aligns with the provided information and meets the necessary standards.

Subsequently, the service task "Notify HR Manager" is executed. The HR manager is informed to check the updated approval form for the job description. Next Service task executed is the "HR Approval", where the execution is given by the HR Manager.  

Finally, the job description is published to LinkedIn through the service task "Publish to LinkedIn." This step maximizes the reach and visibility of the job opening, attracting potential candidates to apply.

The process concludes with the end event, signifying the successful completion of the process. This section of the HR process highlights the efficient handling of vacancy submissions, ensuring accurate data entry, alignment of job descriptions, and effective publication of job openings on LinkedIn.

## Integration
The fundamentals of the integration of the automation into Camunda were HTTP POST request sent with a JSON body.
Three different types of requests were used:
-/fetchandlock
To get the information of the service task
-/complete
To complete a service task
-/message
To trigger a flow starting with a 'Message Catch'

## Conclusion

The Avocado HR recruitment process underwent a comprehensive analysis and digitalization effort by Team-Avocados. The current "As-Is" process highlighted several pain points, including dependencies on various stakeholders, complexity, communication challenges, and a steep learning curve. To address these issues, a series of digitalization steps were proposed, encompassing the initiation of the hiring process, modification of vacancy form approvals, drafting for the corporate site, transferring vacancy text to LinkedIn, managing initial contact with applicants, organizing applicant data, conducting second interviews, and integrating webhooks and Google Calendar functionalities.

These digitalization steps aimed to streamline and automate the HR recruitment process, minimizing manual efforts, errors, and improving the overall candidate experience. The proposed "To-Be" process models demonstrated a more efficient approach, incorporating evaluation, scheduling, rejection, and data management tasks. It provided a clear roadmap for leveraging technology to optimize the hiring procedure.

## Limitations

Because of the development of the schedule meeting process, all operations in Make.com were depleated quickly, making it necessary to buy the option to add operations.
To limit the scope and increase simplicity we focused on the essential process flow, without extensive error handling and alternative paths.
Also, with the free version of make.com, you can only schedule a maximum of two scenarios as well as not use any custom functions.

## Instructions

Instruction for the Usage of the HR Recruitment Automation Solution

To use the HR recruitment automation solution, you need to have the Telegram app installed on your phone and use either the web or desktop version of Telegram chat. Follow the steps below:

Step 1: Install Telegram

You'll need to download and install the Telegram app on your smartphone. You can find it in the App Store for iOS or Google Play Store for Android. Once installed, set up your account following the on-screen instructions.

Step 2: Access Telegram on Desktop

For a better experience, you can use the desktop version of Telegram. You can either download the desktop app from the Telegram website or use the web version at web.telegram.org. Log in with your account details.

Step 3: Access the Bot

Use the provided bot link to start a chat with our bot. Simply paste the link into your web browser or into the search bar in the Telegram app. Once you've navigated to the bot, click "Start" to initiate a conversation.

Step 4: Interact with the Bot

The bot will guide you through a series of questions related to the HR recruitment process. Depending on your answers, you will proceed through different stages of the recruitment process. The bot communicates with the backend workflow engine (Camunda), deployed on Heroku, through HTTP requests with JSON bodies, creating a dynamic and interactive experience.

Step 5: Follow the Recruitment Process

If you are successful in the initial stages, you will be guided through subsequent steps of the recruitment process. In case of rejection, you'll be informed accordingly by the bot.

Step 6: Manage your Process

Through your interaction with the bot, your responses and progress are logged in the BPMN models in Camunda, tracking the recruitment process in real-time.

Step 7: Complete the Recruitment Process

Once you've passed all the stages, the bot will confirm your successful completion of the recruitment process. You may then be contacted by the HR department for further instructions.

Please note that the process of interaction with the bot may vary depending on the specific workflow and rules set up in the BPMN models and the automation rules established on make.com. The instructions provided here should serve as a general guide.

For any issues or queries, feel free to contact our support team.


**Instruction for the Usage of make.com Scenarios in the HR Recruitment Automation Solution**

Make.com scenarios correspond with the various stages of the HR recruitment process, each mirroring a specific BPMN model deployed in Camunda. They have been divided into specific folders for clarity and ease of management. Here's how to navigate them:

**Step 1: Understand the Folder Structure**

The folder structure in make.com is crucial for understanding which part of the recruitment process you're currently dealing with. Folders are categorized as follows:

1. **Communication**: This folder contains HTTP requests which are not directly tied to the recruitment process. These are essential for the backend operations and system communications but may not be of immediate concern to an end-user.

2. **First Stage of Hiring Process**: This folder corresponds to the BPMN models 'HR Process' and 'HR Process_rejected'. It represents the initial stage of the recruitment process where preliminary assessments take place. The automations here guide a candidate through initial screening questions and determine whether they're fit to proceed further or will be rejected.

3. **Second Stage Interview**: This folder corresponds to the BPMN model 'HR Process Evaluate and Invite'. This stage of the process is focused on the evaluation of successful candidates from the first stage and extending an invitation for a formal interview.

4. **Start Hiring Process**: This folder corresponds to the BPMN model 'HR Process_Vacancy'. It represents the publishing stage of the recruitment process. **Step 2: Navigate through the Scenarios**

Depending on your role in the recruitment process (candidate, HR personnel, manager, etc.), you'll interact with different scenarios within these folders. For candidates, their interaction is primarily through the Telegram bot which interacts with the make.com scenarios in the background.

For HR personnel and other users managing or observing the process, it's crucial to understand which make.com scenario corresponds to the current stage of each candidate's recruitment process. This will allow you to accurately track the status of each candidate, and manage or intervene in the process if necessary.

Please remember that each scenario is automated with low-code solutions provided by make.com, which communicate with the corresponding BPMN models in Camunda using HTTP requests with JSON bodies.

**Step 3: Complete the Process**

As the recruitment process progresses, each candidate will move from one scenario to the next, until they reach the 'Start Hiring Process' scenario, or are filtered out of the process. As a manager, you can view this progression in real-time on make.com, and make adjustments as necessary.

Remember, for any issues or queries, our support team is ready to assist. Always ensure you have the most up-to-date information regarding the make.com scenarios and corresponding BPMN models to make the most effective use of the system. Please also regard the txt. file containing all the credentials to the used platforms, accessable on the main menu of Github for Team Avocado.
