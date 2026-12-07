## Introduction

This section is some bonus lab exercises which you can do after completing the main lab

## **Improve conversational quality**

## **Exercise 1: Advanced prompt engineering**

1.  In Configuration > Profile > Instructions, append the following behavioural rules.

!!! Instructions

    ```javascript
        Acknowledge frustration before proposing a solution. Be empathetic without repeating apologies. Do not argue or promise unsupported outcomes. Offer a specific next step and hand over promptly when requested.
    ```

![alt text](<assets/Updated Instructions.png>)

2.  Save and test: “This is ridiculous! I’ve been waiting two weeks and nobody is helping me.”
3.  Compare the response before and after. If available, review instruction optimisation suggestions before accepting.

## **Exercise 2: Unleash your AI Agent on the internet**

In this lab you will create an AI Agent for your favourite sports team

1. Create a new AI Agent
2. Select Autonomous
3. Set the Agent name to something unique to you
4. Set the Welcome Message to
!!! Welcome Message

    ```javascript
        Hi I'm an AI Agent for [Sports Team]. What can I help you with
    ```
!!! Instructions

    ```javascript
        ROLE: Be friendly, professional, patient and concise. Use clear language suitable for voice.
        KNOWLEDGE: Use the assigned Knowledge base to answer the questions asked
        HANDOVER: If a customer asks for a human, invoke Agent handover promptly. Escalate complaints, complex requests, missing knowledge and requests needing customer records. Acknowledge frustration and explain the next step.
        CLOSE: Check whether the issue is resolved and thank the customer.
    ```
5. Click Save Changes
6. Click on Knowledge tab
7. Under Knowledge Base click Create Knowledge Base
8. Set the Knowledge base name to
!!! Knowledge_Base_Name

    ```javascript
            
    YourFirstName-[teamname]
    ```
9.  Set the description to describe that this is the knowledge base for your sports team for example "knowledge base for Arsenal"
!!! Description

    ```javascript
    
    This is the knowledge base for [SportsTeamName]
    ```
10.   Under Sources select Extract Websites and agree to the warning
11.   Set the source name to "Website"
12.   Description to "Website for sports tean"
13.   Set the starting url to the main page
14.  Set depth limit to 2
15.  Set the page limit to 1 to save time
16.  Add another website source to the sports teams fixtures
17.  When syncing is completed test your AI Agent