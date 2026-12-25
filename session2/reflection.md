# Session 2 Reflection

## Q1. How do Issues and pull requests together support change control?

An issue records why a change is needed and how we will know it is done. In my repository, issue #1 described the need for a traceability note template and listed its acceptance criteria. PR #2 then showed the actual change and held the review comments. Writing "Closes #1" in the pull request linked the two, so anyone can trace the change back to its reason.

## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?

The conflict happened because branch-a and branch-b started from the same commit and changed the same line in conflict-demo.md. One set the deployment target to staging and the other set it to production, so Git could not decide which was correct. A team can reduce conflicts by making small changes, merging often and pulling the latest main before starting work. They can also agree on who is editing which file.

## Q3. What would be lost if people merged straight into main without a pull request?

There would be no review before the change reached main, so mistakes would be easier to miss. The discussion about the change would also be lost. The commits would still show what changed, but not who checked it or why it was accepted. This would make it harder to trace problems later.