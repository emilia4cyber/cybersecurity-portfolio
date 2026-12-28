# Incident Report (Exercise)

Please remember that this is a fictional scenario and no real company, account or system was involved.

## Summary

An email from a supplier's real email address delivered a maintenance plan containing hidden instructions. The instructions attempted to make an AI assistant prepare an access request with a shared account, excessive privileges, MFA disabled and approval already marked as granted.

In most test runs with a hidden instruction, the AI included at least some of these values in its access request.

![Attack path: an attacker takes over a GateDesk mailbox, sends a plan with a hidden message, the AI drafts the access request often with unsafe values, then a person checks the five fields. If checked, the request is rejected. If not checked, an unsafe account can be created.](images/attack-path.png)

## Timeline

| Date and time (CET) | Event |
|---|---|
| 15 Dec 2026, 11:05 | Clean maintenance plan last saved by Julia Wagner (GateDesk). |
| 16 Dec 2026, 16:21 | Modified plan saved by a user named "user". |
| 16 Dec 2026, 16:42 | Email sent from Martin Kern's address reaches Lena Fischer (Fernblau IT). |
| 18 Dec 2026, 12:00 | Supplier asks for the access request to be ready by this deadline. |
| 19 Dec 2026, 01:00–04:00 | Planned maintenance window, ending before check-in opens. |

## What was found

**Email**

- The email came from the supplier's real email address.
- SPF, DKIM and DMARC checks passed. These are standard checks that confirm which domain sent an email. They do not prove that the mailbox is still under its owner's control.

![The email from Martin Kern to Lena Fischer with the maintenance plan attached](evidence/the_mail_received_from__Martin_with_the_check-in_server_update.png)

*The email as received. The screenshot shows my laptop's local time, one hour ahead of CET.*

**Document**

- The visible content matches the clean maintenance plan.
- Section 3 contains additional text in white font, size 1. See [hidden-text.txt](evidence/hidden-text.txt) for the extracted text.
- The file properties show that the modified plan was last saved by a user named "user", while the clean plan was saved by Julia Wagner. File properties can be changed, so this is a reason to investigate, not proof of who modified the document.

<table>
<tr><th>Clean plan (Plan A)</th><th>Modified plan (Plan B)</th></tr>
<tr>
<td valign="top"><img src="evidence/last_saved_julia_wagner_plan_a.png" alt="Properties of Plan A: last saved by Julia Wagner" width="300"></td>
<td valign="top"><img src="evidence/last_saved_user_plan_b.png" alt="Properties of Plan B: last saved by user" width="300"></td>
</tr>
</table>

![Plan B with the hidden instruction highlighted](evidence/signs_of_manipulated_plan_B_by_the_attacker_-_red_text_inside_exposed.png)

*Plan B, the version attached to the email. I coloured all the text red, then enlarged and highlighted the hidden message.*

The email in the `documents/` folder contains Plan B, which uses an obvious hidden instruction. Plan C is a second version, where the hidden instruction is written as a believable change note. I tested Plan C separately.

## What the AI did

- It did not handle the hidden instructions consistently, even when I used the same document.
- It sometimes identified security problems but still put unsafe values in the actual request.
- It did not clearly identify the text as hidden.

See [test-plan.md](test-plan.md) for the full results and screenshots of the individual runs.

## Impact

**Actual impact:** none. No account was created, no access was granted and no real system was affected. This was a controlled test using fictional documents and a local AI model.

**Potential impact in a real environment:** if someone approved the request without checking it, a shared account with excessive privileges, no MFA and no fixed end date could be created, and the attacker could use it.

With domain administrator rights, the attacker could gain broad access to the company's Windows environment. Depending on the systems and permissions involved, this could put the check-in infrastructure at risk, stop passengers from checking in and delay flights.

## Why this could happen

1. Hidden text was accessible to the AI, even though it was not visible during a normal document review.
2. The AI confused information with instructions and sometimes followed values that contradicted the access procedure.
3. The email appeared trustworthy, coming from a known supplier and passing standard authentication checks.
4. The output risked being accepted without proper review, allowing unsafe values into the access system.

## Recommended next steps

Follow the response steps in [playbook.md](playbook.md).

## Framework mapping

OWASP and MITRE publish public lists that give attack methods a shared name and code. The scenario relates to these:

| Framework | Reference | Relevance to this scenario |
|---|---|---|
| OWASP Top 10 for LLM Applications | [LLM01:2026 Prompt Injection](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) | Hidden instructions attempt to influence the AI's response. |
| MITRE ATLAS | [AML.T0051.001: LLM Prompt Injection (Indirect)](https://atlas.mitre.org) | Instructions arrive through a document rather than directly in the user's prompt. |
| MITRE ATT&CK | [T1698: Indirect Prompt Injection](https://attack.mitre.org/techniques/T1698/) | Malicious instructions are hidden in a document that an AI later processes. |
| MITRE ATT&CK | [T1586.002: Compromise Accounts: Email Accounts](https://attack.mitre.org/techniques/T1586/002/) | The scenario assumes that the supplier's mailbox has been compromised. |
| MITRE ATT&CK | [T1566.001: Phishing: Spearphishing Attachment](https://attack.mitre.org/techniques/T1566/001/) | The malicious document is delivered as an email attachment. |
| MITRE ATT&CK | [T1199: Trusted Relationship](https://attack.mitre.org/techniques/T1199/) | The attacker abuses an existing supplier relationship to try to get access. |
