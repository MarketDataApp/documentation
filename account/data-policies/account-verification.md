---
title: Account Verification Policy
description: Market Data verifies the identity and employer of every paid subscriber, then certifies each account to the exchanges as professional or non-professional.
sidebar_position: 6
---

Market Data verifies the identity and employment information of all paid subscribers. This is a requirement of the exchanges whose data we distribute: before we can activate real-time data on an account, we must classify the subscriber as either a professional or non-professional user and certify that classification to the exchange.

See [Professional Status Policy](/docs/account/data-policies/professional-status/) for details on what the classifications mean and the consequences of misclassification.

Verification activates real-time data only for subscribers classified as non-professional. Professional subscribers never receive real-time exchange data from the API on a self-service plan, no matter which exchange agreements they sign. The one exception is Google Sheets: professional subscribers who have signed the IEX agreement get [real-time IEX stock quotes](/docs/sheets/stocks/stockdata/#quotes-no-date-parameters) there. Real-time access for professional use requires direct exchange licensing — [contact our sales team](https://www.marketdata.app/contact/) to discuss it.

:::tip[Having trouble with verification?]
If your account verification is delayed or you've been asked to provide additional documentation, see [Account Troubleshooting](/docs/account/troubleshooting/) for help with common issues.
:::

## Information We Collect

| Contact Information | Employer Information |
|---------------------|----------------------|
| Name                | Company Name         |
| Address             | Address              |
| Email               | Job Title            |
| Phone Number        | LinkedIn Profile URL |

Subscribers employed by banks, insurance companies, or other financial institutions are subject to a more thorough review.

## Verification Process

After sign-up, we verify the information you provided. Our employment check compares each document you upload on the [employment verification page](https://dashboard.marketdata.app/marketdata/employment) with the first and last name on your account and with the employer and job title on your profile. We also review FINRA BrokerCheck to determine whether you hold any active securities licenses. The outcome of this review determines your professional or non-professional classification.

On a paid plan, the [onboarding page](https://dashboard.marketdata.app/marketdata/onboarding) lists the verification steps in order: your profile, the Data Use Interview (about 2 minutes of yes/no questions about how you use the data), employment verification, the email classification review, an automatic FINRA review, and the exchange agreements. Employment verification needs your profile and the interview first. The [professional status page](https://dashboard.marketdata.app/marketdata/professional-status) shows every step. On a trial or the Free Forever plan, the onboarding pages are off.

Profiles with missing or incomplete information cannot be classified. Your account will not be activated for real-time data until verification is complete.

### Missing or Mismatching Information

Your name and your full home address (street, city, state/province, ZIP or postal code, and country) are required. Your employment fields depend on your status. If you work, give your employer, your job title and the employer's address. A student gives the school's name and address as the employer and "Student" as the job title. A retired or not-working member leaves the employer blank and writes the status (for example "Retired") in the job title. The employer website takes a URL or "none". The documents you upload must match your profile. If your profile contains missing, incomplete, or mismatched information, we will request additional documentation — such as a CV, employment letter, or other materials that clarify your job function.

### LinkedIn Profiles

A LinkedIn profile is not required. To use LinkedIn as evidence, upload a PDF export of your LinkedIn profile or a screenshot of your LinkedIn profile page on the [employment verification page](https://dashboard.marketdata.app/marketdata/employment).

If you do not have a LinkedIn profile or prefer not to use one, upload other documents there instead. The page lists the document types it accepts for your employment status. A document of any other kind does not count. If you are employed, the accepted documents include:

- A current resume or CV
- A photo of your business card showing your current job title and employer
- A paystub from the last 3 months (please redact any sensitive financial data)
- An employment letter
- An annual wage statement, such as a W-2, T4 or P60
- An employee ID card

A government ID confirms your identity only; it cannot confirm your employer or your role.

### Subscribers Who Are Retired or Not Currently Working

If you are retired or not currently working, you must provide work history that clearly documents your most recent position. Your LinkedIn profile (uploaded as a PDF export or screenshot), resume, or CV must show all of the following:

- **Employer** — the name of the company or organization
- **Job title** — the role you held
- **End date** — the month and year your most recent position ended

We cannot accept a profile or resume that only lists a job title or employer without a clear end date, as this does not allow us to confirm that you are no longer employed. If your LinkedIn profile does not show this information, please provide a resume or CV that does.

This helps us confirm that you are not currently employed in a role that would qualify as professional use under exchange rules. See [Professional Status Policy](/docs/account/data-policies/professional-status/) for details on how professional status is determined.

### Self-Employed and Business Owners

If you are self-employed or own a business, your professional status will depend on the nature of the business itself — specifically, whether the business has a need for market data as part of its products or services. This triggers an additional verification step beyond what is required for employed subscribers.

You must provide at least one document that confirms what your business does. Acceptable documentation includes:

- A page of your business website that names you as owner or principal (upload a screenshot or PDF of it)
- A brochure or marketing materials describing your products or services
- A business registration or filing that describes the nature of the business

A self-reported business name and description alone is not sufficient. We need independent documentation that confirms the business is not involved in financial services, trading, or other activities that would classify you as a professional user under exchange rules. See [Professional Status Policy](/docs/account/data-policies/professional-status/) for details.

### Verification Status

The [professional status page](https://dashboard.marketdata.app/marketdata/professional-status) shows every verification step for your account.

## Annual Review

Once per year, we will ask you to confirm that your information is still accurate. You can do this by logging into your account and responding to the prompt that appears after one year has passed since your last verification.

If your employment or professional registration has changed in a way that affects your classification, you are required to update your information and notify us. See [Professional Status Policy](/docs/account/data-policies/professional-status/) for more details.

## Privacy

The information we collect is used solely to verify your account and comply with exchange regulations. We do not sell your information to third parties. We are required to share it with the stock and options exchanges, who review it periodically for accuracy.
