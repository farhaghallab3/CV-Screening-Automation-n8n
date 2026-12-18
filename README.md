![Workflow](cv_parsing.png)
# CV Screening Automation (n8n + AI)

Automatically parses CVs submitted through a form and saves structured
candidate data to Google Sheets.

## Flow
Form → Extract PDF text → LLM (Groq) → Format → Google Sheets

## Features
- Handles different CV layouts and section names
- Extracts: contact info, skills, education, experience, links
- Calculates years of experience from dates
- Deduplicates candidates by email

## Setup
1. Import `workflow.json` in n8n (Workflows → Import from file)
2. Create credentials: Groq API, Google Sheets OAuth2
3. Create a sheet with the headers listed below
4. Update the sheet in the "Save to Candidates Sheet" node

## Sheet columns
name | email | phone | location | summary | job_titles | years_of_experience | skills | education | languages | linkedin | github | portfolio | status | submitted_at

## Tech
n8n, Groq LLM, Google Sheets API