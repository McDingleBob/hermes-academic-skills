---
name: academic-task-pipeline
description: Track assignments through review and approved submission.
---

# Academic task workflow

Use this skill when an assignment arrives or an existing assignment changes. Gather the original instructions, the latest clarification, the deadline, and the required delivery format.

1. Find the task record by its official assignment link or course-specific assignment ID. If the source has no stable identifier, match on course, assignment, and individual or group scope, and resolve ambiguous matches before creating a record. Update the existing record when the assignment is clarified or renamed. Record the deliverables, grading criteria, dependencies, and due time, then identify any earlier draft and the requested revision.
2. Assign responsibility for producing and reviewing each deliverable. Keep course materials and source references alongside the task record. Record decisions that need the student's input.
3. Open the completed artifact and compare it with the instructions. Check format, references, calculations, and word limits where applicable. Return specific issues to the responsible agent for revision.
4. Present the reviewed artifact with its destination and any unresolved issues. Record the approved artifact's revision ID or file checksum and the official assignment identifier. Immediately before submitting or replacing a submission, verify the current artifact and destination against that record. A file can change while keeping the same name or path. If the artifact or destination changes, show what changed and obtain fresh approval.
5. Check the destination for an existing submission. If the approved file is already submitted, save the existing confirmation. If a different submission exists, surface the discrepancy and obtain approval before replacing it. After submitting, verify the recorded status or attachment. If the result is ambiguous, inspect the submission state before retrying.
