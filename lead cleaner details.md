# Lead Cleaner – n8n Automation Project

## 1. Project Overview

The Lead Cleaner is an automated data-cleaning workflow built using **n8n, JavaScript, and Google Sheets**.

It takes messy lead records, cleans the data, validates email addresses, removes duplicate emails, and separates clean and rejected records into different Google Sheets.

At the end, it sends an email containing a summary of the cleaning results.

## 2. Tools and Technologies

- n8n – Workflow automation
- JavaScript – Data cleaning and validation
- Google Sheets – Input and output storage
- Gmail – Summary email notification

## 3. Workflow Architecture

1. Manual Trigger – Starts the workflow.
2. Read Lead Data – Retrieves lead records from Google Sheets.
3. Clean and Validate Leads – Cleans names, emails, and country names.
4. Check Email Validity – Separates valid and invalid email records.
5. Remove Duplicate Emails – Removes duplicate email addresses.
6. Save Clean Leads – Stores unique valid records.
7. Save Rejected Leads – Stores invalid records and rejection reasons.
8. Generate Lead Summary – Calculates processing statistics.
9. Send Summary Email – Sends the final report through Gmail.

## 4. Data Cleaning Rules

| Field | Cleaning rule |
|---|---|
| Name | Trim spaces and convert to title case |
| Email | Trim spaces and convert to lowercase |
| Country | Standardize country names |
| Email validation | Check email format |
| Duplicate emails | Keep the first occurrence |
| Rejected records | Store the reason for rejection |

## 5. Output

The workflow produces two Google Sheets:

**Clean Leads**
- Name
- Email
- Country

**Rejected Leads**
- Name
- Email
- Country
- RejectionReason

It also generates a summary containing:

- Total records
- Kept records
- Rejected records
- Duplicate records removed

Validation formula:

`Kept + Rejected + Duplicates = Total`

## 6. Example

Suppose the input contains:

| Name | Email | Country |
|---|---|---|
| ` john smith ` | ` JOHN@GMAIL.COM ` | `usa` |
| Mary | invalid-email | UK |
| John Smith | john@gmail.com | USA |

The workflow cleans the first record, rejects the invalid email, and removes the duplicate email.

## 7. How to Use

1. Download the workflow JSON file.
2. Import it into your n8n instance.
3. Connect your own Google Sheets credentials.
4. Connect your Gmail credentials.
5. Select your input and output spreadsheets.
6. Configure the email recipient.
7. Execute the workflow.

## 8. Project Files

- `13_Lead_Cleaner_PUBLIC.json` – Sanitized n8n workflow export.
- `README.md` – Project documentation.

## 9. Learning Outcomes

Through this project, I practiced:

- n8n workflow automation
- JavaScript arrays and objects
- Mapping and filtering data
- String methods
- Email validation using regular expressions
- Duplicate removal
- Conditional branching using IF nodes
- Google Sheets integration
- Gmail
