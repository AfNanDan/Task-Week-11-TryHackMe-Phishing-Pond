# TryHackMe: Phishing Pond

## Learning Facts Before Training

### Phishing

Phishing is a type of scam where attackers try to abuse your trust in order to trick you into giving away personal information, passwords, or even money. These messages often look real and convincing, which is why phishing is so common and effective. In fact, it's one of the most widespread ways attackers break into accounts or steal data, because it targets people directly rather than trying to hack computers.

It is important for us to be able to identify common strategies used by attackers when creating phishing campaigns. Such tactics include, but aren't limited to:

- **Urgency & scare tactics** – Subject lines like "Immediate action required" are designed to pressure you.
- **Look-alike sender addresses** – Fake domains with tiny changes (e.g., `microsoft.com` instead of `microsoft.com`).
- **Display name impersonation** – Sender name looks familiar, but the email address doesn't match.
- **Malicious attachments** – Files (DOC/XLS/ZIP) asking you to "enable macros" or containing malware.
- **Compromised real accounts** – Emails from hacked accounts that look legitimate but have odd requests.
- **Too-good-to-be-true offers** – Fake prizes, refunds, or job opportunities requiring personal details.

Now it's your turn to put this into practice. You will be presented with a series of emails and will be required to identify if they are phishing emails or not. At the end of the game, you will find the flag required to answer the question.

Start the VM by clicking the **Start Lab Machine** button below.

---

## Welcome to TryPhishMe Training

Enhance your cybersecurity awareness by learning to identify phishing emails. This interactive training will help you develop the skills needed to protect yourself and your organization from email‑based threats.

### Training Objectives

- Identify common phishing email characteristics
- Recognize social engineering tactics
- Develop critical thinking skills for email analysis
- Practice real‑world phishing detection scenarios

![Training welcome screen](images/welcome.png)

---

## Level 1 of 10

**From:** HR - Emma Roberts <emma.roberts@gmail.com>  
**To:** Peter Smith <peter.smith@tryhackme.com>  
**Subject:** Please review the attached payroll correction

> Hi Peter, this is Emma from HR. I'm following up about a payroll correction that requires your bank details. Please open the file attached and send your updated bank account number and sort code so I can process this change.

- **THIS IS PHISHING** ✅  
- THIS IS NOT PHISHING

**Why is this phishing? Select the single correct reason:**

- The attachment is a benign PDF
- **Display name looks familiar but the email address doesn't match the organisation** ✅

> **Answer:** Display name looks familiar but the email address doesn't match the organization.

---

## Level 2 of 10

**From:** Conference Team <events@tryhackme.com>  
**To:** Peter Smith <peter.smith@tryhackme.com>  
**Subject:** Invitation: Annual Security Conference

> Dear Peter, you are invited to attend the Annual Security Conference hosted by TryHackMe. The event will feature keynote speakers from leading cyber security organisations, hands‑on workshops, and networking opportunities. Please RSVP if you plan to attend.

- THIS IS PHISHING
- **THIS IS NOT PHISHING** ✅

> **Answer:** This is not Phishing

---

## Level 3 of 10

**From:** Billing <billing@trustedvendor.co>  
**To:** Peter Smith <peter.smith@tryhackme.com>  
**Subject:** Overdue Invoice — Pay Immediately

> Hello, your account shows an overdue invoice. Click https://paypal.trustedvendor-example.com/pay/12345 to make a payment.

![Suspicious link](images/suspicious_link.png)

**Why is this phishing? Select the single correct reason:**

- The email contains a valid invoice number
- **Payment link points to a suspicious domain** ✅
- The sender is a known vendor

> **Answer:** Payment link points to a suspicious domain

---

## Level 4 of 10

**From:** HR Department <hr@tryhackme.com>  
**To:** Peter Smith <peter.smith@tryhackme.com>  
**Subject:** Benefits Document

> Please review the attached benefits document. If it appears blank, enable macros to view the content.

![Enable macros warning](images/enable_macros.png)

**Why is this phishing? Select the single correct reason:**

- The attachment is a standard PDF
- The email is from a known HR address
- **Asks to enable macros in an attachment** ✅

> **Answer:** Asks to enable macros in an attachment

---

## Level 5 of 10

**From:** Carlos Mendes <carlos.mendes@partner.example.com>  
**To:** Peter Smith <peter.smith@tryhackme.com>  
**Subject:** Quick favor — can you buy gift cards?

> Hey Pete, hope you're well. I'm swamped with back‑to‑back calls — can you do me a quick favor? Could you buy $500 in gift cards for an urgent client need and send me the codes by email? I'll reimburse you when I'm free.

- THIS IS PHISHING ✅  
- THIS IS NOT PHISHING

**Why is this phishing? Select the single correct reason:**

- **Unusual request from a normally legitimate contact (compromised account)** ✅
- Includes a link to company intranet
- Request is for standard meeting arrangements

> **Answer:** Unusual request from a normally legitimate contact (compromised account)

---

## Level 6 of 10

**From:** CEO Office <ceo@tryhackme-support.com>  
**To:** Finance Team <finance@tryhackme.com>  
**Subject:** Urgent wire transfer — confidential

> Team, I need an immediate wire transfer of $25,000 to the account listed below for a confidential acquisition. Please process this now and do not circulate.

- **THIS IS PHISHING** ✅  
- THIS IS NOT PHISHING

**Why is this phishing? Select the single correct reason:**

- It's a meeting cancellation notice
- Contains harmless informational links
- **Impersonates executive and requests urgent wire transfer** ✅

> **Answer:** Impersonates executive and requests urgent wire transfer

---

## Level 7 of 10

**From:** HR Department <hr@tryhackme.com>  
**To:** Peter Smith <peter.smith@tryhackme.com>  
**Subject:** Reminder: Annual HR Policy Review Meeting

> Hi Peter, just a reminder that the HR policy review meeting will take place on Thursday at 2 PM in the main conference room. Please bring your questions and any feedback you have prepared. We value your input.

- THIS IS PHISHING
- **THIS IS NOT PHISHING** ✅

> **Answer:** This is not Phishing

---

## Level 8 of 10

**From:** Benefits Team <benefits@tryhackme.com>  
**To:** Peter Smith <peter.smith@tryhackme.com>  
**Subject:** Open enrollment information and resources

> Hello Peter, open enrollment for benefits starts next month. We've attached guides and a FAQ page link to help you choose the right plans. No action required now — this is to help you prepare.

- THIS IS PHISHING
- **THIS IS NOT PHISHING** ✅

> **Answer:** This is not Phishing

---

## Level 9 of 10

**From:** Customer Support <support@survey-feedback.example>  
**To:** Peter Smith <peter.smith@tryhackme.com>  
**Subject:** We value your feedback — quick survey

> Hi Peter, please take this short survey to help us improve: http://survey-feedback.shadlink.fake

**Why is this phishing? Select the single correct reason:**

- The survey is from a legitimate company
- **Contains a suspicious third-party survey link** ✅
- The email has a professional signature

> **Answer:** Contains a suspicious third-party survey link

---

## Level 10 of 10

**From:** Payroll <payroll@tryhackme.com>  
**To:** Peter Smith <peter.smith@tryhackme.com>  
**Subject:** Revised payroll schedule

> Please find attached the revised payroll schedule for Q3. If the document appears blank, enable macros to view the content.

**Why is this phishing? Select the single correct reason:**

- The attachment is a standard Excel file
- The sender is from the official payroll domain
- **Contains an attachment and asks to enable macros** ✅

> **Answer:** Contains an attachment and asks to enable macros

---

## The End

![Completion screen](images/completion.png)

Once done, the machine will give you the flag. Copy and paste it into the question as an answer to complete the challenge.