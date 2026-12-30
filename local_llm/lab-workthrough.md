# Validation Labs Workthrough
Using `training/01-lab-exercises.md`.

## Lab 1: Verify setup & first chat
- Run setup (`setup.ps1` in the lab, `setup.sh` on Linux) and wait for the Fortis window to open
  - Notes: done. Fortis runs and all 239 tests pass.
- Click **⚙ Model** and confirm **Qwen3.5 4B (recommended default)** is listed
  - Notes: done.
- Click the 4B tier and wait for **Download complete — model loads on next message.**
  - Notes: done.
- New engagement: client `Workshop`, name `Lab 1 — first chat`
  - Notes: done.
- `What are the OWASP Top 10 risks I should check first in a new web application?` (expect: framework-grounded answer)
  - Notes: done. Model provides framework grounded answer.
- Wait for the model to load (expect: 10 to 60 seconds, then a green status dot)
  - Notes: done. Reply took 46 secs
- Optional: `Compare NIST CSF 2.0 functions with CIS Controls v8.1 in a table.` (expect: a rendered table)
  - Notes: done. Answer is provided in a table.

## Lab 2: Document analysis
- Reuse the Lab 1 engagement, or create `Lab 2 — document review`
  - Notes: done.
- Attach `firewall-config.txt` and `iam-policy.json` (expect: `ingested: N chunks indexed` for each)
  - Notes: done. 2 chunks indexed for each file.
- `What are the security issues across the documents I uploaded?` (expect: open WAN ACL, Telnet/HTTP mgmt, weak VPN, SNMP `public`; IAM `Action: *`, MFA denial, CloudTrail stop/delete)
  - Notes: partial. It doesn't find HTTP mgmt and reply is cut off.
- `Which finding is highest risk and why?`
  - Notes: done. It picks the `Action: *` IAM policy and explains why.
- `For each finding, tell me which file and section it came from.` (expect: real file names, nothing invented)
  - Notes: done. Every finding has the right file and section, but reply is cut off.

## Lab 3: Generate a consultant report
- Open the Lab 2 engagement
  - Notes: done.
- `generate a docx report` (expect: findings count, overall risk rating and a **Download the report** link)
  - Notes: partial. Failed first time as the model used a framework name reports don't accept, worked on retry. 7 findings, rated Critical.
- Open the DOCX and check the title page, client context, scope, executive summary with risk rating, findings with severity, evidence and framework mappings, and recommendations
  - Notes: done. All sections are there, but it misses CloudTrail stop/delete.
- `generate a pptx presentation`, then download it
  - Notes: done. 9 findings, rated Critical.
- `generate a pdf report`, then download it
  - Notes: done. 8 findings, rated Critical.
- **Open reports folder** (expect: all three files)
  - Notes: done. All three files are there.

## Lab 4: Persona modes
- New engagement `Lab 4 — personas`, attach `large-policy-document.txt`
  - Notes: done.
- **General**: `What are the biggest security gaps in this policy?`
  - Notes: partial. It wrongly says MFA and incident response plan are missing.
- **GRC**: same question (expect: control IDs like `NIST CSF PR.PS`)
  - Notes: done. It cites a control for each point, but some IDs are wrong.
- Compare the General and GRC replies (expect: GRC names controls and separates gaps, findings and observations)
  - Notes: partial. GRC names controls and separates gaps and findings, but has no observations.
- Optional: attach `vulnerable-app.py`, **Code**: `What vulnerabilities are in this application?` (expect: CWE IDs, functions/lines, fixes)
  - Notes: failed. It says no source code was uploaded and reviews the policy instead, as search includes the previous question.

## Lab 5: Structured output & diagrams
- Return to the Lab 2 engagement (firewall and IAM documents attached)
- `Give me a structured summary of the findings as a table.`
- `Draw a network architecture diagram based on the firewall configuration.`
- `Show the attack path an outside attacker would take against this firewall as a diagram.`
- Compare the two diagrams
- `Where should network segmentation break this attack path?`
