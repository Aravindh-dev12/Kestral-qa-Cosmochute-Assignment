# CosmoChute AI Infrastructure Engineer: Take-home Assignment

Read **ASSIGNMENT_BRIEF.docx** first. It has the task, deliverables and ground rules.

All data in this pack describes a **fictional** rover, the Kestrel KR-1. None of it is real CosmoChute data.

## Contents

```
ASSIGNMENT_BRIEF.docx              The task
data/requirements.csv             30 requirement records
data/users.json                   2 users with different access groups
data/document_register.csv        Revision, status and access metadata for each document
docs/KR-ICD-MECH-001_RevB.pdf     Mechanical ICD, Rev B
docs/KR-ICD-MECH-001_RevC.pdf     Mechanical ICD, Rev C
docs/KR-TN-PWR-003_RevA.docx      Power budget technical note
docs/KR-PLD-SPEC-007_RevA.pdf     Customer payload interface specification
```

## Minimum interface

```
python ask.py --user u_anika "What is the verification method for KR-PWR-042?"
```

Any language is fine; the command just needs to take a user ID and a question and print an answer with sources.

## Deliverables (summary)

1. Repository or zip with a README to run it, including any model setup
2. Evaluation set of 15 to 20 questions with expected answers, sources and your results
3. One-page design note
4. Which AI coding tools you used, if any
