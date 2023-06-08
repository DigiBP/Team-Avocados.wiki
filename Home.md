# Team-Avocados

**Team**
 * Erzhena Batorova
 * Florian Jäger 
 * Egzon Cenaj
 * Oliver Markovic

## Table of Contents
1. [Introduction](introduction)
2. [As-Is-Process](#as-is-process)
3. [Digitalization Steps](#digitalization-steps)
4. [To-Be-Process](#to-be-process)
5. [Integration](integration)
6. [Conclusion](conclusion)


## Introduction
Avocado is a small chain of stores located in three cities: London, Manchester, Brisbone. They are looking for as low-cost as possible solution in the area of HR process automation.

## As-Is-Process
Businesses must prioritize quality, high standards, and innovation across all facets of their operations if they want to succeed. The hiring of outstanding individuals is a key component that contributes to these attributes. Within the organization, the hiring process plays a strategic function that necessitates a thorough review of the candidate's profile while assuring alignment with the overall strategy, vision, and long-term objectives of the business. The importance of developing a strong hiring procedure that successfully spots and recruits top people that can contribute to the company's success and personify its fundamental values is highlighted in this abstract.

Numerous manual stages are currently involved in the Smart Avocs HR recruitment process, which presents a number of difficulties and constraints. First off, relying on manual processes creates a labor- and time-intensive process. It takes a lot of time and effort for HR employees to manually execute operations like posting jobs, screening resumes, and candidate evaluation.

Additionally, the manual nature of the process increases the possibility of mistakes and discrepancies. When numerous people are involved in different stages of recruiting, there is a higher chance of misunderstandings, data entry errors, and the opportunity to miss qualified candidates. These mistakes might result in missed opportunities and make it more difficult to find the people who are most fit for the organization.

![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/78dcf4e7-0cb6-400b-ae1e-aab9700c21b3)

## Digitalization Steps

Start Hiring Process

The process starts by filling out the "Avocado" application request form for a new vacancy. You can find the form at https://avocadoteamolten.blogspot.com/p/start-hiring-process.html. After filling out this form:

a) It creates a Google Sheet at https://docs.google.com/spreadsheets/d/1RJrXUqu752IEdzXHDzapjx9D_Qx91xUdA0y0yErxop4/edit#gid=745014368.

b) It sends a notification to the HR manager's email that there is a new request.

The HR manager opens a Google Sheet and uses the add-on "CHAT GPT for docs" inside the sheet to write the job text. After the CHAT GPT text is written and edited, the HR manager copies the job line to a second sheet within the document.

This action triggers the script in make.com to create "Vacancy form Approval and notify Hiring manager." A new row in the Google Sheet updates the Google Form at https://docs.google.com/forms/d/18h6fdFhm93o8I8gcDr6QmqePoSiiGHFbiZgV7zKqq6M/edit, where the Hiring Manager can read the Vacancy text, edit it, and submit.

After the Hiring Manager submits the Form:

a) It sends an email to the HR manager that the Vacancy text is ready.

b) It creates a new row in the Google Sheet at https://docs.google.com/spreadsheets/d/17i9H-005-jFDv5h35n2n8ZX8DWUVjX7WxcDoGL89XOQ/edit#gid=1903239970.

The HR manager manually creates/changes the script for the Telegram bot.

A new row in the Google Sheet from the previous action publishes the draft for the vacancy text on the corporate site at https://avocadoteamolten.blogspot.com/.

The HR manager publishes the draft, triggering a post on their LinkedIn profile with a link to the chat-bot.

## First Stage

The applicant starts the Telegram bot, triggering the make.com scenario "From first contact with applicant to ask to complete a task." Inside this scenario, all applicant data is collected in our database at https://docs.google.com/spreadsheets/d/1ISpSu1nxhqAUCZm6f1OLuMFPmz-Kyb_rC2A1GSb4mEs/edit#gid=0.

If the applicant within this scenario does not formally meet the requirements of the job, it triggers a "Rejection scenario" in make.com. They are asked if they want to leave their data in our database. If they choose to do so, their data remains, and they are sent a "Staying in touch" message. If they do not want to leave their data, it is deleted, and they are sent a "Your data has been deleted" message.

If the applicant qualifies, the bot asks them to perform a creative task.

When the applicant performs the task, their data goes to the Google Sheet "Applicants with tasks" at https://docs.google.com/spreadsheets/d/17mvXzZ4ED96ni4ETstLweqnlSgD2uyOPsPqVD0brCKw/edit#gid=0 as part of the make.com scenario "Makes a Google Sheet with candidates and completed tasks."

A new row in the previous Google Sheet notifies the HR manager about new applications.

After the deadline, the HR manager sends a link to the "Applicants with tasks" database to the Hiring manager.



## To-Be-Process

### HR Recruiting process
![HR process](https://github.com/DigiBP/Team-Avocados/assets/51289552/b356d163-00a8-443c-a5d1-38d718a3c33f)

The HR process initiates with an start event triggered by a candidate's action, specifically when a link on LinkedIn is clicked. This event marks the beginning of the HR process, signaling the candidate's interest in potential opportunities.

Upon initiation, the process progresses to a service task titled "Initiate chat with bot." This task involves engaging an automated chatbot to interact with the candidate, providing initial information and gathering necessary details.

The subsequent service task, "Store data," is associated with the "HR Recruitment Data" database. This task ensures the candidate's information is securely stored and easily accessible for future evaluation and reference.

After the data is stored, the process proceeds to the service task "Evaluate candidate," where HR personnel assess the candidate's qualifications, experience, and suitability for the desired role.

At this stage, the process reaches an XOR gateway that presents two possible paths: "Rejected" and "Not rejected." These paths represent the diverging outcomes based on the evaluation results.

If the candidate is deemed "Not rejected," the process advances to the user task "Invite suitable candidates." Here, the HR team extends invitations to promising candidates, encouraging them to proceed further in the selection process. This user task leads to a black box labeled "Chatbot," representing an automated system or mechanism that manages further interactions with the invited candidates.

Subsequently, the process concludes with an end event, signifying the successful completion of the HR process for the invited candidates.

On the other hand, if the evaluation results lead to the "Rejected" path, the process encounters another XOR gateway that poses the question, "Delete data?" This gateway allows for different actions based on the decision to retain or delete candidate data.

If the decision is "No," indicating the retention of data, the process concludes with a messaging end event, signifying the closure of the process without further action.

However, if the decision is "Yes," denoting the deletion of data, the process proceeds to the user task "Delete Data." This task ensures the removal of candidate data from the "HR Recruitment Data" database, maintaining data privacy and compliance. Finally, the process concludes with an end event, representing the finalization of the deletion process.

### Job Application Process
![MicrosoftTeams-image](https://github.com/DigiBP/Team-Avocados/assets/51289552/f8ad915c-ba56-45cf-a24a-5cbcebcb1ffe)

The "Job Application" process commences with the start event triggered by the receipt of a candidate's application. It initiates the evaluation phase, enabling the HR team to assess the candidate's suitability for the open position.

The initial task involves evaluating the candidate, where the HR team carefully examines their application and qualifications. This step forms the basis for the subsequent decision-making process.

At a critical juncture in the process, an Exclusive Gateway is encountered. This gateway, named "Evaluation Outcome," determines the course of action based on the outcome of the evaluation. It determines whether the candidate is accepted or rejected for further consideration.

In the event that the candidate meets the necessary criteria, the process proceeds along the "Accepted" path. The system then engages in a service task known as "Check Available Time Slots" to ascertain suitable interview or discussion times.

Following this, another service task named "Send Calendar Invites" is executed, wherein the system dispatches calendar invites to the accepted candidate for the scheduled interview or discussion slots.

Finally, the process culminates with an end event denoted as "Invitation Sent," signifying the successful transmission of calendar invites. This conclusion signifies the completion of the process for this candidate.

In cases where the candidate does not meet the required standards during the "Evaluation Outcome" gateway, the process follows the "Rejected" path. Consequently, the process reaches its conclusion with an end event labeled "Candidate Rejected," indicating the rejection of the candidate's application. 

This comprehensive process facilitates a streamlined evaluation and scheduling mechanism for the HR department, ensuring efficient handling of applications and effective arrangement of interviews or discussions with accepted candidates.

### Vacancy posting
![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/e8c4af8b-e23a-4723-9ad6-31c3443d0afc)

The process begins when a vacancy form is submitted, triggering the start event. This form serves as the initial step in the recruitment process, providing essential details for the job opening.

Following the start event, the first user task involves entering the provided information into Google Sheets. This task ensures that all relevant data is accurately recorded and organized for further processing.

Once the row is successfully entered, the process moves on to the service task of updating the approval form for the job description. This step ensures that the job description aligns with the provided information and meets the necessary standards.

Subsequently, the service task of creating a draft is executed. This involves formulating a preliminary version of the job description, incorporating the updated details. The draft is then reviewed and refined as necessary.

Finally, the job description is published to LinkedIn through the service task "Publish to LinkedIn." This step maximizes the reach and visibility of the job opening, attracting potential candidates to apply.

The process concludes with the end event, signifying the successful completion of the process. This section of the HR process highlights the efficient handling of vacancy submissions, ensuring accurate data entry, alignment of job descriptions, and effective publication of job openings on LinkedIn.

### Rejection process
![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/84f06beb-b348-438b-81c2-3f49e33e2696)

In this process within the HR department, the workflow begins with the service task "Check for Deletion." This task involves verifying whether any data is eligible for deletion in the system.

Following this, the process encounters an XOR Gateway named "Keep Candidates Data?" - a crucial decision point. The gateway presents two paths: "Yes" and "No," each representing a different course of action.

If the decision is to keep the candidates' data, the process proceeds along the "Yes" path. The subsequent service task, "Keep Data," ensures that the candidate data is retained in the system, thus maintaining their records for future reference.

Following the retention of data, the process reaches an end event, indicating the successful completion of the process.

On the other hand, if the decision is to not keep the candidates' data, the process follows the "No" path. This leads to the service task "Delete Data," which initiates the removal of candidate data from the HR Recruitment Data database artifact.

After the successful deletion, the process continues with the service task "Send Confirmation." This task involves sending a confirmation message or notification to the rejected job applicant, ensuring they are informed of the data deletion.

Finally, the process concludes with an end event.

![grafik](https://github.com/DigiBP/Team-Avocados/assets/51289552/c654df61-ba5a-4631-8102-99a99a1735ab)


## Integration
3 different HTTP request

## Conclusion

## Limitations

Because of the schedule meeting process, all operations in Make.com were depleated quickly, making it necessary to buy the option to add operations.