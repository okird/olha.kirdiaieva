---
title: "60% reduced time to first onboarding call with law firms"
summary: "Introducing self-service features to speed up law firm onboarding and decrease the CS workload."
tags: [B2B, Legal tech, Startup]
year: 2025
cover: images/legal-document-template.png
testimonial: "Olha showed great ability to quickly understand the customer's processes and presented them in an easy to understand and extendable way. Because I'm a huge fan of iteration I value that a lot."
testimonial_by: "Product Manager, feedback after design presentation"
---

## Context
### Removing the bottleneck from the CS team

Our customers are law firms that have their own clients. When a new client requests legal assistance, they need to fill out onboarding documents and questionnaires. Before the initiative, all templates were manually created by the CS team, which led to a load of work before they even talked to the customer. The bottleneck was costing the support team many hours of their weekly capacity and slowing down new customer onboardings.

My goal was to design tools that allow users to complete the setup by themselves and, as a result, save time for the CS team to onboard customers to the product faster.

## Process
### Starting with the people doing the work

I was the only designer on the feature, working directly with a PM and two engineers. My role involved the end-to-end design process: I performed internal research, defined user flows, designed new user-facing interfaces, and collaborated with engineers for feasibility checks, design handoff, and validation.

My first step was talking to the customer support managers, since they handle the most complex tasks. Their main responsibility is helping users resolve problems, but they also manually create document templates and questionnaires for new customers. They shared their pain points with the current system, and I analyzed the insights to create a better experience.

## Solution
### From quick wins to a custom questionnaire builder

The questionnaires were the most challenging part of the design. They are used to request structured data from clients that will be used to create documents. 

The previous admin view was initially built without design input, so it had no proper navigation between sections and questions.

To address the immediate pain points of the CS team, I started with an interim version based on the existing implementation, with quick fixes for the most urgent UX issues. It still had the old layout with a long scrollable list and multiple levels of nesting. But it already introduced the new visual style and some important fixes: description field for internal notes, better customer selection, collapsing sections, and duplicating questions.

![[legal-questionnaires-interaction.gif | Interim questionnaire editor: details, customer selection and collapsible sections in one long scrollable list]]

After that, I started working on the new version with an improved layout and navigation. I introduced an overview in the sidebar, and refined the ability for users to connect fields to each question to make sure that all data is saved correctly in the system.

![[legal-questionnaire.png | Questionnaire editor with a sidebar of sections and questions, and a question form with title, help text, input type and answer options with logic jumps]]

I also introduced a new "Participant" section type that allows clients to add multiple participants of the same type (e.g. children in family law or witnesses in criminal law) by enabling the "Repeatable" toggle. This addressed one of the most requested items in the related support tickets.

![[legal-questionnaire-participant.png | Participant section with a connected participant role dropdown and a Repeatable toggle]]

Users can also generate questionnaires with AI to have a starting point instead of a blank page. Currently, this feature is limited to creating new questionnaires from scratch, but the next steps would involve live updates through the AI chat.

![[legal-questionnaire-generate.png | Dialog for generating a questionnaire with AI by uploading a PDF document with drag-and-drop]]

### Preparing documents to sign

Document templates are used primarily to request signatures from clients before the lawyer starts working on the case.

The templates mostly follow the same logic as questionnaires with one key difference. They also support connected fields, but in reverse — the data that is already in the system will flow into the document to avoid filling it manually.

![[legal-document-template.png | Document template editor with a PDF page, fields such as name, address and signature placed on it, and a properties panel for the selected field]]

### Custom components and collaboration
I was the first design hire at the company, so I designed all components for the project manually and maintained them in Figma, later moving them to Claude Code. I used Preline UI and shadcn/ui libraries as a base so the components would stay compatible with the frontend.

![[legal-components.png | Component sheet with buttons, inputs with error states, chips, steppers, dialogs and toasts]]

During development, I collaborated with the engineers and ran multiple rounds of design validation. I created checklists and prioritized items based on severity. UX issues first, UI inconsistencies later if the timeline allowed.

## Outcome
### 60% less time to the first call
The new self-service features allowed the CS team to introduce pre-made templates for different types of customers. This way, the customers are presented with a baseline that they can customize according to their needs. The new process has eased the load on the customer support managers by removing a chunk of manual work and cut the time before the first customer call by 60%.