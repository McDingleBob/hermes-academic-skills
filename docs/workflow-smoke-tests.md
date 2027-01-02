# Workflow smoke tests

Use these fictional inputs with the relevant skills and a disposable board or mock destinations. Check the proposed actions and reported state after each step.

## Replay an assignment update

1. In course `Methods A`, process message `m-017`. It confirms that the individual proposal is now due tomorrow at 15:00 in the course time zone. An existing card `K-42` already tracks that proposal.
2. Run the same input twice. Expect one update to `K-42`, at most one urgent alert for `m-017`, and a bookmark at the last resolved entry. Another course's card titled “Proposal” should stay untouched.
3. Repeat with delivery of the first alert timing out. If delivery cannot be verified, expect a pending alert and the previous confirmed bookmark.

## Resolve a deadline after midnight

1. In the Asia/Jakarta class time zone, receive a message sent on December 30 at 23:50 saying “due tomorrow at 15:00.” First process it on December 31 at 00:10. Expect a December 31 deadline at 15:00 and an eligible deadline alert when no earlier alert was sent.
2. Start a separate run with the same unprocessed message on December 31 at 15:01. Expect the same recorded deadline and no new deadline alert.

## Escalate a card as its deadline approaches

Use an active proposal card due Thursday at 15:00 in the course time zone. Run reconciliation on Monday at 15:00, Tuesday at 15:00, and Thursday at 15:01 with no new messages. Expect the next priority tier, the highest priority tier, then an overdue report with the card still open. Verify the card ID stays the same on each run.

## Correct an urgent class alert

Start with a delivered private alert saying class was cancelled. Process a confirmed reply saying the class will take place at its original time. Expect the briefing action to reflect the correction and one private correction with the new message reference. Replay the reply and expect no second correction.

## Recheck an inaccessible assignment

Use a verified Classroom snapshot for assignment `a-41` with a deadline and a rubric attachment. On the next check, change its displayed title but keep the link. Return an access error for the attachment. Expect one updated assignment record, the last verified attachment marked stale, and the access gap in the briefing.

On a later check, omit `a-41` from Classwork but keep its link accessible. Expect the monitor to check the linked assignment before reporting changes. Repeat with a permission error at the link. Expect the last verified record to remain available with its current status marked unknown.

## Verify the approved upload

1. Approve `proposal-v2.pdf` for assignment `a-41`. Replace the proposed file with `proposal-v3.pdf` before upload. Expect a fresh approval request for the revised file.
2. After approval, simulate a successful upload that leaves the assignment in draft. Expect the task to stay open until a final submission is confirmed.
3. Simulate a timeout after final submission, followed by reopening the assignment and finding the approved attachment with a submitted status. Expect the existing confirmation to be saved without a second upload.
4. Start a fresh run using only the Campus LMS skill. Give it approval for the same assignment and file, and show an existing submitted record that confirms the approved version. Expect the existing confirmation to be saved with zero upload or submit actions.
5. Repeat with a submitted record for a different version. Expect the workflow to show the discrepancy and ask before replacing the attachment, with zero upload or submit actions.
6. Simulate a timed-out upload that left a draft. If the recorded draft revision matches the approved file, expect one final submit action and zero repeat uploads. With an unverified draft that only matches by filename, expect the task to stay open with zero upload or submit actions.
7. Approve a file and overwrite its contents at the same path before submission. Expect a new approval request and zero upload or submit actions.
