# Lessons

Mistakes made here that the code does not show. If a lesson and the code disagree, trust the code and fix the lesson.

<!--
One lesson: what to do, what went wrong without it, and the PR. At most 60 words, 40 lessons per file.
Name functions, not file paths. Leave out what AGENTS.md, a test or a lint rule already covers.
No customers, people, record IDs or secrets.
In a public repo, also no incidents, internal hostnames, private links or unfixed weaknesses.
-->

## record-the-webhook-id-last

Skip a webhook only when its row has `processed = true`. The handlers store the `webhook-id` before they do the work.
They used to skip every stored ID, so the retry of a failed event looked like a duplicate and the event was lost. (#28)
