---
name: spot-upi-lms
description: Review materials and verify submissions in the campus LMS.
---

# Campus LMS workflow

Use this skill when the student asks to check course materials, inspect an assignment, or submit a reviewed file. Use the student's authorized session and the course and assignment selected for the task.

1. Check the course, assignment title, deadline, accepted format, and current submission state. If the task refers to a similarly named prior assignment, resolve the destination first.
2. For course materials, verify that the downloaded file opens and matches the listed resource. If the download returns a sign-in page or course page, record the access issue and inspect the session.
3. For submission, show the student the destination and exact file version. Proceed after approval. If the approved file or destination changes, confirm the revised submission.
4. Before uploading, check whether the assignment is already submitted. Verify the exact approved version using the attachment contents or a stable LMS revision ID already recorded for that file. If the LMS only shows a matching filename, report the submission status and leave the version unverified. When the exact version is confirmed, save the existing confirmation and end the run. If the submitted version differs or remains unverified, show what the LMS reports and obtain approval before replacing the attachment.
5. Upload the approved file through the LMS form. If the form saves uploads as drafts, use the separate submit action after confirming the displayed attachment. Reopen the assignment and record its submission state and attachment name. If the LMS exposes a stable revision ID, record it alongside the approved file version. Keep a draft open for follow-up if final submission cannot be verified.
6. If an action times out, reopen the assignment before retrying. Apply the same version check and record a confirmed submission without uploading again. If the exact approved version is present as a draft and approval still applies, resume from the final submit action. If the draft differs or its version is unverified, report what the LMS shows and leave the task open before making another upload.
