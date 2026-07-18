# AI CV Optimizer & Interview Prep Hub

A production-ready, client-side AI application engineered to help job seekers optimize their professional profiles against targeted career roles while delivering custom behavioral and technical interview preparation instantly.

## Project Description & Core Problem Solved
Landing a job requires aligning a candidate's personal resume with specific applicant tracking systems (ATS) and target job metrics. Manual optimization is time-consuming and prone to gaps. 

This application bridges the gap by acting as a virtual HR Expert. The user inputs their technical skill set along with a target job description, and the interface programmatically delivers an automated analysis highlighting structural alignment, missing technical keywords, and contextual interview questions to streamline preparation.

## Features
* **Real-time Profile Alignment:** Generates immediate match scores and optimized executive summary suggestions.
* **Skills Gap Analysis:** Performs algorithmic comparison to extract vital tools or methodologies missing from the user's current profile text.
* **Contextual Interview Generation:** Compiles custom technical evaluation questions matching the precise intersection of user experience and prospective job demands.
* **Dynamic CRUD Interface Reset:** Clear Dashboard action to safely flush temporary browser memory data cache and clear inputs instantly.

## Architecture & Built With
* **Front-End Framework:** HTML5 & Bootstrap 5 (Responsive UI Layout)
* **Client Scripting Engine:** Vanilla JavaScript (ES6+ Asynchronous Fetch Architecture)
* **Parser Integration:** Marked.js (Markdown-to-HTML UI rendering library)
* **AI Model Engine:** Google Gemini API (`gemini-pro`)

## The AI Feature & Instructions (System Prompt)
The core logic relies on an explicit architectural instruction layer passed directly to the AI model endpoint during submission processing. The underlying engine executes the following system operational prompt parameters:

```text
You are a professional HR Expert and Career Coach. 
Analyze the candidate's skills and experience against the provided target job description.

Provide the analysis structured in clean Markdown sections:
### 1. Match Score & Professional Summary
### 2. Missing Keywords & Skills Gap Analysis
### 3. Tailored Interview Preparation Questions