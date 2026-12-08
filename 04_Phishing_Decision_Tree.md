# 04 – Phishing Triage Decision Tree

## 1. Purpose
The Phishing Triage Decision Tree provides a simple step-by-step process for classifying incoming suspicious emails.
It helps non-technical employees decide whether an email is Safe, Suspicious or Malicious and identify the appropriate action.

## 2. Phishing Triage Workflow
### Step 1: Receive an Email
An employee receives an email that appears unusual or suspicious.

### Step 2: Check the Sender
- Is the sender's identity verified?
- Does the email address match the claimed organisation?
- Are there unexpected differences in From, Reply-To or Return-Path?
If the sender cannot be verified, treat the email as suspicious.

### Step 3: Check the Email Content
- Does the message create urgency?
- Does it request confidential information?
- Does it contain unusual payment instructions?
- Does it ask the recipient to bypass normal procedures?

### Step 4: Check Links and Attachments
- Does the URL contain suspicious domains or subdomains?
- Does the link lead to an unexpected website?
- Does the email contain an unexpected attachment?
Do not click suspicious links or open unexpected attachments.

### Step 5: Classify the Email
Based on the available evidence, classify the email into one of three categories.

## 3. Decision Tree
             INCOMING EMAIL
                    |
                    v
          Check Sender Details
                    |
                    v
        Examine Email Content
                    |
                    v
         Check URLs and Links
                    |
                    v
       Review Available Evidence
                    |
          +---------+---------+
          |         |         |
          v         v         v
         SAFE   SUSPICIOUS  MALICIOUS
          |         |         |
          v         v         v
        CLOSE   WARN USER  BLOCK DOMAIN
                              &
                           ESCALATE


## 4. Classification and Actions

### A. SAFE – CLOSE
Meaning: No suspicious indicators are found, and the message has been successfully verified.
Action:
- Close the triage event.
- Continue normal email handling.

### B. SUSPICIOUS – WARN USER
Meaning: Warning signs exist, or the sender or request cannot be fully verified.
Action:
- Warn the recipient.
- Advise them not to interact with suspicious links or attachments.
- Report the message for further review.
- Escalate if additional evidence indicates malicious activity.

### C. MALICIOUS – BLOCK DOMAIN AND ESCALATE
Meaning: Available evidence confirms malicious activity.
Action:
- Notify the authorised security team.
- Block the malicious domain through authorised security controls.
- Escalate the incident for further investigation.
- Follow the organisation's incident-response procedure.
Important: Domain blocking and security-control changes should be performed only by authorised personnel.

## 5. Quick Reference Table
| Classification | Meaning | Required Action |
| Safe | Verified and no suspicious indicators | Close |
| Suspicious | Warning signs or incomplete verification | Warn User |
| Malicious | Malicious activity confirmed | Block Domain & Escalate |

## 6. Important Guidelines
- Do not classify an email as malicious based only on one warning sign.
- Do not click suspicious links to test them.
- Preserve suspicious emails for authorised investigation.
- Record the reason for each classification.
- Escalate uncertain cases to the security team.

## 7. Conclusion
A structured phishing triage decision tree helps employees respond consistently to suspicious emails.
Clear classification and appropriate action can reduce the risk of phishing-related security incidents.
