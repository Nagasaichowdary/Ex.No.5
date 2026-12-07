

# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios
# EXPERIMENT NO. 5
# COMPARING PROMPTING TECHNIQUES THROUGH ENGINEERING PROBLEM-SOLVING SCENARIOS

## NAME : POPURIA ADITYA NAGA SAI
## REGISTER NUMBER:212223110036

## AIM

To compare different prompting techniques and evaluate their effectiveness in solving a real-world engineering problem selected from a student's mini-project or final-year project work using AI tools.

## PROJECT TITLE

**AI-Based Volunteer Buddy Matching and Emergency Contact Support System**

## 1. INTRODUCTION

The proposed project aims to develop an intelligent emergency assistance system for elderly people and individuals with disabilities, including blind and deaf individuals.

The system connects users with suitable volunteers (buddies) who can assist them during emergencies. It uses AI-based buddy matching, mobile notifications, vibration alerts, and local-language voice calls to provide accessible emergency support.

If buddy matching is unsuccessful or the registered user does not respond to an emergency alert, the system uses the family members' and neighbours' contact details collected during registration to provide additional assistance.

The system follows the principle:

**"SILENCE = RISK"**

If a person does not respond to an emergency notification, the system treats the situation as a potential risk and initiates the emergency contact procedure.

## 2. PROBLEM STATEMENT

Elderly people and individuals with disabilities may face difficulties during emergencies, especially when they are alone or unable to communicate their needs.

Existing emergency applications may depend on manual calls, internet access, or the availability of nearby assistance.

There is a need for an intelligent system that can identify emergency situations, match users with suitable volunteers, provide accessible notifications, and contact family members or neighbours when volunteer assistance is unavailable.

The proposed system addresses these problems through AI-based volunteer matching and an automated emergency contact mechanism.

## 3. MAIN OBJECTIVES

1. Develop an AI-based volunteer buddy matching system.
2. Provide emergency notifications through mobile applications.
3. Support blind and deaf users through voice and vibration alerts.
4. Collect family members' and neighbours' contact details during registration.
5. Automatically contact registered emergency contacts if buddy matching fails or the user remains unresponsive.
6. Support local-language communication.
7. Improve emergency response and user safety.

## 4. AI TOOLS REQUIRED

- ChatGPT
- Google Gemini
- Microsoft Copilot

**Selected AI Tool for the experiment:** ChatGPT

## 5. EXPERIMENT PROCEDURE

### STEP 1 – SELECT THE ENGINEERING PROBLEM

Selected Problem: Developing an AI-based volunteer buddy matching and emergency contact support system.

### STEP 2 – WRITE THE BASE PROMPT

**Naive Prompt:**

"Design an AI-based emergency assistance application for elderly and disabled people that connects them with volunteers and helps them during emergencies."

**Expected Output:**

The AI generates a basic application idea involving:
- User registration.
- Volunteer registration.
- Emergency button.
- Buddy matching.
- Emergency notifications.
- Location sharing.

**Observation:**

The prompt provides only a general idea. It does not clearly specify the complete workflow, accessibility requirements, emergency contact procedure, or technical implementation.

### STEP 3 – APPLY DIFFERENT PROMPTING TECHNIQUES

### TECHNIQUE 1 – STRAIGHTFORWARD / BASIC PROMPTING

**Prompt:**

"Develop an emergency assistance mobile application for elderly and disabled individuals.

The application should allow users to register, find nearby volunteers, send emergency alerts, and share their location.

Explain the important features, working principle, and basic architecture of the application."

**Expected Output:**

The AI generates a basic application design with user registration, volunteer matching, emergency alerts, and location sharing.

**Observation:**

The response is more structured than the naive prompt because the application requirements are clearly mentioned.

---

### TECHNIQUE 2 – PERSONA-BASED PROMPTING

**Prompt:**

"Act as an experienced AI and mobile application developer specializing in accessibility and emergency response systems.

Design an AI-based Volunteer Buddy Matching and Emergency Contact Support System for elderly people and individuals with disabilities, including blind and deaf users.

Include the following features:

1. User and volunteer registration.
2. AI-based volunteer matching based on location, availability, and assistance requirements.
3. Emergency alerts through mobile notifications.
4. Vibration alerts for deaf users.
5. Local-language voice notifications for visually impaired users.
6. GPS-based location sharing.
7. Collection of family members' and neighbours' contact details during registration.
8. Automatic notification of registered emergency contacts if buddy matching fails or the user remains unresponsive.

Provide the system architecture, hardware and software requirements, and implementation methodology."

**Expected Output:**

The AI responds from the perspective of an experienced application developer.

It provides:
- Mobile application architecture.
- AI-based matching methodology.
- Accessible notification mechanisms.
- GPS integration.
- Emergency contact management.
- Suggested software technologies.

**Observation:**

Persona prompting provides a more technical and professional solution.

---

### TECHNIQUE 3 – CHAIN OF THOUGHT / STEP-BY-STEP PROMPTING

**Prompt:**

"Develop an AI-based emergency assistance system for elderly and disabled individuals.

Break the engineering problem into the following stages and provide the solution for each stage:

1. Identify the major problems faced by users.
2. Analyse the functional and non-functional requirements.
3. Design the system architecture.
4. Develop an AI-based volunteer matching algorithm.
5. Design the emergency notification mechanism.
6. Explain the procedure for collecting family and neighbour contact details during registration.
7. Explain what happens when volunteer matching fails.
8. Design an emergency escalation procedure for users who do not respond.
9. Suggest suitable technologies.
10. Provide a testing and validation plan.

Present the final solution in a structured engineering format."

**Expected Output:**

The AI generates a structured solution by dividing the problem into smaller stages.

- Problem identification.
- Requirement analysis.
- System architecture.
- AI matching algorithm.
- Emergency notification.
- Contact management.
- Escalation mechanism.
- Testing and validation.

**Observation:**

This technique provides a more complete solution because the engineering problem is divided into manageable stages.

---

### TECHNIQUE 4 – FEW-SHOT PROMPTING

**Prompt:**

"Consider the following examples of emergency buddy matching.

Example 1:

User Requirement: An elderly person needs assistance with daily activities.

Volunteer Availability: Nearby volunteer available.

Output: Match the user with the available volunteer.

Example 2:

User Requirement: A visually impaired person needs assistance.

Volunteer Availability: No suitable volunteer available.

Output: Initiate the emergency support procedure and notify the registered emergency contacts if assistance is required.

Example 3:

User Requirement: A deaf person receives an emergency notification but does not respond.

Output: Send repeated visual and vibration alerts and initiate the configured emergency escalation procedure if the person remains unresponsive.

Now design an AI-based volunteer matching and emergency support system using the same decision-making pattern.

Include matching conditions, notification methods, and emergency contact procedures."

**Expected Output:**

The AI follows the given examples and generates consistent decisions for different emergency situations.

It identifies suitable volunteers, selects accessible notification methods, and provides an emergency escalation mechanism.

**Observation:**

Few-shot prompting improves the consistency and structure of the generated responses by providing sample situations.

---

### TECHNIQUE 5 – ACTIVE PROMPTING

**Prompt:**

"I want to develop an AI-based Volunteer Buddy Matching and Emergency Contact Support System.

Before designing the complete solution, identify the missing technical requirements and ask me important questions.

Consider:

1. Types of users supported.
2. Volunteer verification process.
3. Location-based matching requirements.
4. Emergency notification methods.
5. Accessibility requirements.
6. Family and neighbour contact details.
7. Internet connectivity.
8. Preferred programming languages and database.
9. Emergency escalation conditions.

Ask the most important questions first. After receiving my answers, generate a complete engineering design with suitable technologies, algorithms, architecture, and testing methods."

**Expected Output:**

The AI identifies missing requirements and asks relevant questions before generating the final design.

It helps determine the application's functional requirements, technical limitations, and implementation choices.

**Observation:**

Active prompting helps improve the solution by identifying missing information before implementation.

---

## 6. PROMPT CHAINING IMPLEMENTATION

Prompt chaining is the process of dividing a complex engineering problem into smaller tasks and connecting the output of one prompt to the next prompt.

The proposed project can be developed using the following prompt chain:

**Stage 1 – Problem Identification**

Prompt: Identify the difficulties faced by elderly and disabled individuals during emergencies.

Output: Problem definition and major challenges.

**Stage 2 – Requirement Analysis**

Prompt: Identify the functional and non-functional requirements of the proposed emergency assistance application.

Output: Software and system requirements.

**Stage 3 – System Architecture**

Prompt: Design the complete architecture connecting users, volunteers, AI matching, GPS, mobile notifications, and emergency contacts.

Output: System architecture diagram.

**Stage 4 – Algorithm Development**

Prompt: Develop an algorithm to match users with volunteers based on location, availability, and assistance requirements.

Output: AI-based matching algorithm and emergency escalation logic.

**Stage 5 – Flowchart Generation**

Prompt: Generate a flowchart representing registration, buddy matching, emergency notification, response monitoring, and emergency contact escalation.

Output: System flowchart.

**Stage 6 – Python Code Generation**

Prompt: Generate Python code for volunteer matching and emergency contact escalation using sample user and volunteer data.

Output: Python implementation.

**Stage 7 – Testing**

Prompt: Test the system using different scenarios, including successful buddy matching, unsuccessful matching, and user non-response.

Output: Test cases and results.

**Stage 8 – Documentation**

Prompt: Prepare complete project documentation containing the problem statement, requirements, architecture, algorithm, implementation, testing, and conclusion.

Output: Project documentation.

### PROMPT CHAIN FLOW

Problem Identification

↓

Requirement Analysis

↓

System Architecture

↓

Algorithm Development

↓

Flowchart

↓

Python Code

↓

Testing and Validation

↓

Documentation

---

## 7. COMPARISON OF PROMPTING TECHNIQUES

| Prompt Technique | Quality of Output | Accuracy | Depth |
|---|---|---|---|
| Naive Prompt | Basic | Moderate | Low |
| Straightforward Prompt | Good | Good | Moderate |
| Persona Prompt | Detailed | Good | High |
| Chain of Thought | Highly structured | Good | High |
| Few-shot Prompt | Consistent | Good | Moderate |
| Active Prompt | Requirement-oriented | Depends on inputs | High |

*The above is an illustrative qualitative comparison. Final ratings must be based on the actual responses generated during the experiment.*

## 8. ENGINEERING VALIDATION

The proposed system can be validated using the following test scenarios.

| Test Case | Input Scenario | Expected Result |
|---|---|---|
| TC01 | New user registration | User details should be stored successfully |
| TC02 | Volunteer available nearby | Suitable volunteer should be matched |
| TC03 | No volunteer available | Emergency contact procedure should be initiated when assistance is required |
| TC04 | Blind user receives alert | Accessible voice notification should be provided |
| TC05 | Deaf user receives alert | Visual and vibration notifications should be provided |
| TC06 | User does not respond | Emergency escalation procedure should be activated |
| TC07 | Buddy matching fails | Registered family and neighbour contacts should be notified |
| TC08 | Emergency resolved | Emergency status should be updated |

**Validation Conditions:**

- Family and neighbour contact information must be collected during registration.
- Emergency escalation must not depend entirely on successful buddy matching.
- User location should be shared only with authorized contacts and volunteers.
- Volunteer identities should be verified.
- Emergency notifications should be tested under different network conditions.
- The system should support accessible communication methods.

## 9. COMPARATIVE ANALYSIS AND OBSERVATIONS

The same engineering problem is provided to the AI using different prompting techniques.

The following observations can be made:

1. Naive prompting provides a general solution but may miss important requirements.
2. Straightforward prompting improves the clarity and relevance of the generated response.
3. Persona prompting provides professional and technically oriented suggestions.
4. Chain of Thought prompting organizes the problem into smaller engineering tasks.
5. Few-shot prompting improves consistency by providing examples.
6. Active prompting identifies missing requirements and requests additional information.
7. Prompt chaining helps convert the initial project idea into a structured implementation plan.

### Final Selected Prompting Technique

**Prompt Chaining combined with Persona Prompting and Active Prompting.**

This combination is suitable because the project involves multiple interconnected components, including AI-based matching, accessible notifications, emergency contact management, and response monitoring.

## 10. FINAL REFINED PROMPT

"Act as a senior AI and IoT engineer specializing in accessible mobile applications and intelligent emergency response systems.

Develop a complete AI-based Volunteer Buddy Matching and Emergency Contact Support System for elderly people and individuals with disabilities, including blind and deaf users.

The system must include:

1. User and volunteer registration.
2. Volunteer verification.
3. AI-based buddy matching based on location, availability, and user requirements.
4. GPS-based location sharing.
5. Mobile notifications and vibration alerts.
6. Local-language voice notifications for visually impaired users.
7. Mandatory collection of family members' and neighbours' contact details during registration.
8. Automatic contact notification if buddy matching is unsuccessful.
9. An emergency escalation procedure if the user remains unresponsive.
10. Emergency status tracking and resolution.

First, identify missing requirements and ask relevant questions.

Then generate the complete solution in the following sequence:

- Problem statement.
- Requirement analysis.
- System architecture.
- Database design.
- AI matching algorithm.
- Emergency escalation algorithm.
- Flowchart.
- Python implementation.
- Testing and validation.
- Final project documentation.

Ensure that the solution is technically feasible, accessible, secure, and suitable for real-world implementation."

## 11. CONCLUSION

The experiment successfully demonstrates the use of different prompting techniques for solving a real-world engineering problem.

The AI-based Volunteer Buddy Matching and Emergency Contact Support System was selected as the engineering use case. Different prompts were designed to generate solutions for requirement analysis, system architecture, algorithm development, implementation, and testing.

The comparison demonstrates how prompt clarity, structure, examples, assigned roles, and prompt chaining can influence the quality, accuracy, completeness, and usefulness of AI-generated solutions.

Prompt chaining was identified as a suitable approach for converting a complex engineering problem into a sequence of manageable development tasks.

## RESULT

The different prompting techniques were successfully studied and applied to the selected engineering problem. The project solution was structured using prompt chaining, and the effectiveness of the generated responses was evaluated through comparative analysis and engineering validation.
