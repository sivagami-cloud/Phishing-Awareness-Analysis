# 02 – Email Header Analysis Guide

## 1. Purpose
Email header analysis helps identify suspicious sender information and possible email spoofing attempts.
Email headers contain information about the sender, recipient and the path followed by an email.

## 2. Important Email Header Fields
### A. From
- Shows the sender's displayed email address.
- Check whether the email address belongs to the claimed organisation.
- Look for misspellings or unusual domain names.
- Be cautious if the sender's identity cannot be verified.

### B. Reply-To
- Specifies the address where replies will be sent.
- Check whether it differs unexpectedly from the From address.
- An unfamiliar Reply-To address may indicate a suspicious message.
- 
### C. Return-Path
- Identifies the address used for handling email delivery failures.
- Compare it with the claimed sender information.
- An unexpected or unrelated Return-Path can be a warning sign.
- 
## 3. How to Examine Email Headers
1. Open the email without clicking its links or attachments.
2. Find the option to view the original message or full email headers.
3. Locate the From, Reply-To and Return-Path fields.
4. Examine the email addresses and their domain names.
5. Look for unexpected differences or suspicious domains.
6. Record any unusual findings.
7. Report suspicious results to the authorised security team.
Note: The exact steps for viewing headers depend on the email service being used.

## 4. Common Warning Signs
- The sender's address does not match the claimed organisation.
- The domain contains spelling mistakes.
- The Reply-To address is unrelated to the sender.
- The Return-Path contains an unexpected domain.
- The sender's identity cannot be independently verified.
- 
## 5. Understanding Email Spoofing
Email spoofing occurs when an email is made to appear as though it comes from a different sender.
Attackers may impersonate trusted organisations, employees or service providers to gain the recipient's trust.
Therefore, checking the displayed sender address alone is not sufficient to establish authenticity.

## 6. Email Authentication Mechanisms
### SPF – Sender Policy Framework
Checks whether the sending mail server is authorised to send emails for a domain.
### DKIM – DomainKeys Identified Mail
Uses a digital signature to help verify that an email is associated with the claimed sending domain and that signed content has not been altered.
### DMARC – Domain-based Message Authentication, Reporting and Conformance
Uses SPF and DKIM results, along with domain alignment, to help domain owners specify how receiving servers should handle unauthenticated messages.

## 7. Recommended Actions
If suspicious header information is identified:
1. Do not trust the email based only on its display name.
2. Do not reply to suspicious messages.
3. Verify the sender through an independently known communication channel.
4. Preserve the original email and its headers for investigation.
5. Report the email to the authorised IT or security team.

## 8. Conclusion
Email header analysis is an important part of phishing detection. Examining From, Reply-To and Return-Path information helps users identify possible sender impersonation and report suspicious communications.
