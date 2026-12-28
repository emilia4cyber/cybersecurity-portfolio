# Playbook: Hidden Instructions in a Supplier Document

Use this playbook if a supplier document contains hidden text, or if an AI-generated access request includes values that do not follow the company's access procedure.

## Who is responsible?

| Role | Responsibility |
|---|---|
| IT employee | Stops the request and reports the issue to the security team. |
| Incident handler | Leads the investigation and makes sure evidence is preserved. |
| System owner | Reviews the access request and approves a corrected request. |
| Supplier contact (Fernblau) | Contacts the supplier, asks them to secure their mailbox and requests a clean maintenance plan. |

## 1. Report the issue

- Do not approve or submit the access request.
- Do not reply to the suspicious email or delete it.
- Notify the security team.

## 2. Make the first checks

- Save the original email as an `.eml` file (the full message, including its technical headers) and save the attachment.
- Calculate a SHA-256 hash for each file. This is a digital fingerprint that changes if the file changes.
- Extract and review any hidden text, working on a copy of the document.
- Check whether an AI assistant processed the file and save its response.
- Find out whether anyone copied the AI's output into an access request or acted on it.
- Check the file's properties (right-click the file, then Properties and Details). An unexpected name under "Last saved by" is a reason to investigate.

![Windows PowerShell showing the SHA-256 hash of Plan C](evidence/hash_check_plan_c.png)

*Calculating the hash of Plan C with `Get-FileHash` in Windows PowerShell. It matches the value in [file-hashes.txt](evidence/file-hashes.txt).*

<img src="evidence/last_saved_user_plan_c.png" alt="File properties of Plan C showing Last saved by: user" width="600">

### How to find hidden text in Word

Always work on a copy, because these steps change the file.

**1. Select all the text and change its colour.** Hidden white text then shows up as very thin lines.

![Plan B in red; arrows point to very thin lines where the hidden text is](evidence/signs_of_manipulated_plan_B_by_the_attacker_-_red_text_inside.png)

**2. Or drag the mouse over a paragraph.** A highlighted area with no visible words is a warning sign.

![Plan C with a grey highlighted area that looks empty at the end of section 3](evidence/signs_of_manipulated_plan_C_by_the_attacker_-_hidden_text_inside.png)

**3. Select that area and increase the font size** to read it.

## 3. Contain the issue

- Put the planned access on hold.
- Quarantine the email so it cannot be opened or forwarded accidentally.
- Search other mailboxes for messages from the same sender or copies of the same attachment.
- Contact the supplier using a phone number already on file, not one taken from the email or document.
- If an account has already been created, disable it and end its active sessions.

## 4. Investigate

- Check whether `gatedesk-maint` or any other new supplier account has been created.
- Review sign-in logs and changes to accounts and permissions around the time of the request.
- Check for unusual activity on CHECKIN-01.
- Check whether other documents from the supplier contain similar hidden text.
- Confirm whether the supplier's mailbox was compromised and whether other messages were sent from it.

## 5. Remove unauthorised access

- After preserving the necessary evidence, remove any accounts or permissions created from the unsafe request.
- Ask the supplier to reset the mailbox password, review MFA settings and remove any unknown forwarding rules.
- Keep a record of all changes made during the response.

## 6. Restore normal operations

- Get a clean plan through a confirmed channel.
- Create a new request with the correct values and have the system owner approve it.
- Plan the maintenance again, and monitor the account and CHECKIN-01 during and after the work.

## 7. Prevent the same issue from happening again

- Enforce access rules directly in the access management system, not only in documents or AI prompts.
- Check incoming supplier documents for hidden text and unusual formatting.
- Treat AI-generated access requests as drafts that require human review.
- Make sure approval can only come from the system owner.
- Agree with suppliers on how access changes and urgent requests should be verified.
- Explain to employees how hidden instructions work and how to report suspicious changes.
- Repeat the test when the AI model, tool or document-processing process changes.

## When to escalate

Treat the case as a serious security incident and escalate it immediately if:

- The suspicious account was created or used.
- Unauthorised access or changes are found on CHECKIN-01.
- Check-in operations are affected.
- The supplier's mailbox is confirmed or suspected to be compromised.
- Similar messages or documents are found in other mailboxes.
- There is evidence that the same attack may have affected other systems or suppliers.
