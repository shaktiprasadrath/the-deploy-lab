# 6 levels of backups: the full list

From the reel "6 levels of backups". Free. Facts checked against the sources below on 31 Dec 2026.

| Level | Name | What you have | What breaks next | What to try |
|---|---|---|---|---|
| 1 | No backup | One copy of your data | One wrong command and it is gone | Make one copy today, by hand if you must |
| 2 | Same server | A copy next to the original | The server dies and takes both | Send the copy to another machine or a storage bucket |
| 3 | Daily copy somewhere else | An automatic copy, away from the server | It can fail quietly, and you still lose up to a day | Alert when a backup is missing or too small, not only when a job fails |
| 4 | Rewind to a moment | Backups plus the database's logs, so you can go back to a chosen minute | Someone with access can delete it all | Point-in-time recovery. Amazon RDS uploads its logs every 5 minutes |
| 5 | A locked copy | A copy nobody can change or delete until a date | You still do not know if it restores | S3 Object Lock in compliance mode |
| 6 | Tested restore | A job restores the backup and checks the data | Little: keep the checks up to date | Restore to a test database on a schedule, count the rows, look for recent records |

## What happened at GitLab

On 31 January 2017 an engineer deleted a production database folder by mistake. When the team looked for the daily backups, the storage bucket was empty: the backup job had been failing, and its warning emails were rejected by the mail server. They restored from a copy taken by hand about six hours before. About six hours of database changes were lost, including at least 5,000 projects. Git repositories were not affected. GitLab published the whole story so that others could learn from it.

## Good to know

1. Try Object Lock with a short time first. In compliance mode nobody can shorten it, not even the account's root user. The one exception: closing the whole AWS account deletes the locked copies too, so keep them in a separate account.
2. "Every week" for restore tests is our advice, not a standard. Pick a rhythm you will keep.
3. Write down two numbers: how much data you can lose, and how long a restore may take. Then test against them.

## Learn more (official sources only)

- GitLab's report: https://about.gitlab.com/blog/postmortem-of-database-outage-of-january-31/
- Amazon RDS point-in-time recovery: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html
- S3 Object Lock: https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html

Follow @thedeployailab on Instagram and The Deploy Lab on YouTube.
