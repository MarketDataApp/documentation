---
title: Incomplete Profile
description: Missing, vague or placeholder profile fields stall account verification. Learn which employer, job title and address details Market Data needs.
sidebar_position: 1
---

## Problem Overview

Your account verification is delayed because your profile contains missing, vague, or placeholder information. Market Data must verify your identity and employment details before activating real-time data. Our employment check compares each document you upload with the first and last name on your account and with the employer and job title on your profile. When your employer and job title do not show what type of employment you have, the check cannot run.

## Common Examples

The following are examples of profile entries that will prevent verification from completing:

### Employer Field

- **"N/A"** or left blank while you work — If you work, the employer field must name the company or organization you work for. Leave the employer blank only if you are retired or not working, and write that status in the job title field instead. See [Retired or Not Working](/docs/account/troubleshooting/retired-or-unemployed). If you are a student, write your school's name as the employer and "Student" as the job title. If you are self-employed, see [Self-Employed or Business Owner](/docs/account/troubleshooting/self-employed).
- **"Government"** — This is too vague. We need the specific agency or department (e.g., "U.S. Department of the Treasury" or "Ministry of Finance, UAE").
- **A job title or a status instead of an employer** — For example, entering "Software Engineer", "Investor" or "Retired" in the employer field. The employer field must contain the name of the company or organization you work for. Status words such as "Retired" go in the job title field only.

### Job Title Field

- **"N/A"**, **"Investor"**, or left blank — When you name an employer, you must also give a specific job title. "Investor" is not a job title — it describes how you intend to use the data, not your employment.
- **An employer name instead of a job title** — The job title field should describe your role (e.g., "Financial Analyst", "IT Manager", "Student", "Retired").
- **Same value in both fields** — Entering your job title in both the employer and job title fields, or your employer name in both fields.

### Address

- **Incomplete address** — A full home address is required: street, city, state/province, ZIP or postal code, and country. The profile step of onboarding stays open until your home address is complete, and employment verification waits for that step.

## Why This Is Required

Market Data is required by the stock and options exchanges to verify the identity and employment of every paid subscriber before granting access to real-time data. We compare the documents you upload with your profile, and we run an automatic FINRA review, to classify you as a professional or non-professional user.

When fields are missing or contain placeholder values, we cannot complete this verification and your account remains in a pending state. See [Account Verification Policy](/docs/account/data-policies/account-verification/) for full details.

Completing your profile and the other onboarding steps activates real-time data only if the review classifies you as non-professional. Professional subscribers never receive real-time exchange data from the API on a self-service plan, no matter which exchange agreements they sign. The one exception is Google Sheets: professional subscribers who have signed the IEX agreement get [real-time IEX stock quotes](/docs/sheets/stocks/stockdata/#quotes-no-date-parameters) there. Real-time access for professional use requires direct exchange licensing — [contact our sales team](https://www.marketdata.app/contact/) to discuss it.

## How to Fix

1. Log in and open [your profile](https://dashboard.marketdata.app/marketdata/profile).
2. Update the fields with accurate, specific information:
   - **Employer**: The full legal name of the company or organization you work for. Students write the name of their school. Leave it blank if you are retired or not working.
   - **Job Title**: Your actual role or position at that company. Students write "Student". If you are retired or not working, write that status here (e.g., "Retired").
   - **Employer Address**: The address of your employer, or of your school if you are a student.
   - **Employer Website**: A URL, or "none".
   - **Address**: Your complete home address: street, city, state/province, ZIP or postal code, and country.
3. Save your changes.

On a paid plan, the [onboarding page](https://dashboard.marketdata.app/marketdata/onboarding) lists the remaining steps in order: the Data Use Interview (about 2 minutes of yes/no questions about how you use the data), employment verification, where you upload your documents, the email classification review, the automatic FINRA review, and the exchange agreements. Employment verification needs your profile and the interview first. The [professional status page](https://dashboard.marketdata.app/marketdata/professional-status) shows every step. On a trial or the Free Forever plan, the onboarding pages are off.

## Still Need Help?

If you have updated your profile and your account has not been activated, please contact our [support helpdesk](https://www.marketdata.app/dashboard/) and let our support team know that you have updated your profile with complete information.

We typically respond within a few hours during market hours or within 1 business day outside of market hours.
